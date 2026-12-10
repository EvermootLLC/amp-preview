<p align="center">
  <img src="assets/branding/amp-banner.png" alt="AMP | ARK, MYNDSET, POE" width="100%">
</p>

# AMP

**The Evermoot Intelligence Ecosystem | Technical Preview**

AMP is Evermoot's agentic AI architecture for interactive simulation experiences. It combines structured contextual intelligence, individualized behavioral identity and predictive causal reasoning to support meaningful interactions within persistent simulated realities.

**ARK provides context, MYNDSET provides character, and POE provides causality.**

## Generative AI within AMP

AMP provides structured intelligence through which large language models (LLMs) can participate in persistent, consequential simulated realities. ARK supplies authorized context, MYNDSET supplies behavioral identity, and POE evaluates possible consequences. LLMs can interpret natural language, propose supported actions, assist semantic reasoning and generate character-consistent dialogue or narrative. Generated text is not authoritative world state.

The [Design Guide](AMP-Design-Guide-v0.3-Preview.md) proposes four reasoning routes:

| Level | Route | Intended use |
| --- | --- | --- |
| 1 | Traditional AI | Routine rules and established behavior |
| 2 | Probabilistic judgment | Lightweight contextual choices |
| 3 | AMP reasoning | Structured decision evaluation and causal planning |
| 4 | LLM generation | Complex semantic interpretation, candidate generation and creative expression |

These are selectable routes, not mandatory stages. Model independence and selective inference are design objectives; cost, latency and quality advantages require measurement. The host validates executable proposals and confirms actual effects. See [MYNDGAMES](myndgames/) for documented integration scope and [GAIMS](gaims/) for intended orchestration.

## Explore Evermoot

- [Founder | Kris Jones](https://evermoot.com/kris-jones)
- [Investor pitch deck](https://evermootllc.github.io/investor-deck/)
- [Colonai mock prototype](https://colonai.gaims.ai/)
- [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/)

## Try the AMP Observatory

**[Open the live Observatory HUD](https://evermootllc.github.io/investor-deck/colonai-hud/)** to explore Everhome, a simulated colony. Select a settler, change a MYNDSET trait or coin balance, and compare their Tool budget vote, the council tally, and the outcomes POE predicts. Open a council dispute to see how support breaks down by race, culture, and faith.

## Investor and technical review

| Document | Purpose |
| --- | --- |
| [Investor Review Brief](Evermoot-Investor-Review-Brief.md) | Standalone starting point for independent human and LLM-assisted due diligence |
| [AMP Design Guide v0.3 Preview](AMP-Design-Guide-v0.3-Preview.md) | Selective architectural design and proposed operational mechanisms |
| [Technical audit](docs/technical-audit.md) | Selected TypeScript and Rust excerpts and expected integration assertions |
| [Evidence and provenance](docs/evidence.md) | Pinned upstream revision, public fixtures and verification limits |

This repository is a selective technical preview. It does not distribute the full proprietary implementation or establish production readiness. Distinguish design proposals, authored examples, input fixtures, source excerpts and independently reproduced results.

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

**Character · How agents act, and why.**

MYNDSET models and evolves behavioral identity for humans and AI agents through traits, values, motivations, observations, and context-dependent decision policies. Its three core capabilities are behavioral modeling, behavioral reasoning, and experiential learning. Identity informs decisions, and observed decisions provide contextual evidence for refining identity. Its action preferences represent modeled tendencies, not guaranteed behavior or calibrated outcome probabilities.

[Explore MYNDSET →](myndset/)

### POE | Predictive Outcome Engine
<p align="center">
  <img src="assets/branding/poe.png" alt="POE banner" width="100%">
</p>

**Causality · What could happen next, and why.**

POE explores hypothetical causal outcomes and branching narratives informed by ARK's world context and MYNDSET's behavioral projections. Its current modules include multi-step scenarios, stochastic sampling, and offline forecast evaluation. Authored probabilities are assumptions unless independently validated.

[Explore POE →](poe/)

## Experiential Learning

*“You learn more about a person from an hour of play than you do in a year of conversation.”* (Attributed to Plato\*)

**AMP generates contextual behavioral data from signals inferred through decision-making.**

Interactive experiences expose participants to competing values, motivations, incentives and priorities. ARK supplies the circumstances, available knowledge and relationships surrounding a decision. MYNDSET interprets confirmed observations to infer behavioral signals and refine identity models under applicable learning policies. POE evaluates potential consequences and causal relationships; the host confirms actual actions and outcomes.

```mermaid
flowchart LR
 C[ARK context] --> D[Participant decision]
 I[MYNDSET identity] --> D
 P[POE causal evaluation] --> D
 D --> H[Host-confirmed observation]
 H --> L[Policy-governed signal inference]
 L --> I
```

This feedback loop is intended to support adaptive gameplay, persistent behavioral profiles across compatible experiences, individualized autonomous agents and behavioral research. Human profile learning requires authorization and must distinguish roleplay from evidence of personal identity. Empirical inference accuracy and cross-experience generalization remain validation objectives.

[Explore MYNDSET's experiential learning architecture →](myndset/#experiential-learning)

\*Quotation commonly attributed to Plato; original attribution unverified.

## Interaction and development infrastructure

- [Mechanics Dictionary](mechanics/): proposed semantic interaction vocabulary and representative protocols.
- [GAIMS](gaims/): intended development, authoring and orchestration infrastructure.
- [MYNDGAMES](myndgames/): documented host integration and receipt reconciliation.

## How AMP works

The host supplies confirmed events, rules, and the facts an actor can observe. ARK organizes this context; MYNDSET supplies the actor’s preferences; POE explores possible consequences. The host validates a proposed action and records what actually happened.

In the [bridge request](integrations/bridge-scene/request.json), a courier knows the crossing is unsafe and favors warning the caravan. POE can evaluate what the warning would achieve. Only the host can confirm it was delivered.

## POE decision intelligence

The [gate request](poe/fixtures/goal-directed.v0.1.0.json) shows how a designer can specify operations and a goal without writing the entire plan. With no stock on hand and two units required to build, the planner can compose two gathering actions followed by construction. The fixture contains the inputs; running the private engine produces the decision trace.

```mermaid
flowchart LR
 C[ARK context] --> D[Decision evaluation]
 I[MYNDSET character] --> D
 P[POE causal reasoning] --> D
 M[Enabled mechanics] --> D
 D --> H[Host validation and execution]
 H --> E[Confirmed events]
 E --> C
 E --> I
```

The diagram illustrates the intended feedback loop; the public bridge fixture covers selected portions.

## Technical evidence

[Capability status matrix](docs/capabilities.md) · [Historical CI and validation records](evidence/) · [Behavioral differentiation benchmark](evidence/benchmarks/behavioral-differentiation.md)

Historical upstream CI records establish successful bridge recovery and MYNDSET policy tests, with selected checkpoint measurements. These are bounded fixture results, not production benchmarks or independently reproduced execution.


The [technical audit](docs/technical-audit.md) documents selected upstream implementation excerpts and expected assertions for observer isolation, bounded learning, recommendation replay and receipt recovery. The [evidence guide](docs/evidence.md) identifies the pinned revision and checks requiring an upstream build. The two public JSON requests are inputs, not recorded execution traces. No production decision-performance or end-to-end behavioral benchmark is asserted here.

## Scenarios

### Everhome walkthrough: Sela’s firewood purchase

Sela Wren bought firewood after work. What price would make her buy a ration or keep her coins instead?

1. In the [live HUD](https://evermootllc.github.io/investor-deck/colonai-hud/), expand **Economy**. Under **Wages & purchases**, tap **Replay Sela’s firewood purchase**. The recorded transaction shows her hunger, need for warmth, and preferred coin reserve. Her MYNDSET traits and values help set that reserve.
2. Leave **Ration price** fixed and raise **Firewood price** one coin at a time. Watch **Choice** and **Balance** in the **Recorded** and **Replay** columns. Even while Sela still chooses firewood, each extra coin leaves her with less. Once it costs more than she has, she must buy a ration or save.
3. Follow **Tool vote** as you move the slider. If her remaining balance crosses her voting threshold, Sela switches between **Buy tools** and **Save coin**. Watch her seat move in the **Buy : save** tally, then compare the POE percentages for **New tools**, **Savings**, and **Idle shop**. A different purchase can leave her on the same side of the vote. In that case, the tally and forecast stay the same.

The replay uses the original transaction and holds the other settlers’ votes fixed, so you can trace any shift in the forecast back to Sela.

### The signet at the ferry

As Eda boards a ferry, Mara spots Ilen’s signet. Mara owes Ilen a debt. The boat is about to leave. Who should she tell?

1. **ARK tracks who knows what.** Ilen is injured at the tollhouse. Eda knows because she visited him. Mara recognizes the ring, but she has yet to learn where Ilen is. She can point someone to Eda.
2. **MYNDSET explains Mara’s choice.** Gratitude gives Mara a reason to act. Fear of exposing Ilen makes her reluctant to call out in public. She chooses to speak privately to Sen, a healer she trusts.
3. **POE compares what could follow.** Alerting Ren could bring the watch to Eda quickly and draw attention to the family. Telling Sen could keep the inquiry private if Sen reaches Eda in time and Eda agrees to talk. Staying silent could let the lead sail away, though Eda might seek help herself.

**What happens in the example?** The game host confirms that Mara reaches Sen. Sen asks Eda privately, and Eda chooses to share the location. Sen takes a healer’s kit and sets out for the tollhouse. The recorded events end at departure, so Ilen’s treatment is still an open outcome.

### Lord of the Kings | Kings War

[Read the full Burning Forest conceptual walkthrough](scenarios/lord-of-the-kings/burning-forest.md).

Three factions inhabit a shared world: Humans, Elves, and Orcs. Humans and Orcs are at war, while the Elves remain neutral. A Human leader seeks Elven support. Knowing that the Elves regard a nearby forest as sacred, the leader considers destroying it and falsely attributing responsibility to the Orcs.

- **ARK | Context:** Represents faction relationships, cultural beliefs, historical events, and the distinction between confirmed facts and what each actor knows or believes.
- **MYNDSET | Character:** Shapes the strategies each leader would consider through values, motivations, loyalty, risk tolerance, and willingness to deceive. Different behavioral profiles can favor different approaches under the same circumstances.
- **POE | Causality:** Explores candidate strategies and their potential consequences, including Elven intervention, investigation, refusal, exposure of the deception, internal dissent, and shifting alliances.

The scenario illustrates how competing incentives, cultural values, asymmetric knowledge, and individual behavior can influence collective decisions. The host remains authoritative over actions and confirmed outcomes; forecasts are hypothetical.

**Status:** Conceptual design scenario illustrating AMP's broader strategic reasoning objectives, not a recorded runtime execution or empirically validated forecast.

### Emergent Civilization | Children of the Ember

[Read the Emergent Civilization walkthrough](scenarios/Emergent_Civilization.md). Four illustrative civilizations emerge from shared Dwarven and Orcish ancestry under different geographical, historical and economic circumstances. The scenario explores LLM-assisted generation of persistent cultures, faiths, naming conventions and institutions within host-validated world rules.

**Status:** Conceptual design, not recorded runtime execution.

## World Databases

These six workbooks show how designers can give AMP the facts, relationships, and rules behind a character’s decision.

| Workbook | What it demonstrates for AMP |
| --- | --- |
| [Dungeons & Dragons](world-databases/Dungeons%20%26%20Dragons/AMP-DnD-Ontology.xlsx) | Mara recognizes a signet as a ferry departs. Follow what she knows through ARK, how loyalty and discretion shape her choice in MYNDSET, and what telling the watch could set in motion in POE. |
| [Westeros](world-databases/Game%20of%20Thrones/AMP-Westeros-Ontology.xlsx) | Dated records distinguish where a site lies from who controls it. Routes, trade obligations, and reports give AMP the context to evaluate a shipment. |
| [Middle-earth](world-databases/Lord%20of%20the%20Rings/AMP-Middle-earth-Ontology.xlsx) | A host recognizes the seal on a traveler’s letter after dusk. Hospitality and concern for the household shape whether the host offers shelter, seeks a guarantor, or turns the traveler away. |
| [Earth](world-databases/Earth/AMP-Earth-Ontology.xlsx) | A researcher has checked a country’s regional classification, but the editor has yet to receive it. AMP can track who knows the result as the editor decides whether to publish or wait. |
| [Roman Empire, AD 69](world-databases/Roman%20Empire/AMP-Roman-Empire-AD69.xlsx) | A market-stall petition reaches the wrong office in Cologne. A clerk can consult a dated register to determine which authority can hear it. |
| [Star Wars](world-databases/Star%20Wars/AMP-Star-Wars.xlsx) | When an empire forms, the host defines where its offices have authority. Residents learn of the new government at different times through announcements and local reports. |

---

**evermoot | Rooted in Reality.**
