# POE | Narrative and consequence

The Predictive Outcome Engine evaluates possible sequences using an observer’s facts, a behavioral projection, goals, constraints and authored causal rules. A bounded search produces a recommendation and alternatives. Its trace records the effective inputs and search limits so the decision can be replayed on a compatible engine.

Read the [gate request](fixtures/goal-directed.v0.1.0.json). The initial stock is zero. Gathering adds one unit; building requires at least two. The designer supplied those operations and the goal. The planner can compose gather, gather, build. This file contains the request, not a recorded execution.

The optional candidate generator can narrow first-step choices to authorized action IDs. It cannot invent executable rules. Forecasts describe hypothetical consequences; empirical accuracy requires comparison with suitable observations. Neither fixture requires live model inference to interpret.
