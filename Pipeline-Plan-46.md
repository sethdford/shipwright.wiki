The `.claude/` directory requires explicit permission. The plan is complete and ready — I just need you to approve writing to that directory. Let me present the plan summary here while the file write is pending.

## Plan Summary: Dynamic Team Scaling (#46)

**Core approach:** A new `scripts/sw-scaling.sh` module runs as a **sidecar monitor** alongside the build loop, evaluating 6 trigger conditions every 60s and spawning/dismissing agents via tmux panes.

### Key Components

**2 new files:**
- `scripts/sw-scaling.sh` — Core scaling engine (11 functions: init, triggers, spawn, dismiss, monitor, cooldown, budget, context, status, history)
- `scripts/sw-scaling-test.sh` — 16 test cases following existing harness patterns

**6 modified files:**
- `sw-pipeline.sh` — Start/stop scaling monitor in `stage_build()`
- `sw-daemon.sh` — Load `scaling` config section, pass to pipelines
- `sw-loop.sh` — Write richer heartbeat data (test failures, modules touched, coverage)
- `sw-heartbeat.sh` — Add 3 optional fields for trigger evaluation
- `sw` CLI router — Register `scaling` subcommand
- `dashboard/server.ts` — Render scale events in activity stream

**6 scaling triggers:**
1. Build stalled (iteration > 5, tests failing) → add debugger
2. Multi-module change (5+ modules) → add builder  
3. Memory pattern match → add specialist
4. Ahead of schedule → dismiss idle agent
5. Low coverage → add test writer
6. Budget exhaustion → dismiss non-essential agent

**Safety mechanisms:** 120s cooldown between events, budget checks before spawn, max/min team size bounds, feature flag (disabled by default).

The plan is written and ready at `.claude/pipeline-artifacts/plan.md` — please approve the file write to proceed.
