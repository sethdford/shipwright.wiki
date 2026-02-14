The plan file is in a protected directory. Let me output the plan directly since the pipeline system needs it written to the artifacts directory.

The implementation plan is complete. Here's a summary:

## Implementation Plan: Multi-Model Orchestration

### Key Findings from Codebase Analysis

The codebase already has significant model routing infrastructure:
- `intelligence_recommend_model()` with SPRT-based evidence + heuristic fallback
- A/B testing framework (20% experiment / 80% control defaulting to opus)  
- Per-model pricing and cost tracking
- Stuckness detection in build loop (but no model escalation on stuck)
- `run_stage_with_retry()` with error classification (but no model escalation on retry)

### 12 Implementation Steps across 10 files:

1. **`sw-intelligence.sh`** — Add `intelligence_stage_defaults()` (stage→model map by complexity), `escalate_model()` helper, enhance `intelligence_recommend_model()` with `escalation_attempt` parameter
2. **`sw-pipeline.sh`** — Add model escalation in `run_stage_with_retry()`, make intelligent routing the default (not A/B gated), generate per-pipeline cost summary
3. **`sw-loop.sh`** — Add stall-based model escalation when `CONSECUTIVE_FAILURES >= 2`
4. **`sw-cost.sh`** — Add `cost_pipeline_summary()` for per-model cost breakdown with savings calculation
5. **Templates** — Update `autonomous`, `standard`, `full`, `deployed` with per-stage model defaults (haiku for intake/pr/merge/monitor, opus for plan/design/compound_quality, sonnet for build/test/review)
6. **Tests** — New tests in `sw-pipeline-test.sh` and `sw-intelligence-test.sh` covering escalation, routing defaults, and cost summary

### Target outcomes:
- ~40% cost reduction on simple issues (haiku/sonnet for lightweight stages)
- Auto-escalation on failure (haiku→sonnet→opus)
- Stall detection triggers model upgrade in build loop
- `--model` CLI flag preserved as escape hatch
