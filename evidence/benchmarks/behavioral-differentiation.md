# MYNDSET | Behavioral differentiation benchmark

## Existing executed policy projection evidence

Historical upstream [run 44011983071](https://github.com/KrispyJones/evermoot-ecosystem/actions/runs/44011983071), [MYNDSET job 133800904819](https://github.com/KrispyJones/evermoot-ecosystem/actions/runs/44011983071/job/133800904819), November 17, 2026 UTC, was returned by a workflow search for revision `49510866aeff4b2ec2020366b0af77a9b2b25b2e`. The job logs report six test files and 79 tests passed, including 32 conditional-policy runtime tests. The pinned test source was inspected.

The synthetic duty fixture defines two available actions, defend and leave, with a matching role-duty observation. Its assertions specify the following normalized preferences:

| Policy configuration | Defend | Leave |
| --- | ---: | ---: |
| Active increased-likelihood policy | 2/3 | 1/3 |
| Active decreased-likelihood policy | 1/3 | 2/3 |
| Inactive or indeterminate policy | 1/2 | 1/2 |

These are expected values in the inspected test source, supported by the historical suite pass, not raw logged projection outputs. The test also checks explicit action binding, profile ownership, missing or conflicting conditions and normalization. This demonstrates conditional preference differentiation in a synthetic contract test. It does not establish trait validity, downstream action selection or improved gameplay.

## Proposed end-to-end benchmark

**Status:** specified, not executed. Hypothesis: individualized MYNDSET profiles produce distinguishable, contextually coherent choices relative to shared identity under identical world conditions.

### Experimental design

Use three synthetic dilemmas: sharing scarce food, responding to a duty request, and choosing whether to disclose a sensitive report. For each, freeze world state, observer knowledge, action bindings, objectives, host rules and reasoning budget. Use contrasting authored profile policies and a shared neutral profile. Pre-register the exact profiles, bindings and expected directional contrasts before execution. Do not tune after seeing test outcomes without recording a new version.

| Arm | Configuration |
| --- | --- |
| A | Shared neutral identity, same ARK and POE |
| B | Individualized MYNDSET, same ARK and POE |
| C | Individualized MYNDSET with a controlled contextual change (separate sensitivity test) |

Run deterministic replay for every configuration. If stochastic behavior is enabled, use 30 paired seeds per dilemma as a proposed pilot, with the same seeds across arms. Report actual sample size and uncertainty; this is not a power calculation.

### Metrics and pilot gates

- Projection differentiation: total variation distance between normalized action preferences (one half of the sum of absolute differences).
- Decision differentiation: compare actual selected-action distributions, not just weights.
- Directional coherence: predeclared profile-policy expectations; report mismatches.
- Context sensitivity: change one relevant observation and measure the response separately.
- Integrity: zero unauthorized actions or hidden-fact disclosures in the controlled fixtures.
- Replay: identical deterministic traces under identical inputs and compatible engine versions.
- Performance: projection and decision latency, host latency, model calls, tokens and cost where measured.

Proposed pilot acceptance: at least two distinct selected actions across contrasting profiles in each dilemma, positive differentiation relative to the shared baseline, and no reduction below a preregistered coherence threshold. Define the numeric coherence threshold and stochastic effect-size target before running; neither has been established here.

### Results

No end-to-end benchmark results are available in this publication. Record all runs, failures, configuration revisions and raw or sanitized traces using the [capture contract](../execution-traces/capture-contract.md). Do not treat the historical policy suite as an end-to-end benchmark result.
