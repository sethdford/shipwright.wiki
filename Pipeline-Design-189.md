Design ADR written to `.claude/pipeline-artifacts/design.md` (279 lines).

**Summary**: The core decomposition is already complete (266-line `sw-pipeline.sh`, 16 stage functions across 6 lib modules). The design stage confirms the existing architecture and defines the remaining work:

1. **Test coverage expansion** — Add unit tests for 10/16 untested stage functions in the existing test file
2. **Documentation sync** — Update CLAUDE.md Shared Libraries section via AUTO sync
3. **Two ADRs documented**: Keep `stage_*` naming (not `run_*_stage`), expand single test file (don't split prematurely)

No structural code changes needed. The build stage should focus entirely on writing tests and verifying the baseline passes.
.sh` files totaling 16,027 lines
- Clear separation: orchestration in `sw-pipeline.sh`, execution in `lib/`, state in `pipeline-state.sh`

**Remaining gaps** against the issue's acceptance criteria:
1. **Test coverage**: Only 6/16 stage functions have unit tests in `sw-lib-pipeline-stages-test.sh` (290 lines). 10 stages need tests.
2. **Baseline verification**: Existing tests haven't been run to confirm they still pass after recent changes (3+ commits since decomposition).
3. **Documentation**: CLAUDE.md Shared Libraries AUTO section lists only `compat.sh`, missing 19 pipeline lib files.

**Constraints**:
- Bash 3.2 compatibility required (no associative arrays, `readarray`, case conversion)
- All tests must use mock binaries — no real Claude/GitHub API calls
- `set -euo pipefail` in all scripts
- Existing test infrastructure (mock binaries, `setup_test_env`/`cleanup_test_env`, PASS/FAIL counters) must be reused

## Decision

**Accept the existing decomposition as-is. Close the remaining gaps through test coverage expansion and documentation sync only.** No structural changes to production code.

### Component Diagram

```
┌─────────────────────────────────────────┐
│         sw-pipeline.sh (266L)           │  Entry Point
│  CLI parsing → sources lib/ → dispatch  │
└──────────────┬──────────────────────────┘
               │ sources (glob: lib/pipeline-*.sh)
    ┌──────────┴──────────────────────────┐
    │  scripts/lib/                        │
    │                                      │
    │  Orchestration Layer                 │
    │  ├─ pipeline-cli.sh        (parse)   │
    │  ├─ pipeline-commands.sh   (cmds)    │
    │  └─ pipeline-execution.sh  (retry)   │
    │                                      │
    │  Stage Execution Layer               │
    │  ├─ pipeline-stages.sh     (base)    │  show_stage_preview, helpers
    │  ├─ stages-intake.sh       (4 fns)   │  intake, spec_gen, plan, design
    │  ├─ stages-build.sh        (3 fns)   │  test_first, build, test
    │  ├─ stages-review.sh       (4 fns)   │  review, spec_verify, compound, audit
    │  ├─ stages-delivery.sh     (3 fns)   │  pr, merge, deploy
    │  └─ stages-monitor.sh      (2 fns)   │  validate, monitor
    │                                      │
    │  Support Layer                       │
    │  ├─ pipeline-state.sh      (state)   │
    │  ├─ pipeline-detection.sh  (detect)  │
    │  ├─ pipeline-intelligence*.sh (4)    │  AI analysis, scoring, skip, compound
    │  ├─ pipeline-quality*.sh   (4)       │  gates, bash compat, checks, quality
    │  └─ pipeline-github.sh     (API)     │
    └──────────────────────────────────────┘
```

Dependencies flow strictly downward: Entry Point → Orchestration → Stages → Support. No circular dependencies exist — stages call into support (state, detection, github) but never into orchestration or each other.

### Interface Contracts

All 16 stage functions follow a uniform contract:

```bash
# ── stage_<name>() ────────────────────────────────────
# Input:  Global environment variables (set before sourcing)
#   ARTIFACTS_DIR   : string  — .claude/pipeline-artifacts/
#   PROJECT_ROOT    : string  — repo root path
#   ISSUE_NUMBER    : string  — GitHub issue number (may be empty)
#   GOAL            : string  — pipeline goal text
#   MODEL           : string  — Claude model name (may be empty for default)
#   TEST_CMD        : string  — test command to execute
#   NO_GITHUB       : string  — "true" to skip all gh API calls
#   PIPELINE_CONFIG : string  — path to pipeline template JSON
#   BASE_BRANCH     : string  — base branch (e.g., "main")
#   GIT_BRANCH      : string  — feature branch name
#
# Output: exit code 0 on success, non-zero on failure
#
# Side effects:
#   - Writes artifacts to $ARTIFACTS_DIR/<name>.{json,md,log,jsonl}
#   - Calls update_pipeline_state() / advance_pipeline_stage()
#   - May invoke claude CLI (mocked in tests)
#   - May invoke gh CLI (guarded by $NO_GITHUB / $GH_AVAILABLE)
#
# Error contract:
#   - Runs under set -euo pipefail; unhandled errors propagate immediately
#   - Structured errors via stage_error() emit to error-log.jsonl
#   - Caller (run_stage_with_retry in pipeline-execution.sh) handles retry
#
# Preconditions:
#   - $ARTIFACTS_DIR exists and is writable
#   - Prior stage artifacts exist (e.g., stage_design needs plan.md)
#   - Mock binaries in $PATH for test execution
```

### Stage Function Inventory

| Module | Function | Tested | Key Artifacts |
|---|---|---|---|
| `stages-intake.sh` | `stage_intake()` | YES | intake.json |
| `stages-intake.sh` | `stage_spec_generation()` | **NO** | spec.json |
| `stages-intake.sh` | `stage_plan()` | YES | plan.md, dod.md |
| `stages-intake.sh` | `stage_design()` | **NO** | design.md |
| `stages-build.sh` | `stage_test_first()` | **NO** | test scaffolds |
| `stages-build.sh` | `stage_build()` | YES | git commits |
| `stages-build.sh` | `stage_test()` | YES | test-results.log |
| `stages-review.sh` | `stage_review()` | YES | review.md |
| `stages-review.sh` | `stage_spec_verification()` | **NO** | spec-verification.md |
| `stages-review.sh` | `stage_compound_quality()` | **NO** | compound-quality.md |
| `stages-review.sh` | `stage_audit()` | **NO** | audit-trail.jsonl |
| `stages-delivery.sh` | `stage_pr()` | YES | PR number |
| `stages-delivery.sh` | `stage_merge()` | **NO** | merged commit SHA |
| `stages-delivery.sh` | `stage_deploy()` | **NO** | deployment.json |
| `stages-monitor.sh` | `stage_validate()` | **NO** | validation results |
| `stages-monitor.sh` | `stage_monitor()` | **NO** | monitoring status |

### Data Flow

```
stage_intake → intake.json, task-type
    ↓
stage_spec_generation → spec.json
    ↓
stage_plan → plan.md, dod.md, tasks.md
    ↓
stage_design → design.md
    ↓
stage_build → git commits (delegates to sw-loop.sh)
    ↓
stage_test → test-results.log, coverage data
    ↓
stage_review → review.md, review-diff.patch
    ↓
stage_spec_verification → spec-verification.md
    ↓
stage_compound_quality → compound-quality.md
    ↓
stage_audit → audit-trail.jsonl
    ↓
stage_pr → GitHub PR (PR number in artifacts)
    ↓
stage_merge → merged commit SHA
    ↓
stage_deploy → deployment.json
    ↓
stage_validate → validation results
    ↓
stage_monitor → monitoring status
```

### Error Boundaries

| Layer | Component | Responsibility |
|---|---|---|
| **Stage** | `stage_*()` in `pipeline-stages-*.sh` | Immediate failure via `set -euo pipefail`. Writes structured errors to `error-log.jsonl` via `stage_error()`. |
| **Retry** | `run_stage_with_retry()` in `pipeline-execution.sh` | Classifies errors as transient (rate limit, timeout) vs permanent (syntax, missing file). Retries transient failures with backoff. |
| **Self-heal** | `self_healing_build_test()` in `pipeline-execution.sh` | Special build↔test feedback loop: re-enters build with error context from failed test. |
| **Pipeline** | `run_pipeline()` in `pipeline-execution.sh` | Top-level catch: updates pipeline state, writes failure artifacts, either retries the stage or aborts the pipeline. |

Errors propagate **upward only**: Stage → Retry → Self-heal → Pipeline. No lateral error handling between stages.

## Alternatives Considered

### 1. Rename functions to `run_*_stage` per issue specification
- **Pros**: Matches issue description exactly
- **Cons**: Breaks all existing callers (`pipeline-execution.sh`, test files, E2E smoke tests), purely cosmetic with real breakage risk, `stage_*` prefix is already consistent and discoverable across 16 functions + all callers
- **Trade-offs**: Zero functional benefit, medium blast radius (would touch 5+ files)
- **Rejected**: Existing `stage_*` naming satisfies the intent; renaming creates risk without value

### 2. Split test file into per-module test files
- **Pros**: Better isolation, parallel execution, clearer ownership
- **Cons**: Duplicates test infrastructure setup (~50 lines of mock binaries, env vars, stubs per file), 5 new files to register in `package.json`, current test file is only 290 lines
- **Trade-offs**: Higher maintainability cost now for marginal benefit; test file will grow to ~600-700 lines which is still manageable
- **Rejected**: Premature split. Revisit when file exceeds 800 lines.

### 3. Further decompose — one file per stage function
- **Pros**: Maximum modularity
- **Cons**: 16 individual files adds `source` overhead, harder to navigate, current domain grouping (intake/build/review/delivery/monitor) maps naturally to pipeline phases
- **Trade-offs**: More files \!= better architecture; the 5-module grouping achieves single-responsibility at practical granularity
- **Rejected**: Over-engineering with no consumer benefit

### 4. Close issue as already resolved — skip tests and docs
- **Pros**: Zero code changes, immediate closure
- **Cons**: 10/16 stages have zero unit test coverage (significant regression risk), documentation gap misleads new contributors
- **Trade-offs**: Fast closure vs quality debt
- **Rejected**: Test coverage gaps are real quality deficits that should be closed

## Implementation Plan

### Files to create
None. All structural decomposition is complete.

### Files to modify
1. **`scripts/sw-lib-pipeline-stages-test.sh`** — Expand with unit tests for 10 untested stage functions (~300-400 new lines, growing file from ~290 to ~600-700 lines)

### Dependencies
None. No new packages, scripts, or lib files needed.

### Risk areas
1. **Mock fidelity** (Medium likelihood): New tests must mock `claude` and `gh` output correctly. Each stage may parse different JSON shapes from the mock `claude` binary. **Mitigation**: Read each stage's source to identify expected mock response format before writing the test.
2. **Stage signature drift** (Medium): 3+ commits since decomposition may have changed function signatures or artifact paths. **Mitigation**: Verify current function signatures at build time via Explore agent before writing tests.
3. **Test state leakage** (Low): Shared `$ARTIFACTS_DIR` across test sections could cause false passes. **Mitigation**: Follow existing pattern — `setup_test_env` creates fresh `$TEST_TEMP_DIR`, each section can reset artifacts.
4. **Documentation auto-sync conflict** (Low): Manual CLAUDE.md edits conflict with AUTO markers. **Mitigation**: Use `shipwright docs sync` which regenerates AUTO sections idempotently.

## Task Decomposition

1. **Run existing tests** — Establish green baseline with `sw-lib-pipeline-stages-test.sh` and `sw-pipeline-test.sh` *(no dependencies)*
2. **Read all untested stage sources** — Verify current function signatures and artifact expectations *(blocks Tasks 3-7)*
3. **Add tests: intake module** — `stage_spec_generation()`, `stage_design()` *(depends on Task 2)*
4. **Add tests: build module** — `stage_test_first()` *(depends on Task 2)*
5. **Add tests: review module** — `stage_spec_verification()`, `stage_compound_quality()`, `stage_audit()` *(depends on Task 2)*
6. **Add tests: delivery module** — `stage_merge()`, `stage_deploy()` *(depends on Task 2)*
7. **Add tests: monitor module** — `stage_validate()`, `stage_monitor()` *(depends on Task 2)*
8. **Full regression run** — Run all pipeline-related test suites *(depends on Tasks 3-7)*
9. **Documentation sync** — Run `shipwright docs sync` to update CLAUDE.md Shared Libraries *(independent)*

Tasks 3-7 are parallelizable. Task 9 is independent of all others.

## Risk Analysis

| Risk | What Could Break | Likelihood | Mitigation |
|---|---|---|---|
| Mock binary mismatch | Tests pass but don't exercise real code paths | Medium | Read stage source first; match mock output format |
| Tests call real `gh`/`claude` | CI failures, API rate limits, flaky tests | Low | `NO_GITHUB=true`, mock binaries prepended to `$PATH` |
| Artifact state leakage | Test N depends on Test N-1's leftover artifacts | Low | Fresh `$TEST_TEMP_DIR` per run, reset between sections |
| Function signatures changed | Tests target stale interface | Medium | Read current source at build time before each test |
| Test file too large | Harder to maintain | Low | Accept ~700 lines; split threshold at 800 |

## Definition of Done

- [ ] All 16 `stage_*` functions have at least one unit test in `sw-lib-pipeline-stages-test.sh`
- [ ] `sw-lib-pipeline-stages-test.sh` passes with 0 failures
- [ ] `sw-pipeline-test.sh` passes with 0 failures (no regressions)
- [ ] No existing test assertions modified or removed
- [ ] All new tests run with `NO_GITHUB=true` and mock binaries (no real API calls)
- [ ] `sw-pipeline.sh` remains <1500 lines (currently 266 — no changes expected)
- [ ] CLAUDE.md Shared Libraries AUTO section reflects current `scripts/lib/pipeline-*.sh` files

## Validation Criteria

- [ ] `./scripts/sw-lib-pipeline-stages-test.sh` exits 0 with PASS count >= 20 (currently ~9)
- [ ] `./scripts/sw-pipeline-test.sh` exits 0 with all 58 tests passing
- [ ] `grep -c 'stage_' scripts/sw-lib-pipeline-stages-test.sh` shows all 16 stage names present
- [ ] No `declare -A`, `readarray`, `${var,,}`, or `${var^^}` in new test code (Bash 3.2 compat)
- [ ] `shipwright docs check` shows Shared Libraries section is not stale

## Security Checklist

- No new attack surface (test-only changes)
- No secrets in code (stages use `$GITHUB_TOKEN` from environment, never hardcoded)
- No new input validation points (stages read from controlled artifact files)
- GitHub API calls gated by `$NO_GITHUB` check (existing pattern preserved)
- Threat model: Not applicable — pure refactoring/testing task with no user-facing input changes

## ADR-1: Accept existing `stage_*` naming convention

- **Context**: Issue #189 specifies `run_intake_stage`, `run_plan_stage` naming. Codebase uses `stage_intake`, `stage_plan` consistently across 16 functions, `pipeline-execution.sh`, and all test files.
- **Decision**: Keep `stage_*` naming.
- **Alternatives**: Rename all 16 to `run_*_stage` — rejected (breaks callers, zero functional benefit).
- **Consequences**: Issue acceptance criteria language doesn't match exact function names, but the architectural intent (extracted functions in lib/) is fully satisfied.

## ADR-2: Expand existing test file rather than splitting

- **Context**: Could create 5 test files (`sw-lib-stages-intake-test.sh`, etc.) for better isolation.
- **Decision**: Expand `sw-lib-pipeline-stages-test.sh` (currently 290 lines -> ~600-700 lines).
- **Alternatives**: Per-module split — rejected (duplicates ~50 lines of setup infra per file, 5 new package.json entries, premature at current scale).
- **Consequences**: Single file grows but remains maintainable. Split if it exceeds 800 lines in future work.

## Discoverability Verification

- Stage functions discoverable via `grep -n 'stage_[a-z_]*()' scripts/lib/pipeline-stages*.sh`
- `sw-pipeline.sh` sources all lib files via glob: `for f in "$SCRIPT_DIR/lib/pipeline-"*.sh; do source "$f"; done`
- Tests registered in `package.json` and runnable via `npm test`
- `shipwright doctor` validates pipeline lib presence
- No new CLI commands or configuration needed
