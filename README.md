<p align="center">
  <img src="assets/branding/amp-banner.png" alt="AMP | ARK, MYNDSET, POE" width="100%">
</p>

# AMP

**The Evermoot Intelligence Ecosystem | Technical Preview**

AMP unifies three complementary systems for intelligent, adaptive games and interactive applications: **ARK provides context, MYNDSET provides identity, and POE provides narrative.**

## Try the AMP Observatory

**[Open the live Observatory HUD](https://evermootllc.github.io/investor-deck/colonai-hud/)** to explore Everhome, a simulated colony. Select a settler, change a MYNDSET trait or coin balance, and compare their Tool budget vote, the council tally, and the outcomes POE predicts. Open a council dispute to see how support breaks down by race, culture, and faith.

[View the Evermoot investor pitch deck](https://evermootllc.github.io/investor-deck/) · [Play the Colonai mock prototype](https://colonai.gaims.ai/)

## Core technologies

### ARK | Agentic Reality Kit
<p align="center">
  <img src="assets/branding/ark.PNG" alt="ARK banner" width="100%">
</p>

**Context · What exists, what happened, and what is known.**

ARK models world state, entities, relationships, factions, cultures, simulation time, and objective and observer-specific knowledge. It processes host-confirmed events while the game or application remains authoritative over state changes.

[Explore ARK →](ark/)

### MYNDSET
<p align="center">
  <img src="assets/branding/myndset.png" alt="MYNDSET banner" width="100%">
</p>

**Identity · How agents act, and why.**

MYNDSET models behavioral identity for humans and AI agents through traits, values, motivations, observations, and context-dependent decision policies. Its action preferences represent modeled tendencies, not guaranteed behavior or calibrated outcome probabilities.

[Explore MYNDSET →](myndset/)

### POE | Predictive Outcome Engine
<p align="center">
  <img src="assets/branding/poe.png" alt="POE banner" width="100%">
</p>

**Narrative · What could happen next, and why.**

POE explores hypothetical causal outcomes and branching narratives informed by ARK's world context and MYNDSET's behavioral projections. Its current modules include multi-step scenarios, stochastic sampling, and offline forecast evaluation. Authored probabilities are assumptions unless independently validated.

[Explore POE →](poe/)

## How AMP works

The host supplies confirmed events, rules, and the facts an actor can observe. ARK organizes this context; MYNDSET supplies the actor’s preferences; POE explores possible consequences. The host validates a proposed action and records what actually happened.

In the [bridge request](integrations/bridge-scene/request.json), a courier knows the crossing is unsafe and favors warning the caravan. POE can evaluate what the warning would achieve. Only the host can confirm it was delivered.

## POE decision intelligence

The [gate request](poe/fixtures/goal-directed.v0.1.0.json) shows how a designer can specify operations and a goal without writing the entire plan. With no stock on hand and two units required to build, the planner can compose two gathering actions followed by construction. The fixture contains the inputs; running the private engine produces the decision trace.

## Supporting infrastructure

[MYNDGAMES](myndgames/) connects AMP to the host and reconciles action receipts. The [evidence guide](docs/evidence.md) identifies the source revision, the included fixtures, and the checks that require an upstream build.

---

**evermoot | Rooted in Reality.**
