# JcurveIQ — Agent Run Panel

A real-time UI component that makes an AI research agent pipeline legible to a financial analyst.

## Quick Start

```bash
npm install
npm run dev
```

Open http://localhost:5173. You'll see the idle state. Click **Start simulation** to watch the run unfold.

## Switching Fixtures

Two fixtures are provided:

| Fixture | Description |
|---|---|
| `success` | Full run — parallel peer fetches, retry, cancellation, synthesis, `run_complete` |
| `error` | Partial run — two tasks complete, one in-flight, then `run_error` |

**While idle:** Use the two buttons on the empty state screen to pick a fixture before starting.

**During or after a run:** Use the `success` / `error` buttons in the top-right header, then click **↺ replay** to restart with the new fixture.

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── AgentRunPanel.jsx   # Orchestrates all sub-components
│   │   ├── RunHeader.jsx       # Query + status + elapsed timer
│   │   ├── AgentThought.jsx    # Coordinator bubble + task-level thoughts
│   │   ├── TaskCard.jsx        # Single task with full sub-state
│   │   ├── ParallelGroup.jsx   # Bracketed parallel group renderer
│   │   ├── TaskOutput.jsx      # Streaming + final output display
│   │   ├── ToolCallLog.jsx     # Collapsible tool call/result pairs
│   │   ├── FinalOutput.jsx     # Run-level output + citations
│   │   ├── StatusBadge.jsx     # Reusable status pill
│   │   └── EmptyState.jsx      # Idle state screen
│   ├── hooks/
│   │   └── useRunSimulator.js  # useReducer + MockEventEmitter integration
│   ├── utils/
│   │   └── format.js           # Time + quality score formatters
│   ├── runReducer.js           # Pure state machine for all event types
│   ├── App.jsx
│   └── main.jsx
├── mock/
│   ├── emitter.js              # setTimeout-driven fixture replayer
│   └── fixtures/
│       ├── run_success.json    # Full success scenario
│       └── run_error.json      # Error mid-run scenario
├── DECISIONS.md
└── README.md
```

## Architecture Notes

**State machine:** All run state flows through `runReducer` — a pure reducer with no side effects. Each event type maps to a specific state transformation. The `useRunSimulator` hook wires the mock emitter to `useReducer`.

**Timing:** Each fixture event carries a `_delay` field (milliseconds since previous event). The `MockEventEmitter` replays these with `setTimeout` chains, stripped before delivery to the reducer. This makes the run feel live without needing a real backend.

**Parallel groups:** `buildDisplayRows()` in `AgentRunPanel` de-duplicates parallel group members into a single `ParallelGroup` row while preserving insertion order for sequential tasks. The `parallelGroups` map in state tracks membership.

**Cancelled state:** Modelled as a distinct status (`cancelled`) with `cancelReason` and `cancelMessage` fields on the task. The `StatusBadge` and `TaskCard` render it as a positive/neutral resolved state — see `DECISIONS.md`.

## Known Gaps (with more time)

- **No live elapsed timer on individual tasks** — task-level duration would help analysts see which step was the bottleneck.
- **No keyboard navigation** — task cards should be keyboard-accessible accordions.
- **No accessibility labels** — ARIA roles on status badges and live regions on updating content would be needed for production.
- **No persistence** — completed runs aren't saved; a run history sidebar would be valuable for analysts comparing multiple queries.
- **Fixture can't be re-played mid-stream smoothly** — switching fixture while a run is in-progress stops the old emitter but the state reset has a 50ms gap that could theoretically cause a dropped first event. A proper state machine (idle → running → done) would gate start more cleanly.
- **Quality score bar not visualised** — the `quality_score` float is shown as a percentage label; a mini progress bar or colour ramp would be more scannable.

## Submission Note

The hardest agentic state to make legible was the **retry sequence**: a task that transitions `running → failed → running → cancelled`. The challenge is that each state transition carries different meaning — the first `failed` is a transient error (rate limit), the second `running` is optimistic recovery, and the `cancelled` is actually a positive outcome. Rendering this as a linear status badge loses the history. My solution was the `failedOnce` boolean on task state, which persists across transitions and drives the `RetryBadge` component — showing "↺ retrying" while running, "↺ recovered" on complete, or "✕ failed permanently" if the final status is still failed.

**One schema change I'd make:** Add a `previous_status` field to `task_update` events. Currently the frontend has to infer retry by tracking whether a task ever hit `failed` before going back to `running`. A `previous_status: "failed"` on the recovery event would make this explicit and remove the need for the `failedOnce` accumulator in the reducer.
