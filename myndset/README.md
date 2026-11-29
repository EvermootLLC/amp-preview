# MYNDSET | Identity

The v0.3 profile records one entry per signal key: typed value, explanation, basis, confidence, method and update time. A Big Five value of zero is a low score; null means unknown. An explanation can describe the reasoning behind an inference, while confidence and evidence remain separate.

POE consumes a smaller projection. Compare `identity.projection.action_weights` in the [bridge](../integrations/bridge-scene/request.json) and [gate](../poe/fixtures/goal-directed.v0.1.0.json) requests. A weight describes an actor’s preference; it does not measure the probability that an action succeeds.

Role-conditioned learning can use confirmed gameplay choices under the applicable policy. In the upstream bridge test, a synthetic courier’s choice yields a bounded shift from 50 to 51. Redelivering the same observation after restoring the identity is rejected. See the [actual assertions](../docs/evidence.md). The coefficient is authored for the fixture; it is not an empirical personality finding.
