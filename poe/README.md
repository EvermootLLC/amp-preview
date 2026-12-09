# POE | Predictive Outcome Engine

**Causality | What could happen next, and why.**

POE evaluates possible actions, competing objectives and hypothetical consequences within structured realities. It uses observer-scoped context from [ARK](../ark/) and behavioral preferences from [MYNDSET](../myndset/) alongside authored rules and constraints.

## Reasoning responsibilities

| Responsibility | Description |
| --- | --- |
| Causal modeling | Represent action preconditions, effects and dependencies |
| Candidate evaluation | Compare available actions against objectives and constraints |
| Goal-directed planning | Compose permitted actions into possible sequences |
| Predictive outcomes | Explore hypothetical future states |
| Uncertainty | Represent conditional or stochastic outcomes where supported |
| Behavioral reasoning | Incorporate preferences without confusing them with success probabilities |
| Observer intelligence | Reason from the participant's available facts |
| Narrative progression | Explore consequences that may create new situations |
| Forecast evaluation | Compare forecasts with confirmed observations when suitable data exists |

These describe the architectural scope; the public fixtures disclose a narrower bounded planning contract.

## Prediction, evaluation and planning

Prediction describes possible consequences. Evaluation compares their desirability or significance under specified objectives. Planning searches for sequences that could achieve a goal. None of these operations commits authoritative world state.

```mermaid
flowchart TD
 C[Observer context] --> R[Bounded reasoning]
 I[Behavioral projection] --> R
 G[Goals and constraints] --> R
 A[Authored causal rules] --> R
 R --> T[Recommendation and trace]
 T --> H[Host validation]
 H --> O[Confirmed outcome]
```

## Public planning contract

The Predictive Outcome Engine evaluates possible sequences using an observer’s facts, a behavioral projection, goals, constraints and authored causal rules. A bounded search produces a recommendation and alternatives. Its trace records the effective inputs and search limits so the decision can be replayed on a compatible engine.

Read the [gate request](fixtures/goal-directed.v0.1.0.json). The initial stock is zero. Gathering adds one unit; building requires at least two. The designer supplied those operations and the goal. The planner can compose gather, gather, build. This file contains the request, not a recorded execution.

The optional candidate generator can narrow first-step choices to authorized action IDs. It cannot invent executable rules. Forecasts describe hypothetical consequences; empirical accuracy requires comparison with suitable observations. Neither fixture requires live model inference to interpret.


The gate example is a minimal non-consumptive stock prerequisite: its build rule sets the gate flag without deducting stock. A resource-consuming construction mechanic would require a corresponding effect and host validation.

## Reasoning boundaries

The gate request specifies maximum depth 3, beam width 16, 100 expansions and 1,000 rule evaluations. These are fixture configuration values, not measured throughput or latency. Candidate generation is optional and constrained to authorized action IDs. Hypothetical effects and authored probabilities are not confirmed outcomes or calibrated forecasts.

The host remains authoritative. The Design Guide proposes additional cross-system arbitration and reasoning routing; ownership and implementation of those proposals require reconciliation with the private runtime.

## LLM-assisted reasoning and candidate generation

An LLM can assist semantic interpretation of objectives, suggest relevant alternatives and articulate possible consequences in natural language. In the documented optional candidate-generator boundary, first-step choices are restricted to authorized action IDs. The model cannot invent executable rules or bypass preconditions, constraints and host validation.

POE evaluates structured candidates using observer facts, behavioral projections, authored causal rules and search bounds. LLM-generated explanations or hypotheses are not calibrated probabilities, verified causal effects or confirmed history. Routine bounded planning can operate without live model inference; more complex semantic tasks may use an LLM under the proposed reasoning hierarchy. The public fixtures do not establish measured LLM-assisted planning quality or inference cost.

## Applications

A settlement might compare purchasing grain, negotiating a delivery or waiting. Different goals, available information and behavioral preferences could alter the evaluation. This is an illustrative application, not a recorded POE run.

## Technical integration and evidence

- [Goal-directed request](fixtures/goal-directed.v0.1.0.json)
- [Bridge request](../integrations/bridge-scene/request.json)
- [Technical audit](../docs/technical-audit.md)
- [Evidence and provenance](../docs/evidence.md)
- [Design Guide](../AMP-Design-Guide-v0.3-Preview.md)

The disclosed audit includes expected recommendation and replay assertions. Public evidence does not establish measured forecast calibration, production latency, multi-agent planning performance or autonomous execution of the recommendation.

---

**evermoot | Rooted in Reality.**
