# Design notes

These notes come from the conversation that produced the skill (2026-12-17). The skill is a first draft, harness
agnostic, with signal thresholds left qualitative so real use can calibrate them.

Reframing is a diagnostic operation, not by itself a corrective one. What to correct depends on what the agent finds
when it reframes. Without that, the skill would only tell the model to reflect now and then, which does not by itself
improve behavior. The skill runs three operations:

- Orient: establish where I am.
- Diagnose: establish why my current trajectory may be a problem.
- Intervene: pick a corrective strategy that fits the diagnosis.

## 1. Signal-driven intervention

| Dominant signal           | Intervention                                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| Excessive recursive depth | Decompose, delegate and establish orchestration boundaries.                                  |
| Assumption accumulation   | Audit dependencies and independently verify foundational assumptions.                        |
| Local stagnation          | Change approach, seek assistance or escalate model capability.                               |
| Semantic drift            | Reconnect current activity to the original intent.                                           |
| Myopia                    | Evaluate progress against higher-level success criteria.                                     |
| Diminishing returns       | Reevaluate the cost-benefit ratio and stopping conditions.                                   |
| Context aging             | Refresh knowledge of the environment and invalidate stale assumptions.                       |
| Coordination failure      | Reconsider ownership, task boundaries and information flow.                                  |
| Contradictory evidence    | Reconsider the mental model rather than attempting to reconcile every contradiction locally. |

Do not intervene on every signal detected. Find the dominant signal, or the cause that several signals share.

## 2. How far back to step

The depth is adaptive. Reframing does not always go back to the original intent. The frames, from widest to
narrowest:

1. Original intent
2. Objective
3. Strategy (how have we chosen to achieve it? Reconsider the approach and reorganize execution beneath it.)
4. Task
5. Subproblem
6. Implementation

The governing rule: reframe to the lowest level that contains the cause of the problem, not merely its symptoms.

- A subproblem that exposes a flawed architecture: step back to strategy.
- A sound architecture under a misguided objective: step back to the objective.

The original intent stays the final reference point, but it does not need reconsidering every time.

## 3. Reframing as an orchestration primitive

Reframing can change the shape of the agent system itself.

- Before: a single agent accumulates nested responsibilities.
- After: nested cognitive responsibilities become explicit agent responsibilities.

So multi-agent orchestration need not be prescribed at the start of a task. The team's shape can emerge as cognitive
load calls for it. The reverse holds too: when orchestration overhead becomes the dominant problem, reframing can
collapse the hierarchy back into a single agent.

## 4. Evaluating it

Instrument the harness to record each reframe as structured data:

```json
{
  "signal": "assumption_accumulation",
  "from_frame": "subproblem",
  "to_frame": "strategy",
  "intervention": "independent_verification",
  "outcome": "found_invalid_foundational_assumption"
}
```

Over time, measure:

- Whether models recognize the need to reframe without a human stepping in.
- Whether they pick the right depth.
- Whether the diagnosis leads to an intervention that works.
- Whether needless reflection costs more than it saves.
- Whether different model families show different failure patterns.

Those trajectories could also become training data for a dedicated supervisory model.

The larger idea: an agent should be able to change not only its plan but how it organizes its own problem solving,
in response to what it observes of its own cognition. That is what makes this more useful than ordinary
self-reflection.
