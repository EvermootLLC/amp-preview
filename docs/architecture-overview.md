<p align="center">
  <img src="../assets/branding/amp-banner.png" alt="AMP | ARK, MYNDSET, POE" width="100%">
</p>

# AMP

**The Evermoot Intelligence Ecosystem | Technical Preview**

**Agentic architecture for emergent simulation experiences.**

*Pre-seed technical preview. Read-only documentation and exploratory demonstrations; no public SDK or installation required.*

Agentic systems need persistent context, consistent behavioral identity and coherent causal reasoning across interactions. Language models provide semantic reasoning and generative expression, while applications need structured state, explicit behavioral preferences and authoritative execution that persist independently of any individual model response.

AMP provides a reusable intelligence architecture that externalizes context, character and causality from the language model. Simulation games are the initial commercial application: their persistent worlds, competing interests and consequential decisions provide a foundation for developing and evaluating the architecture. The same architectural principles can inform other interactive agentic environments.

**Context. Character. Causality.**

- **ARK:** Models realities, relationships, institutions, knowledge and history.
- **MYNDSET:** Models and evolves human and artificial behavioral identities.
- **POE:** Evaluates potential outcomes, causal relationships and multi-step strategies.

Together, these systems support context-aware, identity-informed reasoning and experiential learning within persistent simulated realities. AMP is designed to work across traditional AI, probabilistic judgment, structured planning and generative models, with the host application retaining authority over execution.

| Architectural boundary | Purpose |
| --- | --- |
| Objective reality and subjective belief | Preserve observer-specific knowledge within a shared world. |
| Behavioral identity and situated identity | Reuse profiles without transferring world-specific knowledge, roles or authority. |
| Preferences and permissions | Inform behavior without granting executable authority. |
| Hypothetical and confirmed outcomes | Keep predictions separate from authoritative history. |
| Generated expression and execution | Validate proposed actions through host-defined rules. |
| Observations and learning | Refine identity through authorized, contextual evidence. |

## Start here

| Path | Explore |
| --- | --- |
| Observe | [AMP Observatory](#observing-simulated-worlds); inspect simulated worlds, individual identities, relationships and social structures. |
| Understand | [The signet at the ferry](#the-signet-at-the-ferry) and [core technologies](#core-technologies). |
| Integration | [Inspect the integration contract](#integration) and [MYNDGAMES](../myndgames/). |
| Model | [World databases](#world-databases) and [Lord of the Kings](#lord-of-the-kings--kings-war). |
| Invest | [Investor deck](https://evermootllc.github.io/investor-deck/) and [Investor Review Brief](../Evermoot-Investor-Review-Brief.md). |

### Observing simulated worlds

In the [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/), select a world and inspect its social structures. In Everhome, explore population composition, individual settlers and council disputes to see how relationships, culture and faith intersect. Follow recorded events and their associated outcomes to examine context, character and causality together. The Observatory is intended for observation rather than directing participant decisions.

## Core technologies

### ARK | Agentic Reality Kit
<p align="center">
  <img src="../assets/branding/ark.PNG" alt="ARK banner" width="100%">
</p>

**Context · What exists, what happened, and what is known.**

ARK models world state, entities, relationships, factions, cultures, simulation time, and objective and observer-specific knowledge. It processes host-confirmed events while the game or application remains authoritative over state changes.

[Explore ARK →](../ark/)

### MYNDSET
<p align="center">
  <img src="../assets/branding/myndset.png" alt="MYNDSET banner" width="100%">
</p>

**Character · How agents act, and why.**

MYNDSET models and evolves behavioral identity for humans and AI agents through traits, values, motivations, observations, and context-dependent decision policies. Its four core capabilities are behavioral modeling, behavioral interpretation, behavioral reasoning, and experiential learning. Profiles provide an interpretation source for events and dialogue, inform responses and decisions, and evolve through contextual behavioral evidence.

[Explore MYNDSET →](../myndset/)

**Sample profile:** [Kris Jones | MYNDSET](../myndset/samples/Kris-Jones-MYNDSET.md) — 69 behavioral signals and 28 abstract conditional decision policies for LLM-based contextual interpretation.

### POE | Predictive Outcome Engine
<p align="center">
  <img src="../assets/branding/poe.png" alt="POE banner" width="100%">
</p>

**Causality · What could happen next, and why.**

POE explores hypothetical causal outcomes and branching narratives informed by ARK's world context and MYNDSET's behavioral projections. Its current modules include multi-step scenarios, stochastic sampling, and offline forecast evaluation.

[Explore POE →](../poe/)

### Profile-centric intelligence and privatized personalization

MYNDSET uses behavioral profiles as a reciprocal interpretation source for inputs and outputs: events, dialogue and interactions are interpreted through profile attributes, while responses, narratives and decisions are informed by those same attributes.

The intended learning architecture focuses on relationships between profile values, context and observed behavior. For example, evidence may inform how a profile with high Openness and a Creator archetype tends to respond to a novel opportunity, without requiring a named individual as the learning target. Such relationships are hypotheses that can inform compatible human and autonomous profiles.

Privatized Personalization is the design principle of separating personal identifiers from behavioral identity and disclosing only authorized, relevant profile attributes to an experience. Individual profile refinement remains distinct from reusable attribute-level learning. This separates reusable behavioral intelligence from personally identifying information; the governance design includes authorization, selective disclosure and provenance.

## Experiential Learning

*“You learn more about a person from an hour of play than you do in a year of conversation.”* (Plato\*)

**AMP is designed to generate contextual behavioral data from signals inferred through decision-making.**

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

This feedback loop is intended to support adaptive gameplay, persistent behavioral profiles across compatible experiences, individualized autonomous agents and behavioral research. Human profile learning requires authorization and must distinguish roleplay from evidence of personal identity.

[Explore MYNDSET's experiential learning architecture →](../myndset/#experiential-learning)

\*The quotation is commonly attributed to Plato, but its authorship is unverified. Its inclusion intentionally illustrates ARK's distinction between objective reality and subjective belief: an attribution can be widely accepted without being established as fact.


## Interaction and development infrastructure

- [Mechanics Dictionary](../mechanics/): proposed semantic interaction vocabulary and representative protocols.
- [GAIMS](../gaims/): intended development, authoring and orchestration infrastructure.
- [MYNDGAMES](../myndgames/): documented host integration and receipt reconciliation.

## Integration

The [actual bridge request](../integrations/bridge-scene/request.json) shows the input contract. A host supplies observer-scoped facts, an identity projection, action rules, objectives and search bounds. The private engine evaluates the request; the host validates any recommendation and confirms execution.

Selected fields from the public request (abridged, not a complete executable request):

```json
{
  "context": {
    "facts": {"unsafe": true, "warned": false},
    "known_keys": ["unsafe", "warned"]
  },
  "identity": {
    "projection": {"action_weights": {"warn": 1}}
  }
}
```

### Illustrative decision trace

| Stage | Interpretation of the public fixture |
| --- | --- |
| Context | The actor knows the crossing is unsafe and the caravan has not been warned. |
| Identity | The supplied projection favors warning. |
| Available action | The warn-caravan rule permits warning when unsafe is true. |
| Objective | Set warned to true. |
| Predicted effect | Applying the authored rule would set warned to true. |
| Execution | Requires host confirmation; the input alone does not establish execution. |
| Learning | The separate upstream bridge test asserts a synthetic signal update from 50 to 51 and rejection of duplicate observation delivery. |

This is an editorial interpretation of the input and documented test assertions, **not a captured engine response or runtime trace**. The raw trace has not been retrieved.

To inspect the input locally: `python3 -m json.tool integrations/bridge-scene/request.json`. This checks JSON syntax only.

### Goal-directed planning

The [gate request](../poe/fixtures/goal-directed.v0.1.0.json) shows how a designer can specify operations and a goal without writing the entire plan. With no stock on hand and two units required to build, the planner can compose two gathering actions followed by construction. The fixture contains the inputs; running the private engine produces the decision trace.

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


## Generative AI within AMP

AMP provides structured intelligence through which large language models (LLMs) can participate in persistent, consequential simulated realities. ARK supplies authorized context, MYNDSET supplies behavioral identity, and POE evaluates possible consequences. LLMs can interpret natural language, propose supported actions, assist semantic reasoning and generate character-consistent dialogue or narrative. Generated text is not authoritative world state.

The [Design Guide](../AMP-Design-Guide-v0.3-Preview.md) proposes four reasoning routes:

| Level | Route | Intended use |
| --- | --- | --- |
| 1 | Traditional AI | Routine rules and established behavior |
| 2 | Probabilistic judgment | Lightweight contextual choices |
| 3 | AMP reasoning | Structured decision evaluation and causal planning |
| 4 | LLM generation | Complex semantic interpretation, candidate generation and creative expression |

These are selectable routes, not mandatory stages. The host validates executable proposals and confirms actual effects.

## Scenarios

### The signet at the ferry

**Status:** Illustrative scenario.

As Eda boards a ferry, Mara spots Ilen’s signet. Mara owes Ilen a debt. The boat is about to leave. Who should she tell?

1. **ARK tracks who knows what.** Ilen is injured at the tollhouse. Eda knows because she visited him. Mara recognizes the ring, but she has yet to learn where Ilen is. She can point someone to Eda.
2. **MYNDSET explains Mara’s choice.** Gratitude gives Mara a reason to act. Fear of exposing Ilen makes her reluctant to call out in public. She chooses to speak privately to Sen, a healer she trusts.
3. **POE compares what could follow.** Alerting Ren could bring the watch to Eda quickly and draw attention to the family. Telling Sen could keep the inquiry private if Sen reaches Eda in time and Eda agrees to talk. Staying silent could let the lead sail away, though Eda might seek help herself.

**What happens in the example?** The game host confirms that Mara reaches Sen. Sen asks Eda privately, and Eda chooses to share the location. Sen takes a healer’s kit and sets out for the tollhouse. The example ends at departure, so Ilen’s treatment is still an open outcome.

### Lord of the Kings | Kings War

[Read the full Burning Forest conceptual walkthrough](../scenarios/lord-of-the-kings/burning-forest.md).

Three factions inhabit a shared world: Humans, Elves, and Orcs. Humans and Orcs are at war, while the Elves remain neutral. A Human leader seeks Elven support. Knowing that the Elves regard a nearby forest as sacred, the leader considers destroying it and falsely attributing responsibility to the Orcs.

- **ARK | Context:** Represents faction relationships, cultural beliefs, historical events, and the distinction between confirmed facts and what each actor knows or believes.
- **MYNDSET | Character:** Shapes the strategies each leader would consider through values, motivations, loyalty, risk tolerance, and willingness to deceive. Different behavioral profiles can favor different approaches under the same circumstances.
- **POE | Causality:** Explores candidate strategies and their potential consequences, including Elven intervention, investigation, refusal, exposure of the deception, internal dissent, and shifting alliances.

The scenario illustrates how competing incentives, cultural values, asymmetric knowledge, and individual behavior can influence collective decisions. The host remains authoritative over actions and confirmed outcomes; forecasts are hypothetical.

**Status:** Conceptual scenario.

### Emergent Civilization | Children of the Ember

[Read the Emergent Civilization walkthrough](../scenarios/Emergent_Civilization.md). Four illustrative civilizations emerge from shared Dwarven and Orcish ancestry under different geographical, historical and economic circumstances. The scenario explores LLM-assisted generation of persistent cultures, faiths, naming conventions and institutions within host-validated world rules.

**Status:** Conceptual scenario.

## World Databases

These six workbooks show how designers can give AMP the facts, relationships, and rules behind a character’s decision.

| Workbook | What it demonstrates for AMP |
| --- | --- |
| [Dungeons & Dragons](../world-databases/Dungeons%20%26%20Dragons/AMP-DnD-Ontology.xlsx) | Mara recognizes a signet as a ferry departs. Follow what she knows through ARK, how loyalty and discretion shape her choice in MYNDSET, and what telling the watch could set in motion in POE. |
| [Westeros](../world-databases/Game%20of%20Thrones/AMP-Westeros-Ontology.xlsx) | Dated records distinguish where a site lies from who controls it. Routes, trade obligations, and reports give AMP the context to evaluate a shipment. |
| [Middle-earth](../world-databases/Lord%20of%20the%20Rings/AMP-Middle-earth-Ontology.xlsx) | A host recognizes the seal on a traveler’s letter after dusk. Hospitality and concern for the household shape whether the host offers shelter, seeks a guarantor, or turns the traveler away. |
| [Earth](../world-databases/Earth/AMP-Earth-Ontology.xlsx) | A researcher has checked a country’s regional classification, but the editor has yet to receive it. AMP can track who knows the result as the editor decides whether to publish or wait. |
| [Roman Empire, AD 69](../world-databases/Roman%20Empire/AMP-Roman-Empire-AD69.xlsx) | A market-stall petition reaches the wrong office in Cologne. A clerk can consult a dated register to determine which authority can hear it. |
| [Star Wars](../world-databases/Star%20Wars/AMP-Star-Wars.xlsx) | When an empire forms, the host defines where its offices have authority. Residents learn of the new government at different times through announcements and local reports. |

Third-party fictional settings are used as illustrative ontology examples. Their respective intellectual property belongs to its owners; no affiliation, endorsement or license to those properties is implied.

## Infrastructure opportunity

AMP combines structured state and observer-specific context, portable behavioral identity, bounded causal planning and host-confirmed execution within a common architecture. Its differentiation thesis is the integration of these responsibilities and the feedback between interactive experiences and behavioral intelligence.

First-party simulation experiences provide the initial commercial and technical proving ground. Compatible third-party applications could subsequently use the same architecture and development infrastructure. Potential applications include autonomous characters, interactive storytelling, adaptive AI experiences and organizational simulations.

The proposed reasoning routes allow routine operations to use rules or bounded reasoning and reserve generative inference for tasks requiring semantic interpretation or expression. Comparative evaluation will measure quality, token consumption, latency and cost against conventional and prompt-only approaches.

## Development status

AMP is a pre-seed proprietary architecture under development. This repository is a selective technical preview, not a downloadable SDK or production release. No public callable endpoint is supplied.

| Evidence level | Current scope |
| --- | --- |
| Historical upstream tests | Typed identity signals, conditional policies, bounded learning, observer isolation and bridge recovery; not independently rerun here. |
| Public inputs and specifications | Bridge and gate requests, integration contracts, strategic planning and behavioral differentiation specifications. |
| Exploratory prototypes | Observatory and Colonai; not evidence of production engine performance. |
| Designed or planned | Broader multi-party interactions, sustained emergent societies, GAIMS orchestration and empirically validated behavioral inference. |

Behavioral preferences are modeled tendencies, not guaranteed actions. Authored probabilities are assumptions; empirical inference accuracy, cross-experience generalization, forecast calibration, cost and latency advantages require validation. Conceptual scenarios and diagrams describe intended behavior.

## Technical evidence

[Capability status matrix](../docs/capabilities.md) · [Historical CI and validation records](../evidence/) · [Behavioral differentiation benchmark](../evidence/benchmarks/behavioral-differentiation.md)

Historical upstream CI records establish successful bridge recovery and MYNDSET policy tests, with selected checkpoint measurements. These are bounded fixture results, not production benchmarks or independently reproduced execution.

The [technical audit](../docs/technical-audit.md) documents selected upstream implementation excerpts and expected assertions for observer isolation, bounded learning, recommendation replay and receipt recovery. The [evidence guide](../docs/evidence.md) identifies the pinned revision and checks requiring an upstream build. The two public JSON requests are inputs, not recorded execution traces. No production decision-performance or end-to-end behavioral benchmark is asserted here.

## Development milestones

- Publish sanitized, recorded decision traces and their provenance from the private implementation.
- Demonstrate contextual behavioral signal acquisition and bounded identity updates, including subsequent decision comparisons.
- Expand host integration examples and reproducible verification instructions.
- Validate strategic reasoning, sustained social simulations and inference accuracy before making production claims.

These are development objectives, not delivery commitments.

## Questions this document answers

**Is AMP a game engine or an AI model?** AMP is an agentic intelligence architecture intended to integrate with authoritative host applications. It is not a rendering engine or a foundation model. Games are its initial commercial application.

**Why separate context, character and causality?** ARK supplies what exists and what an observer knows; MYNDSET supplies how a participant tends to interpret, reason and express itself; POE evaluates possible consequences. These responsibilities can evolve independently while sharing explicit integration contracts.

**What does AMP offer beyond prompt-based agents?** Structured, persistent state and identity, observer-scoped context, explicit action preferences, bounded planning and host-confirmed execution provide inspectable architectural boundaries. Comparative superiority and inference savings are development hypotheses, not measured results.

**What can be inspected today?** The preview includes architecture documentation, actual request fixtures, selected implementation excerpts and historical CI evidence for observer isolation, policy projections, bounded learning, replay and receipt recovery. It does not distribute the private runtime or a public callable endpoint.

**How could the architecture become more valuable over time?** Authorized contextual observations can refine individual profiles and support research into reusable relationships between behavioral attributes, circumstances and behavior. First-party experiences provide a potential source of such evidence; cross-experience generalization remains a research objective.

**How is AMP intended to be commercialized?** First-party simulation experiences are the initial product wedge, with third-party licensing and development infrastructure as potential expansion paths.

## Why Now?

Advances in AI reasoning, generation and autonomous agents enable new possibilities for emergent simulation experiences. AMP provides the structured intelligence necessary to integrate these capabilities into persistent, coherent and evolving worlds.

## Customers & Commercialization

Our initial customers are sandbox simulation gamers who purchase first-party products featuring autonomous characters, dynamic worlds and emergent storytelling. We intend to expand through third-party licensing of our proprietary architecture and development infrastructure.

## Further reading

[Founder | Kris Jones](https://evermoot.com/kris-jones) · [Colonai exploratory prototype](https://colonai.gaims.ai/)

## Preview and intellectual property

The full AMP implementation remains proprietary. Publication of this preview does not itself grant an open-source license or rights to third-party material. Formal licensing terms are not established by this README.

---

**evermoot | Rooted in Reality.**
