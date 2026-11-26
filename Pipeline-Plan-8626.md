# Plan: key `retry_counts` by `owner/repo:N` in org mode (follow-up to #8622)

## Root cause (checked against the code)

Each retry counter is stored under the bare issue number, `.retry_counts["42"]`. In org mode, issue #42 in `acme/api` and issue #42 in `acme/web` therefore share one retry budget. Five places use the key:

| # | Site | Operation | Has repo today? |
|---|---|---|---|
| 1 | `scripts/lib/daemon-failure.sh:383-392` | read the count (SQLite first, then JSON) | yes: `$repo_full_name` (arg 4) |
| 2 | `scripts/lib/daemon-failure.sh:422-430` | write the count (JSON, then SQLite `UPDATE … WHERE issue_number=N`) | yes |
| 3 | `scripts/lib/daemon-failure.sh:601-602` | read the count for the final-failure comment | yes |
| 4 | `scripts/lib/daemon-dispatch.sh:636` | `daemon_on_success` clears the count | **no**: the call at `daemon-dispatch.sh:507` passes only `issue_num`, but `$job_repo` is in scope (line 401) |
| 5 | `scripts/lib/daemon-poll.sh:487-503` | prune keys that are not in flight | `daemon_is_inflight` already accepts `repo:N` keys (`daemon-state.sh:441`), so this site needs no change |

**Second collision that the issue does not mention.** The SQLite `daemon_state` table (`scripts/sw-db.sh:254`) has no repo column, and the job id is `daemon-${issue_num}-${epoch}`. When `shipwright.db` exists, the SQLite read takes priority, and its write uses `WHERE issue_number = N AND status='active'`. Both collide across repos. Fixing only the JSON key would leave the bug live on every install that has the db.

There is a precedent to follow: `.final_failed` (#8585) uses `daemon_final_failed_key` (`daemon-failure.sh:324`) for writes. Reads fall back to the bare key when the keyed one is missing (`daemon-poll-github.sh:311-313`).

## Alternatives considered

| Approach | Complexity | Blast radius | Verdict |
|---|---|---|---|
| **A. Keyed JSON plus legacy bare fallback; SQLite used only in repo mode** | low: ~25 lines plus tests | 2 lib files | **Chosen.** Matches #8585 and needs no schema migration. |
| B. Add a `repo` column to `daemon_state` and key SQLite too | high: schema migration in `sw-db.sh`, changes to `db_*` writers, migration tests | db layer and every daemon_state writer | Rejected: too big for a bug fix. The TS port will replace this state with the `WorkQueue`/`RunJournal` ports (spec §6.1). |
| C. Always keyed, even in repo mode (`<own-repo>:N`) | medium | breaks existing repo-mode state files and tests (`sw-status-test.sh:67`, failure tests) | Rejected: the issue asks for repo-mode compatibility, and repo mode has no collision to fix. |
| D. Read `max(keyed, bare)` in org mode | low | same as A | Rejected: a stale bare entry left by another repo would keep shrinking this repo's budget forever. A (bare only when the keyed key is missing) lets the legacy entry drain. |

## Design (ADR-lite)

**Context.** Retry state has to be unique per repo and issue. `.final_failed` already defines that key format, and repo-mode state files on disk use bare keys.

**Decision.**
1. Generalize the key helper. Add `daemon_issue_state_key <num> [repo]`, which returns `repo:N` when a repo is given and `N` otherwise. Keep `daemon_final_failed_key` as a one-line wrapper so the #8585 call sites and tests don't change.
2. Add `daemon_retry_count_get <num> [repo]`:
   - **Repo mode:** behavior is unchanged. SQLite is read first if present, otherwise `.retry_counts[N] // 0`.
   - **Org mode:** read `.retry_counts["repo:N"]`. If that key is missing, read the legacy `.retry_counts["N"]`, which keeps the old fail-closed behavior. Then default to `0`. SQLite is never read in org mode because it cannot tell repos apart.
   - The function always prints a non-negative integer and returns 0. If jq fails, it prints `0`, the same as today.
3. The write at site 2 writes `.retry_counts[$key]`. The SQLite `UPDATE` runs only when `repo` is empty.
4. Site 3 calls `daemon_retry_count_get`.
5. `daemon_on_success` gets an optional third argument, `repo_full_name`, and the call at `daemon-dispatch.sh:507` passes `"$job_repo"`. On success it deletes `.retry_counts[$key]` only. It does not delete a legacy bare key in org mode, because that key may belong to another repo's job. The prune step already removes bare keys once no job with that number is in flight.

**Consequences.**
- Any legacy bare entry in org mode stays readable until the issue succeeds or the prune step removes it. During that window the count can only be too high (fewer retries, fail closed), never too low.
- In org mode, retry counts no longer survive a JSON state reset through SQLite. This is acceptable because org mode's SQLite value was wrong anyway. Record it in a comment.

### Component diagram

```
daemon-dispatch.sh (reap loop, job.repo)
   ├─► daemon_on_success(num, dur, repo) ──► del .retry_counts[key]
   └─► daemon_on_failure(num, code, dur, repo)
          ├─► daemon_retry_count_get(num, repo) ─┬─► SQLite daemon_state   (repo mode only)
          │                                      └─► STATE_FILE .retry_counts[key | legacy N]
          ├─► locked_state_update .retry_counts[key] = n
          └─► daemon_spawn_pipeline(num, retry-n, repo)
daemon_issue_state_key(num, repo) ◄── shared by retry_counts and final_failed
daemon-poll.sh prune ──► daemon_is_inflight(key)   (already handles repo:N)
```

### Interface contracts (TS-style)

```ts
daemon_issue_state_key(num: string, repo?: string): string     // "repo:num" | "num"; no failure path
daemon_final_failed_key(num: string, repo?: string): string    // = daemon_issue_state_key (kept)
daemon_retry_count_get(num: string, repo?: string): string      // digits; "0" on any read error
daemon_on_success(num: string, duration?: string, repo?: string): void   // new optional arg 3
```

### Data flow and error boundaries

1. The reap loop reads `job.repo` and passes it to the success or failure handler.
2. The handler builds the key, then reads or writes `STATE_FILE` through `locked_state_update`.
3. Errors:
   - Read errors fall back to `0`. This matches existing behavior; the per-class max still caps retries.
   - Write errors go through `locked_state_update` exactly as today.
   - SQLite errors are already ignored with `|| true` (repo mode only).
   - Nothing new reaches GitHub, so the F10 count stays at 8 and 6.

## Files to modify

- `scripts/lib/daemon-failure.sh`: key helper, `daemon_retry_count_get`, and sites 1–3.
- `scripts/lib/daemon-dispatch.sh`: `daemon_on_success` optional repo argument and the line-507 call site.
- `scripts/sw-lib-daemon-failure-test.sh`: org-mode retry isolation tests.
- `scripts/sw-lib-daemon-dispatch-test.sh`: success clears only the keyed entry.
- `scripts/sw-lib-daemon-poll-test.sh`: prune keeps an in-flight `repo:N` key and drops a stale one, if not already covered.

`daemon-poll.sh` needs no change. No TS, dashboard or docs changes: nothing outside `scripts/` reads `retry_counts`.

## Implementation steps (test first)

1. **Red: failure tests.** Add a section to `sw-lib-daemon-failure-test.sh` that reuses the `run_refused_failure` harness pattern with `REFUSE_REPO`:
   - (a) State `{retry_counts:{"acme/web:810":2}}`. A failure for `810` in `acme/api` spawns `retry-1`, not a refusal, and the state then holds `"acme/api:810":1` while `"acme/web:810":2` is unchanged.
   - (b) Legacy state `{retry_counts:{"811":2}}` plus an org-mode failure for `acme/api` treats the bare entry as the count, so the retries are exhausted.
   - (c) Repo mode with `{"812":1}` still spawns `retry-2` and writes the bare key (existing behavior).
   - (d) With `shipwright.db` present in org mode, a SQLite row for the number does not change the count. Create the db in `$DAEMON_DIR` with the `daemon_state` table and `retry_count=5`, then assert the retry still spawns.
2. **Red: dispatch test.** `daemon_on_success 820 "1m" acme/api` with state `{"acme/api:820":1,"acme/web:820":1,"821":1}` removes only `acme/api:820`. In repo mode, `daemon_on_success 821` removes `821`.
3. Confirm both suites fail for the expected reason: `bash scripts/sw-test-all.sh --pattern 'daemon-(failure|dispatch)'`.
4. Implement `daemon_issue_state_key`, turn `daemon_final_failed_key` into a wrapper, and add `daemon_retry_count_get`. All jq calls use `--arg`.
5. Change sites 1–3 to use the helper and key. Gate the SQLite read and write on `[[ -z "$repo_full_name" ]]`.
6. Add the `repo` argument to `daemon_on_success` and compute the key in bash (`del(.retry_counts[$key])` with `--arg key`). The current `--argjson num` / `tostring` path stays for the `.completed` record. Pass `"$job_repo"` at line 507.
7. Run the targeted suites plus `sw-lib-daemon-poll-test.sh`, `sw-lib-daemon-gates-test.sh` and `sw-status-test.sh` until green.
8. Run `bun run arch`. The F10 baseline must stay at 8 and 6, and F11 must report nothing (no `eval`, no `| grep -q`).
9. Run `bun run check:fast`, then `bun run check`.
10. **Mutation check.** Revert step 5's key change temporarily and confirm tests (a) and (d) fail. This proves the tests can go red.

## Task checklist

- [ ] T1: org-mode failure tests (a–d), red. Blocks T4.
- [ ] T2: dispatch success-clear test, red. Blocks T6.
- [ ] T3: confirm the red runs fail for the right reason.
- [ ] T4: `daemon_issue_state_key`, `daemon_final_failed_key` wrapper, `daemon_retry_count_get`.
- [ ] T5: change failure sites 1–3; SQLite only in repo mode. Depends on T4.
- [ ] T6: `daemon_on_success` repo argument and the line-507 call site. Depends on T4.
- [ ] T7: targeted daemon suites green (failure, dispatch, poll, gates, status).
- [ ] T8: `bun run arch` with no new findings.
- [ ] T9: mutation check: reverted keying makes (a) and (d) fail.
- [ ] T10: `bun run check` green; PR references #8622 and #8585.

## Testing approach

- **Unit tests (bash suites):** isolated `STATE_FILE` and `DAEMON_DIR` from the test harness. `daemon_spawn_pipeline` and `gh` are mocked as the existing tests already do, so no real `HOME` or tmux is touched.
- **Regression:** existing repo-mode assertions (`retry_counts:{"801":1}` spawns retry-2, the refusal path, and the `final_failed` tests at lines 287–315) must pass unchanged.
- **Gate check:** the mutation in step 10 shows the new tests are not vacuous.

## Definition of done

- [ ] In org mode, the same number in two repos has two independent retry counts (test a).
- [ ] In org mode, an existing bare key is honored when no keyed entry exists (test b).
- [ ] Repo-mode state format and behavior are unchanged (test c and existing tests).
- [ ] SQLite does not affect org-mode retry counts (test d).
- [ ] On success, only the job's own key is cleared (dispatch test).
- [ ] The final-failure comment shows the per-repo count.
- [ ] `bun run arch` shows no new findings, and `bun run check` passes.

## Risk analysis

| Risk | What breaks | Mitigation |
|---|---|---|
| `job_repo` is empty for org-mode jobs written before `.repo` was recorded | Writes land on the bare key, as they do today | The fix is no worse than the current behavior; prune cleans up |
| The prune step keeps `repo:N` while any repo has #N active (`active_jobs` matches number only) | A stale key survives one extra prune cycle | Harmless (a too-high count only lowers the budget, fail closed); out of scope |
| `daemon_on_success` gains an argument | Other callers | `grep` shows one caller (`daemon-dispatch.sh:507`); the argument is optional |

## Failure mode analysis

1. **Runtime: SQLite missing or locked.** In repo mode the current `|| echo 0` / `|| true` handling stays. Org mode no longer touches SQLite at all, so a locked db cannot give it a wrong count.
2. **Concurrency: two org jobs for #N in different repos finish together.** Today they increment the same key, so one repo uses up the other's budget. That is the bug. After the fix, each job writes its own key under `locked_state_update`'s lock, so the updates cannot clobber each other. The read-then-write is still not atomic for a single key, but a single key has only one job (one in flight per issue).
3. **Legacy state: a bare key in org mode belongs to a different repo.** The fallback is used only while the keyed entry is missing. The first write creates the keyed entry, and from then on the bare key is ignored for this repo and pruned once no job with #N is in flight. In the worst case one repo loses some retries once (fail closed), never gets extra ones. Test (b) covers this.
4. **Scale: `retry_counts` grows with repos × issues.** Pruning is unchanged and per-key. Size is still bounded by the number of jobs in flight or queued.
5. **Rollback.** `git revert` is safe. Keyed entries left behind are ignored by the old code (it reads bare keys) and get pruned when not in flight, since `daemon_is_inflight` parses `repo:N`. There is no schema migration.

Failure mode 2, the cross-repo budget collision, is the critical one, and steps 4–6 address it directly.

## Out of scope (separate issue)

`daemon_on_success` also runs `gh issue edit` and `gh issue comment` without `--repo` (`daemon-dispatch.sh:640-650`). In org mode the success label and comment go to the daemon's own repo. This is the same bug class as #8622, but it changes GitHub writes, which F10 governs. Fix it in its own PR.

## Discoverability check

The "Learned" note asks that a designed configuration be discoverable by its CLI command. It does not apply here: this change adds no configuration, template or CLI surface, only internal state keying. `shipwright status` is the only user-facing reader of daemon state, and `sw-status-test.sh` runs in step 7.
