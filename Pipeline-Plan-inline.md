Plan saved to `docs/plans/2026-03-02-add-ping-command.md`.

---

## Summary

**Plan: Add `shipwright ping` command**

### What the plan covers

4 files touched, 10 tasks total:

| # | Task | Files |
|---|------|-------|
| 1 | Create `sw-ping.sh` (prints `pong`, exits 0) | `scripts/sw-ping.sh` (new) |
| 2 | Make it executable + verify output | — |
| 3 | Create `sw-ping-test.sh` (6 tests) | `scripts/sw-ping-test.sh` (new) |
| 4 | Run tests, confirm `PASS: 6 FAIL: 0` | — |
| 5 | Add `ping)` case to router after `hello)` | `scripts/sw` |
| 6 | Verify `bash scripts/sw ping` → `pong` | — |
| 7 | Insert `sw-ping-test.sh` in package.json test script | `package.json` |
| 8 | Final test run | — |
| 9-10 | Commit (4 commits, one per logical unit) | — |

### Design decision
**Standalone script** chosen over inline router — consistent with 100+ existing commands, fully testable in isolation, zero architectural debt.

### Blast radius
Minimal — 2 new files, +4 lines in `scripts/sw`, +1 entry in `package.json`. No existing behavior touched.

---

**Two execution options:**

**1. Subagent-Driven (this session)** — I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Parallel Session (separate)** — Open a new Claude Code session in this worktree and run `superpowers:executing-plans`

Which approach?
