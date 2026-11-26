# Design: Org mode: retry_counts keyed by bare issue number

## Context

The daemon stores each issue's retry budget at `.retry_counts["<N>"]` in `STATE_FILE`. In org mode one daemon serves many repos, so issue #42 in `acme/api` and issue #42 in `acme/web` share one counter. One repo's failures use up the other's retries, and a success in one repo resets the other's count.

I checked the plan's sites against the code at `2fe211ff`:

| Site | Code | Repo available? |
|---|---|---|
| Read the count | `scripts/lib/daemon-failure.sh:383-392`: reads SQLite `MAX(retry_count) … WHERE issue_number = N` when `${DAEMON_DIR}/shipwright.db` exists, otherwise JSON `.retry_counts[$num]` | yes, `$repo_full_name` |
| Write the count | `daemon-failure.sh:422-430`: JSON `.retry_counts[$num] = $count`, then SQLite `UPDATE … WHERE issue_number = N AND status='active'` | yes |
| Count shown in the final-failure comment | `daemon-failure.sh:601-602` | yes |
| Clear on success | `scripts/lib/daemon-dispatch.sh:636`: `del(.retry_counts[($num \| tostring)])` | **no**. The call at `daemon-dispatch.sh:507` passes only `issue_num` and duration. `job_repo` is a loop local set at `:401`, so it is in scope at the call. |
| Prune | `scripts/lib/daemon-poll.sh:487-503` calls `daemon_is_inflight "$key"`, which already strips a `repo:` prefix (`daemon-state.sh:441-443`) | no change needed |

Constraints:
- The SQLite `daemon_state` table (`scripts/sw-db.sh:254-273`) has no repo column. In org mode both the SQLite read and the SQLite write collide across repos, so fixing only the JSON key leaves the bug live on every install that has the database.
- There is a precedent to follow. `.final_failed` (#8585) is keyed through `daemon_final_failed_key` (`daemon-failure.sh:324-331`), and its readers fall back to the bare key only when the keyed one is missing (`daemon-poll-github.sh:309-313`, fail closed).
- Repo-mode state files on disk use bare keys and must keep working. `sw-status-test.sh:67` is a fixture only; no production code outside the files above reads `retry_counts`.
- Bash 3.2, `set -euo pipefail`, JSON only through `jq --arg`. `bun run arch` F10/F11 baselines must not grow. The fix adds no GitHub writes.

**Probable pre-existing bug found during review (UNCONFIRMED, needs a red test).** The reap loop marks the SQLite row failed with `db_fail_job` (`daemon-dispatch.sh:497-503`) before it calls `daemon_on_failure`. That makes the `UPDATE … AND status='active'` at `daemon-failure.sh:429` match no row for this job. The retry's new row is inserted without a `retry_count` (`sw-db.sh:869`), so it defaults to 0. The read at `:388` takes `MAX(retry_count)` over every row for the number. If `db_fail_job`'s job id (`daemon-${issue_num}-${start_epoch}`) matches the saved job id, the SQLite count stays at 0. Repo mode would then never use up its retry budget while the database exists, and only the per-class limit check stands between a failing issue and endless retries. Whether the job ids match depends on the spawn path, which I did not trace.

## Decision

**Key per-repo retry state like `.final_failed`. Org mode stops reading or writing SQLite for retry counts. Repo mode keeps the bare key.**

1. **One shared key helper** in `daemon-failure.sh`: `daemon_issue_state_key <num> [repo]` returns `repo:num` when a repo is given and `num` otherwise. `daemon_final_failed_key` becomes a one-line wrapper around it, so the #8585 call sites (`daemon-failure.sh:576`) and their tests stay as they are.

2. **One read function**, `daemon_retry_count_get <num> [repo]`. It always prints a non-negative integer and returns 0.
   - **Org mode** (repo set): read `.retry_counts[$key]`. If that key is missing, read the legacy `.retry_counts[$num]`. Otherwise print `0`. Never read SQLite, because it cannot tell repos apart.
   - **Repo mode** (repo empty): print **the larger of** the JSON bare value and the SQLite value. Today SQLite replaces JSON entirely. Taking the larger value is fail-closed: a count that SQLite failed to persist can no longer hide the JSON count. Keep SQLite's purpose (surviving a JSON state reset) without trusting it alone. Include this only if red test (e) below reproduces the bug; if (e) is green, keep the current SQLite-first read and drop the claim.
   - Every jq or sqlite error falls back to `0`, as now. Before printing, check the output against `^[0-9]+$` and print `0` if it does not match, so a non-number never reaches `-lt`.

3. **Write** (site 2): `locked_state_update --arg key "$key" --argjson count "$n" '.retry_counts[$key] = $count'`. The SQLite `UPDATE` runs only when `repo_full_name` is empty.

4. **Final-failure comment** (site 3): call `daemon_retry_count_get "$issue_num" "$repo_full_name"`.

5. **Success**: `daemon_on_success <num> [duration] [repo]`. The new optional third argument is passed as `"$job_repo"` at `daemon-dispatch.sh:507`. The `del` runs on `--arg key` against `.retry_counts[$key]` only. The `.completed` record keeps `--argjson num`. In org mode the success handler does **not** delete a legacy bare key, which may belong to another repo's job still in flight. The prune step removes it once no job with that number is in flight.

6. **Out of scope, filed separately.** `daemon_on_success`'s `gh issue edit` and `gh issue comment` calls (`daemon-dispatch.sh:640+`) have no `--repo`. That is the same bug class, but it is a GitHub write governed by F10, so it should be its own PR.

**Data flow**

```
daemon_reap_completed (job.issue, job.repo)
 ├─ success → daemon_on_success(num, dur, repo)
 │             └─ del .retry_counts[issue_state_key(num, repo)]
 └─ failure → daemon_on_failure(num, code, dur, repo)
               ├─ n = daemon_retry_count_get(num, repo)
               │     org:  keyed → legacy bare → 0      (no SQLite)
               │     repo: max(JSON bare, SQLite)        (if test e is red)
               ├─ .retry_counts[key] = n+1  (locked_state_update)
               ├─ SQLite UPDATE              (repo mode only)
               └─ daemon_spawn_pipeline(num, retry-(n+1), repo)
prune (daemon-poll.sh) → daemon_is_inflight(key) handles "repo:N" (unchanged)
```

**Error boundaries.** Reads fail to `0`, and the per-class limit still caps retries. Writes go through `locked_state_update` exactly as now. SQLite failures stay `|| true` and happen in repo mode only. A legacy bare entry can only make a count too high (fewer retries), never too low.

## Alternatives Considered

1. **Keyed JSON with legacy bare fallback; SQLite in repo mode only (chosen).**
   - Pros: about 30 lines in two library files. Follows the #8585 pattern. No schema migration. `git revert` is safe because the old code ignores keyed entries and the prune step drops them.
   - Cons: in org mode, retry counts no longer survive a JSON state reset through SQLite. That is acceptable: org mode's SQLite value was wrong anyway. Record it in a comment at the read site.

2. **Add a `repo` column to `daemon_state` and key SQLite too.**
   - Pros: one consistent durable store for both modes.
   - Cons: a schema migration (`SCHEMA_VERSION` 6 → 7 in `sw-db.sh`), changes to every `db_*` writer, and migration tests. Too large for a bug fix, and the TS port replaces this state with the `WorkQueue`/`RunJournal` ports (spec §6.1). Rejected.

3. **Always keyed, even in repo mode (`<own-repo>:N`).**
   - Pros: a single key format.
   - Cons: breaks existing repo-mode state files and fixtures (`sw-status-test.sh:67`, the failure suites), and repo mode has no collision to fix. Rejected.

4. **In org mode, read `max(keyed, bare)`.**
   - Pros: the most conservative per read.
   - Cons: a stale bare entry left by another repo would keep shrinking this repo's budget until a prune. Falling back to bare only when the keyed entry is missing lets the legacy entry drain after the first keyed write. Rejected.

## Implementation Plan

- **Files to create:** none.
- **Files to modify:**
  - `scripts/lib/daemon-failure.sh`: `daemon_issue_state_key`, `daemon_final_failed_key` as a wrapper, `daemon_retry_count_get`, and sites `:383-392`, `:422-430`, `:601-602`. Gate SQLite on an empty `repo_full_name`.
  - `scripts/lib/daemon-dispatch.sh`: optional repo argument for `daemon_on_success` (`:599`), the keyed `del` (`:636`), and passing `"$job_repo"` at `:507`.
  - `scripts/sw-lib-daemon-failure-test.sh`: tests (a)–(e) below, reusing the `run_refused_failure` / `REFUSE_REPO` harness.
  - `scripts/sw-lib-daemon-dispatch-test.sh`: the success-clears-only-its-own-key test.
  - `scripts/sw-lib-daemon-poll-test.sh`: prune keeps an in-flight `repo:N` key and drops a stale one, unless that is already covered.
- **Dependencies:** none new. `jq` and an optional `sqlite3`, as today.
- **Risk areas:**
  - `daemon_on_failure` is a long function in a 639-line file. Put the new logic in the helpers and keep the call sites to one line each, so no new F7 finding is added.
  - `daemon_is_inflight` matches `active_jobs` by number only (`daemon-state.sh:446-449`), so `acme/web:42` survives a prune while any repo has #42 active. A count that is too high is harmless (fail closed). Note it in the PR.
  - `job_repo` is empty for org jobs recorded before `.repo` existed. Their writes fall back to the bare key, which is no worse than today.
  - Test (d) must create `shipwright.db` inside the test's isolated `$DAEMON_DIR`, never `~/.shipwright` (the AGENTS.md test-isolation rule).

## Validation Criteria

- [ ] **(a) Isolation:** with state `{"acme/web:810":2}`, an org failure of #810 in `acme/api` spawns `retry-1`. Afterwards the state holds `"acme/api:810":1`, and `"acme/web:810":2` is unchanged.
- [ ] **(b) Legacy fail-closed:** with state `{"811":2}`, an org failure in `acme/api` counts the bare entry, the class limit is reached, and the issue is refused instead of retried.
- [ ] **(c) Repo mode unchanged:** with state `{"812":1}` and no database, the failure spawns `retry-2` and writes the bare key `"812":2`.
- [ ] **(d) SQLite ignored in org mode:** with `$DAEMON_DIR/shipwright.db` containing a `daemon_state` row `issue_number=813, retry_count=5`, an org failure still spawns `retry-1`.
- [ ] **(e) Repo mode with the database (write first; decides Decision 2's repo-mode branch):** with the database present, run two consecutive repo-mode failures of #814 through the real reap order (`db_fail_job`, then `daemon_on_failure`). The second failure must spawn `retry-2`, not `retry-1`. If this is red on `main`, take the larger of JSON and SQLite. If it is green, keep the current SQLite-first read and record that the concern was unfounded.
- [ ] **Success clear:** `daemon_on_success 820 "1m" acme/api` on `{"acme/api:820":1,"acme/web:820":1,"821":1}` removes only `acme/api:820`. In repo mode, `daemon_on_success 821` removes `821`.
- [ ] **Existing tests still pass:** the repo-mode retry, refusal and `final_failed` tests pass unchanged (`bash scripts/sw-test-all.sh --pattern 'daemon-(failure|dispatch|poll|gates)|status'`).
- [ ] **Mutation check:** temporarily change the key back to the bare number. Tests (a) and (d) must fail. Restore it, and they pass.
- [ ] **Caller audit:** `grep -rn 'daemon_retry_count_get\|daemon_issue_state_key' scripts/lib` shows callers outside each function's own definition (sites 1–3 and `daemon_on_success`), and `grep -rn 'retry_counts\[' scripts/lib` shows no `$num`-keyed access left in the failure or success paths.
- [ ] **Architecture checks:** `bun run arch` reports no new findings (the F10 baseline is unchanged, and F11 finds no `eval` and no `| grep -q`). `bun run check:fast`, then `bun run check`, both pass.
- [ ] **PR:** links #8622 and #8585, and files the `daemon_on_success` missing-`--repo` GitHub-write bug as a separate issue.
