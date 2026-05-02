# DECISIONS.md

## 1. Agent Thoughts — Visibility Strategy

**Decision:** Agent thoughts are shown, but collapsed by default behind a clickable toggle — both at the coordinator level (a persistent bubble above the task list) and at the task level (a small "agent reasoning ▼" link inside each task card).

**Why:** The primary user is a financial analyst, not a developer. Analysts want to trust the output and understand *what was done*, not debug *why the agent chose to do it*. Surfacing every thought inline would bury the task list in cognitive overhead. However, hiding thoughts entirely would prevent power users and trust-builders from verifying the coordinator's reasoning — which is actually valuable for adoption. The collapsed-by-default pattern is a well-established pattern for progressive disclosure: the information is findable without being forced.

Coordinator thoughts are given a persistent, visually distinct bubble (violet) rather than being tucked into a task, because the coordinator's reasoning spans the whole run and gives context before any task appears. Task-level thoughts (like t_005's synthesis reasoning) are attached inline to the task they informed.

**What would make me reconsider:** User research showing analysts *do* want to see thoughts expanded by default — e.g. if they're presenting runs to clients and need to narrate reasoning. Alternatively, if agent thoughts proved consistently unreliable (inaccurate post-hoc rationalisations rather than genuine planning), I'd remove them entirely rather than erode trust.

---

## 2. Parallel Task Layout

**Decision:** Parallel groups are wrapped in a visually bracketed section: a "parallel · N tasks" header with a lane-icon, a left-side vertical blue rail connecting all tasks in the group, and a "merge" footer rule. Tasks within the group stack vertically (not side-by-side) but share the visual rail that signals simultaneity.

**Why:** True side-by-side columns break down immediately on any non-wide viewport and introduce a horizontal reading axis that conflicts with a vertically-scanned activity feed. The vertical rail + bracket pattern is borrowed from CI/CD systems (GitHub Actions job groups, Buildkite pipelines) — users in technical-adjacent roles recognise it as "these things ran together." The "parallel · N tasks" label makes the meaning explicit for users who don't recognise the pattern. The "merge" footer closes the bracket visually and signals that the parallel phase is complete as a unit.

The blue rail colour was chosen because blue is already the "running" status colour — it reinforces that these tasks fired simultaneously as an active group.

**What would make me reconsider:** Analyst feedback that the rail/bracket metaphor is confusing and they'd prefer a "Group: Peer Fetches" accordion that collapses the parallel tasks entirely. That would be cleaner for skimmability but would hide real-time progress. I'd also reconsider if the layout broke on iPad-width viewports (768px), where a 2-column card layout might actually work.

---

## 3. Partial Outputs (`is_final: false`)

**Decision:** Intermediate partial outputs are shown inline as a streaming preview, styled differently (blue-tinted, with an animated pulsing dot and "streaming…" label) from final outputs (green-tinted, with a checkmark and quality score). When a final output arrives, the streaming preview is replaced by the final output — the UI does not accumulate a log of intermediates.

**Why:** The streaming partial is the most useful live signal available while a task runs — it shows the analyst that real work is happening and gives them early signal on the direction of the finding. Hiding it entirely until `is_final: true` would make the task feel like a black box. Accumulating every intermediate as a scrollable log would be noisy and misleading (earlier partials may be superseded or wrong). The "replace on final" pattern is familiar from streaming LLM responses and chat interfaces — it's cognitively natural.

The visual distinction (blue vs green, streaming vs output label) ensures the analyst never mistakes a partial for a completed finding.

**What would make me reconsider:** If analysts frequently referenced partial outputs in their notes or cited them in conversations — evidence the intermediates are independently useful. In that case I'd add a "show history" toggle that reveals the intermediate log. I'd also reconsider if partial outputs were frequently misleading relative to the final (i.e., they often contradicted the final result) — in that case I'd suppress them entirely.

---

## 4. `cancelled` with `reason: "sufficient_data"`

**Decision:** Cancelled tasks render with a sky-blue "✓ sufficient data" badge, a sky-blue left icon (matching the "complete" checkmark shape, not the failure X), and a dimmed label. The cancel message is shown in italicised sky text below the label. The task reads as *resolved*, not failed.

**Why:** This is arguably the most trust-sensitive state in the whole panel. If an analyst sees a task marked with red/orange/warning colouring, they will worry. But the coordinator's cancellation here is a positive signal — it means the system was smart enough to stop redundant work. "Sufficient data" needs its own semantic slot that sits between "complete" and "neutral": it succeeded at the system level even though the individual task didn't finish.

Sky blue (distinct from the green of "complete" and the red of "failed") signals *resolved but different*. The checkmark icon reinforces resolution. The italic cancellation message ("3 of 4 peers fetched. Coordinator proceeding...") gives the analyst a concrete explanation, not a vague label.

I explicitly avoided the word "cancelled" in the badge text — to a non-technical analyst, "cancelled" sounds like something went wrong.

**What would make me reconsider:** If analysts in user testing consistently interpreted the sky-blue badge negatively, or asked "why did this one stop?" despite the message, I'd add a tooltip that explains the coordinator's decision-making. If the product team wanted to hide this state entirely (treating it as an internal implementation detail), I'd roll it into "complete" with a footnote.

---

## 5. Task Dependency Display

**Decision:** Dependencies are shown as a small `after t_001, t_002` label in the task header (metadata-level), not as graph edges or explicit dependency visualization. When a dependency was cancelled (t_004 is not in t_005's `depends_on`), the UI simply shows t_005's actual dependency list — which already excludes the cancelled task. No "incomplete dependency" warning is shown.

**Why:** The coordinator already resolved the dependency concern before spawning t_005 — it excluded t_004 from `depends_on` precisely because it had sufficient data. The frontend's job is to represent state faithfully, not to second-guess the coordinator's decisions. Drawing a graph edge to a cancelled task would imply the synthesis is somehow compromised, which contradicts what the coordinator explicitly decided.

The `after t_001` text metadata is enough for an analyst to understand ordering ("this ran after the data fetches") without needing to interpret a graph. A full DAG visualisation would be impressive but requires significant screen real estate and adds visual complexity that doesn't serve the primary use case (understanding what happened, not debugging the execution graph).

**What would make me reconsider:** If analysts frequently asked "why did the synthesis start so late?" or "did it wait for all the peer data?" — evidence they want to understand the dependency chain visually. In that case I'd add a simple linear timeline view (swimlane chart) as an optional "execution timeline" tab alongside the task list. I'd also reconsider if the `depends_on` array were used more dynamically (e.g., tasks with 8+ dependencies) where the text label becomes unwieldy.
