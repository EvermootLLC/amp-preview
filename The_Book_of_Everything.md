---
document_title: "AMP | The Book of Everything"
publisher: Evermoot
source_repository: "EvermootLLC/amp-preview"
source_revision: "554a02c2e56e76c3c67ef353d2b63eb4141f95c2"
source_markdown_documents: 21
document_type: consolidated_public_preview
authoritative_specification: false
independent_runtime_verification: false
intended_audience: [human_technical_reviewers, LLM_assisted_reviewers, investors]
---

# The Book of Everything

## Foreword for LLM-assisted review

This compendium consolidates the complete Markdown source documents of AMP Preview at the pinned revision. AMP combines ARK (Context), MYNDSET (Character), and POE (Causality), with interaction semantics, development infrastructure, host integration and LLM-assisted generation. Read the material as a selective architectural preview, not a complete proprietary specification. Distinguish proposed designs, illustrative examples, input fixtures, source excerpts, historical CI results and independently reproduced results. Do not infer runtime capabilities from creative examples or treat hypothetical forecasts as confirmed events. Overlapping source descriptions are retained; unresolved differences should be reported rather than silently reconciled.

Source documents are embedded verbatim inside Markdown sections, including their original headings and metadata. Relative links and internal anchors retain their original source-relative meaning; use the pinned source link preceding each document to resolve them. Binary workbooks, images and JSON files are referenced rather than embedded. This snapshot does not automatically track subsequent repository changes.

## Contents

- I. Overview and architecture
  - [1. README.md](#source-1)
  - [2. AMP-Design-Guide-v0.3-Preview.md](#source-2)
- II. Core intelligence
  - [3. ark/README.md](#source-3)
  - [4. myndset/README.md](#source-4)
  - [5. poe/README.md](#source-5)
- III. Infrastructure
  - [6. mechanics/README.md](#source-6)
  - [7. mechanics/dictionary-preview.md](#source-7)
  - [8. gaims/README.md](#source-8)
  - [9. myndgames/README.md](#source-9)
- IV. Scenarios
  - [10. scenarios/lord-of-the-kings/README.md](#source-10)
  - [11. scenarios/lord-of-the-kings/burning-forest.md](#source-11)
  - [12. scenarios/Emergent_Civilization.md](#source-12)
  - [13. world-databases/README.md](#source-13)
- V. Evidence
  - [14. docs/capabilities.md](#source-14)
  - [15. docs/technical-audit.md](#source-15)
  - [16. docs/evidence.md](#source-16)
  - [17. evidence/README.md](#source-17)
  - [18. evidence/execution-traces/bridge-scene/ci-record.md](#source-18)
  - [19. evidence/execution-traces/capture-contract.md](#source-19)
  - [20. evidence/benchmarks/behavioral-differentiation.md](#source-20)
- VI. Investor review
  - [21. Evermoot-Investor-Review-Brief.md](#source-21)

---

## I. Overview and architecture

<a id="source-1"></a>

### Source 1: README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/README.md) · Blob SHA: `ddefb298dccd091dbdaf870d92912731a9f87dec`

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
| 2 | Probabilistic judgment | Lightweight contextual choices; proposed Jev integration |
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

MYNDSET models behavioral identity for humans and AI agents through traits, values, motivations, observations, and context-dependent decision policies. Its action preferences represent modeled tendencies, not guaranteed behavior or calibrated outcome probabilities.

[Explore MYNDSET →](myndset/)

### POE | Predictive Outcome Engine
<p align="center">
  <img src="assets/branding/poe.png" alt="POE banner" width="100%">
</p>

**Causality · What could happen next, and why.**

POE explores hypothetical causal outcomes and branching narratives informed by ARK's world context and MYNDSET's behavioral projections. Its current modules include multi-step scenarios, stochastic sampling, and offline forecast evaluation. Authored probabilities are assumptions unless independently validated.

[Explore POE →](poe/)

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


<a id="source-2"></a>

### Source 2: AMP-Design-Guide-v0.3-Preview.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/AMP-Design-Guide-v0.3-Preview.md) · Blob SHA: `5075d6151f51624f85d246de7b2e5967827dc2cb`

---
document_title: "AMP | Agentic Simulation Design Guide"
version: "0.3"
publisher: "Evermoot"
document_type: "architectural_design_preview"
status: "working_draft"
intended_audience:
  - human_technical_reviewers
  - LLM_assisted_reviewers
review_scope: "disclosed_architecture_and_design_principles"
disclosure_scope: "selective_preview"
proprietary_workflow_disclosed_in_full: false
authoritative_specification: false
runtime_verified: false
---

# AMP | Agentic Simulation Design Guide

**Working draft v0.3 | Design philosophy, architectural principles, and emergent interaction systems**

Status: exploratory design guidance for review. This document is not an authoritative specification, approved implementation contract, or verified runtime audit. New operational guidance and diagrams describe proposed designs. Existing technical contracts take precedence until reviewed and reconciled.

## Technical preview and disclosure scope

This document is a selective architectural preview of AMP, prepared for human and LLM-assisted technical review. It communicates Evermoot's design philosophy, system responsibilities, conceptual workflows, and intended simulation capabilities without disclosing the full proprietary architecture, implementation, or development workflows.

The preview contains illustrative mechanisms, proposed designs, and selected technical details. It is not an exhaustive implementation specification, source-code audit, or evidence of production readiness. Omitted details should be treated as undisclosed or unverified, rather than assumed to be absent from the underlying architecture. Reviewers should distinguish documented capabilities, proposed mechanisms, illustrative examples, and independently verified behavior, and identify conclusions that require access to private technical materials.

## Contents

- I. Design philosophy
- II. System architecture and state ownership
- III. Agent identity and decision architecture
- IV. Mechanics and interaction protocols
- V. Social, economic and institutional simulation
- VI. Execution, time and scalability
- VII. Security, privacy and integrity
- VIII. Evaluation, benchmarks and development

## Part I. Design philosophy

### 1. Purpose

AMP is an agentic AI architecture for interactive simulation experiences. Its purpose is to enable autonomous agents to inhabit persistent realities, express individual behavioral identities, engage in meaningful interactions, and collectively influence the evolution of their environments.

The architecture is designed to support experiences in which social relationships, economies, institutions, conflicts, and narratives can emerge through the interactions of individual participants. AMP establishes a common foundation while allowing designers to define their own worlds, mechanics, rules, and creative direction.

### 2. Core design philosophy

**Top-down structure. Bottom-up emergence. Bidirectional causality.**

These three principles establish the relationship between authored simulation design and autonomous agent behavior.

```mermaid
flowchart TD
    A[Top-down structure: worlds, rules, institutions, mechanics, resources and constraints] <--> B[Autonomous agents: context, character, interaction and causality]
    B <--> C[Bottom-up emergence: relationships, economies, factions, institutions, cultures and narratives]
```

#### 2.1 Top-down structure

Designers establish the foundational conditions of a simulated reality, defining the possibilities, limitations, and governing rules under which agents operate.

| Design domain | Authored foundations |
| --- | --- |
| Environment | Geography, locations, climate, terrain |
| Entities | Species, characters, objects, resources |
| Mechanics | Available actions and interactions |
| Economics | Production rules, ownership, currencies |
| Institutions | Governments, organizations, authority |
| Culture | Traditions, norms, faiths, ideologies |
| Constraints | Permissions, physical rules, limitations |
| Initial conditions | Population, relationships, historical state |

#### 2.2 Bottom-up emergence

Autonomous agents interact according to their individual identities, circumstances, knowledge, relationships, and motivations. Their combined interactions can generate higher-order outcomes.

| Individual interactions | Potential emergent outcomes |
| --- | --- |
| Communication and cooperation | Friendships and social networks |
| Production and exchange | Functioning economies |
| Persuasion and recruitment | Political movements |
| Competition and retaliation | Rivalries and conflicts |
| Negotiation and commitments | Alliances and agreements |
| Affiliation and organization | Institutions and communities |
| Cultural transmission | Evolving traditions |
| Persistent consequential actions | Emergent narratives |

These outcomes need not be explicitly prescribed by the designer.

#### 2.3 Bidirectional causality

Individual behavior influences collective structures. Collective structures subsequently influence individual behavior. Merchants may independently establish a guild, which introduces membership requirements, economic policies, and obligations. These conditions influence members whose subsequent actions may alter the institution itself.

### 3. Fundamental design principles

| Principle | Definition |
| --- | --- |
| Contextuality | Behavior depends on the circumstances in which it occurs. |
| Individuality | Participants possess distinct behavioral identities. |
| Autonomy | Participants independently evaluate available decisions. |
| Interdependence | Participants depend on others to satisfy certain objectives. |
| Subjectivity | Participants possess different knowledge and interpretations. |
| Reciprocity | Interactions can require independent decisions from multiple participants. |
| Consequentiality | Confirmed actions can produce persistent changes. |
| Continuity | Previous events remain relevant to subsequent behavior. |
| Composability | Simple mechanics can form complex behaviors. |
| Adaptability | Experiences can influence subsequent decisions. |
| Explainability | Relevant contributing factors can be inspected. |
| Extensibility | Designers can introduce world-specific systems and mechanics. |
| Integrity | Confirmed outcomes must respect authoritative simulation rules. |

## Part II. System architecture and state ownership

### 4. Architectural foundations

AMP separates contextual intelligence, behavioral identity, and causal evaluation into three complementary systems.

| Component | Responsibility | Fundamental question |
| --- | --- | --- |
| ARK | Contextual intelligence | What is the situation? |
| MYNDSET | Behavioral identity | Who is deciding? |
| POE | Predictive and causal intelligence | What could happen? |
| Mechanics Dictionary | Shared semantic interaction infrastructure | What can participants attempt? |
| Host | Authoritative simulation execution | What actually happened? |
| GAIMS | Agentic development infrastructure | How is the experience configured and observed? |

#### 4.1 ARK (Agentic Reality Kit): Context

| Module | Domain | Responsibility |
| --- | --- | --- |
| GAIA | World State | Objective reality, entities, resources and structures |
| MOIRAI | Social State | Situated agents, relationships and subjective knowledge |
| AION | Temporal State | Events, memory, history and continuity |

ARK distinguishes objective reality from individual interpretations of that reality.

#### 4.2 MYNDSET: Character

MYNDSET represents the behavioral identity of human and artificial participants.

| Domain | Behavioral significance |
| --- | --- |
| Personality | General behavioral tendencies |
| Archetypes | Recurring patterns of identity and behavior |
| Values | Relative importance of principles |
| Motivations | Reasons for pursuing objectives |
| Cognition | Information processing tendencies |
| Emotional state | Contextual affective influences |
| Behavioral tendencies | Recurring action preferences |
| Decision policies | Conditional behavioral preferences |
| Learning | Evidence-informed behavioral adaptation |

Agents with different MYNDSET profiles may respond differently to identical circumstances.

#### 4.3 POE (Predictive Outcome Engine): Causality

POE evaluates possible actions, causal relationships, and potential outcomes. Its architectural responsibilities include outcome prediction, decision evaluation, hypothetical scenario exploration, narrative progression, and forecast evaluation. Predicted outcomes remain hypothetical until validated through actual simulation events.

#### 4.4 AMP Mechanics Dictionary: Interaction

The Mechanics Dictionary provides a shared semantic vocabulary of actions, interactions, activities, processes, and consequences. It connects contextual and behavioral intelligence to the mechanics available within an interactive experience.

#### 4.5 GAIMS (Generative Agent Infrastructure Management System): Infrastructure

GAIMS provides development and orchestration infrastructure. Its intended responsibilities include world authoring, agent configuration, mechanic configuration, simulation management, debugging, testing, behavioral observation, and engine integration.

#### System relationships

```mermaid
flowchart TD
 D[Designer] --> G[GAIMS]
 G --> H[Host simulation]
 G --> M[Mechanics Dictionary]
 H -->|Confirmed events| A[ARK]
 A -->|Authorized context| E[Agent decision arbitration]
 A -->|Observer-scoped context| P[POE]
 U[Human participant] -->|Structured intent| H
 Y[MYNDSET] -->|Behavioral preferences| E
 M -->|Available mechanics| E
 E <-->|Candidate evaluation| P[POE]
 E -->|Proposed action| H
 H -->|Eligible behavioral evidence| Y
```


#### ARK contextual projection

```mermaid
flowchart TD
 H[Host confirmed events] --> G[GAIA world state]
 H --> M[MOIRAI social state]
 H --> A[AION temporal state]
 G --> P[Authorized observer projection]
 M --> P
 A --> P
 P --> D[Decision context]
```


#### Proposed state ownership and information boundaries

The host is the sole authority for confirmed simulation effects. Each record has one semantic owner; projections and references are not additional writable copies. Physical storage may be shared.

| Record | Semantic owner | Authorized update |
| --- | --- | --- |
| Entity existence, physical state, inventory, currency, ownership | GAIA | Host receipt |
| Formal contracts, obligations, membership, offices and authority | GAIA | Host receipt |
| Agent instance and role references, directed relationships, perceived reputation | MOIRAI | Host receipt |
| Subjective beliefs and perceived obligations | MOIRAI | Authorized observer update |
| Confirmed event history, logical order, discovery records | AION | Confirmed event stream |
| Personality, values, motivations, emotional state, behavioral evidence | MYNDSET | Validated profile update |
| Hypothetical forecasts | POE | Evaluation only |
| Mechanic semantics and versions | Mechanics registry | Approved designer revision |
| World bindings and execution rules | Host | Approved configuration revision |

A formal debt in GAIA, a belief about that debt in MOIRAI and the event establishing it in AION are different records linked by IDs. AION owns discovery history; MOIRAI owns current belief. GAIA owns entity existence; MOIRAI owns the situated agent record referencing it. No effect is applied twice. Context is scoped by world, generation, revision and observer. Unknown is distinct from false. Revalidate permissions at commit and prevent hidden information from leaking through candidate availability, forecasts or dialogue.

#### POE mechanisms and reasoning boundaries

The public POE README describes bounded search over authored causal rules, observer facts, behavioral projections, goals and constraints. Its gate fixture illustrates composing two gathering actions followed by building; it is an input fixture, not a recorded execution. The optional candidate generator narrows authorized first-step action IDs and cannot invent executable rules. See [POE preview](https://github.com/EvermootLLC/amp-preview/tree/main/poe).

Proposed extensions include stochastic rollouts where transition distributions are supplied, explicit dependency graphs where useful, and calibrated forecasting where suitable observations exist. These are not assumed to be implemented. A forecast returns candidate IDs, assumptions, horizon, outcomes, uncertainty, search bounds and provenance. Unknown probabilities remain unknown; authored probabilities are labeled assumptions. Forecasts use the requesting observer's authorized context, including authorized models of other participants, never their hidden identities or knowledge. An omniscient debugging forecast must be separately authorized and never returned to an agent.

```mermaid
flowchart TD
 A[Observer context] --> P[POE bounded evaluation]
 B[Behavioral projection and goals] --> P
 C[Authorized mechanics and causal rules] --> P
 P --> D[Alternatives and trace]
 D --> E[Decision arbitration]
 F[Confirmed observations] --> G[Offline forecast evaluation]
 G --> H[Reviewed model revision]
```

Level 3 reasoning means structured, bounded evaluation of typed actions, goals and effects. Level 4 means generative inference for language, semantic interpretation or creative proposals. A generative model may assist level 3 but cannot authorize rules or commits.

## Part III. Agent identity and decision architecture

### 5. Agent design

An autonomous agent is a situated participant capable of evaluating circumstances, pursuing objectives, initiating interactions, responding to other participants, and adapting to confirmed experiences.

| Agent dimension | System | Contents |
| --- | --- | --- |
| Situated existence | MOIRAI | Identity, roles, affiliations, relationships |
| Behavioral identity | MYNDSET | Personality, values, motivations, tendencies |
| World context | GAIA | Environment, resources, rules, opportunities |
| Knowledge and memory | MOIRAI / AION | Beliefs, observations, historical experiences |
| Interaction capabilities | Mechanics Dictionary | Available actions and interaction protocols |
| Anticipation | POE | Candidate outcomes and potential consequences |

#### 5.1 Motivational horizons

| Horizon | Example |
| --- | --- |
| Immediate needs | Eat, rest, escape danger |
| Short-term objectives | Purchase supplies, repay a debt |
| Long-term ambitions | Establish a business, accumulate wealth |
| Social aspirations | Earn respect, establish relationships |
| Institutional aspirations | Acquire authority, reform an organization |
| Ideological commitments | Preserve traditions, advance a cause |

Interesting decisions frequently arise when these motivations conflict.

#### 5.2 Agent interdependence

Agents should possess complementary capabilities, resources, information, and responsibilities. A farmer may require tools from a blacksmith, who requires fuel from a merchant, who requires protection from a governing institution. These dependencies create reasons to communicate, negotiate, cooperate, compete, and establish relationships.

#### 5.3 Independent participation

Agents retain independent decision authority within simulation constraints. An agent may attempt to persuade, recruit, intimidate, or negotiate with another participant. The recipient evaluates the interaction according to its own identity, knowledge, relationships, and circumstances. The initiating agent cannot unilaterally determine the recipient's internal response.

#### Agent anatomy

```mermaid
flowchart LR
 A[Situated agent] --> C[Authorized ARK context]
 A --> I[MYNDSET identity]
 A --> M[Available mechanics]
 A --> O[Objectives and commitments]
 C --> D[Decision evaluation]
 I --> D
 M --> D
 O --> D
 D <--> P[POE forecasts]
```


#### Proposed goal management

Maintain a set of active needs, ambitions and commitments with priority, urgency, feasibility, deadlines and interruption costs. Reevaluate when relevant context changes. Avoid repeatedly switching objectives by applying configurable persistence and cooldown rules. A blocked goal may be deferred, abandoned or decomposed; an agent must not fabricate resources or permissions to satisfy it.

#### Proposed agent scheduling

| Trigger | Example |
| --- | --- |
| Scheduled | Daily inventory review |
| Event-driven | Receipt of a report |
| Need-driven | Hunger crosses a threshold |
| Interaction-driven | Incoming request |
| Opportunity-driven | New trade offer |
| Commitment-driven | Delivery becomes due |
| Threat-driven | Perceived danger |

Use a bounded event queue, deduplicate triggers, prioritize urgent events and provide fairness so low-priority agents are not indefinitely starved. Idle agents need not continuously reason.


#### Motivational evaluation

```mermaid
flowchart TD
 A[Relevant trigger] --> B[Evaluate needs and commitments]
 B --> C[Rank feasible objectives]
 C --> D{Objective actionable?}
 D -->|Yes| E[Discover mechanics]
 D -->|No| F[Defer or reconsider]
 E --> G[Select or continue activity]
```


#### Proposed reasoning hierarchy

| Level | Approach | Typical use |
| --- | --- | --- |
| 1 | Traditional game AI | Routine deterministic rules and state machines |
| 2 | Probabilistic judgment | Lightweight contextual choices; Jev where integrated |
| 3 | AMP reasoning | Contextual planning and causal evaluation |
| 4 | Generative AI | Dialogue, creative expression and complex semantic generation |

Select the least costly suitable method based on uncertainty, consequence, latency and available budget. These levels are routing options, not mandatory sequential stages. Generated content cannot directly mutate authoritative state. Jev integration and performance remain to be verified.

#### Agent decision architecture (proposed)

Decision arbitration is a cross-system execution responsibility, not a fourth intelligence system. Inputs are a revision-scoped ARK projection, MYNDSET preferences and goals, enabled mechanic IDs and bindings, host constraints, optional POE forecasts, and a reasoning budget. Output is a typed action proposal or a reasoned wait, with candidate scores, exclusions, assumptions and trace IDs.

1. Discover candidates using authorized context. Exclude known hard violations; mark unknown preconditions for clarification or safe validation.
2. Evaluate relevant goals and commitments. Normalize feature values and weights to a documented scale; avoid counting the same motivation twice.
3. Request bounded POE evaluation for consequential or uncertain choices. Use local rules for routine choices.
4. Rank eligible candidates by identity-informed utility, expected outcomes, costs and risk. An illustrative model is `U(a) = sum(w_i * f_i(a)) - cost(a) - risk(a)`. Weights and feature definitions are versioned world configuration; scores are not probabilities.
5. Select the highest utility or sample among near-equivalent candidates with a recorded seed and configured temperature. Respect hard constraints regardless of score. Resolve ties deterministically when replay requires it.
6. If no candidate is feasible, defer, seek information or wait. On forecast timeout use an explicitly permitted conservative policy or defer; never invent a forecast. Humans select their own actions without automated arbitration overriding them.
7. Submit actor, target, mechanic version, parameters, expected revision, idempotency key and trace to the host. Host revalidates and returns a receipt or rejection. Replan on relevant changes.

Example: a merchant evaluates selling, donating or reserving grain. Wealth motivation, compassion and family loyalty change the relative utilities; inventory and ownership remain hard constraints. The recipient independently evaluates any offer. A different profile can change the selected action without changing world facts.

```mermaid
flowchart TD
 A[ARK observer context] --> D[Candidate discovery]
 M[MYNDSET goals and preferences] --> D
 R[Mechanic bindings] --> D
 D --> F{Eligible candidates}
 F -->|None| W[Wait or clarify]
 F -->|Available| P[Local policy or bounded POE]
 A --> P
 P --> S[Utility arbitration]
 M --> S
 S --> H[Host validation]
 U[Human choice] --> H
 H -->|Rejected| W
 H -->|Accepted| C[Confirmed receipt]
 C --> A
```

Jev is the proposed external probabilistic judgment engine for level 2 lightweight choices and scoring. Its integration and performance are unverified; AMP retains control and host validation. Reasoning level and simulation fidelity are independent.

#### Memory lifecycle and bounded learning

AION retains confirmed history according to host retention policy; active retrieval selects relevant, authorized events by recency, salience, goal and relationship. MOIRAI owns current semantic beliefs and social relationships; MYNDSET owns behavioral evidence. Summaries are derived, versioned and linked to source events; they cannot create facts. Forgetting means reduced retrieval or explicit retention expiry, not rewriting confirmed history. Apply access checks before retrieval and after summarization.

Proposed learning policy: deduplicate evidence by receipt ID, require context and confidence, distinguish observed behavior from inferred traits, and handle contradictory evidence explicitly. Stable traits and values use slower bounded updates than emotions and immediate goals. Configure minimum evidence, maximum per-update delta, rolling drift limits and review thresholds per dimension. Record old/new values and reasons; permit rollback of profile revisions without altering history. Never infer durable identity from a single ambiguous interaction. Human learning requires the privacy controls in Part VII.

## Part IV. Mechanics and interaction protocols

### 6. Interaction design

#### 6.1 Mechanics taxonomy

| Domain | Scope |
| --- | --- |
| Physical | Movement and environmental interaction |
| Biological | Survival and physiological processes |
| Cognitive | Perception, knowledge and reasoning |
| Social | Interpersonal interactions |
| Economic | Production, exchange and ownership |
| Institutional | Governance, authority and obligations |
| Cultural | Traditions, norms and collective identity |
| Diplomatic | Intergroup and interinstitutional relations |
| Conflict | Competition, aggression and resolution |
| Developmental | Learning, adaptation and progression |
| Temporal | Events, continuity and historical processes |
| Causal | Predictions, consequences and outcomes |

#### 6.2 Social Interaction Primitives

| Category | Representative primitives |
| --- | --- |
| Communication | Greet, converse, ask, inform, warn |
| Cooperation | Assist, collaborate, share, teach, protect |
| Affiliation | Invite, recruit, court, join, bond |
| Social influence | Persuade, praise, criticize, encourage |
| Commitments | Request, offer, promise, accept, decline |
| Information | Observe, disclose, conceal, investigate |
| Interpersonal conflict | Accuse, confront, apologize, reconcile |
| Social recognition | Thank, honor, reward, condemn |

The Mechanics Dictionary v0.3 contains 276 entries across 12 domains, including 106 Social Interaction Primitive entries.

#### 6.3 Mechanic classifications

| Type | Description |
| --- | --- |
| Action | Independently executable behavior |
| Interaction | Behavior involving participant responses |
| Activity | Sustained or recurring behavior |
| Objective | Desired condition or outcome |
| Transition | Change in an entity's state |
| Event | Confirmed occurrence |
| Process | Computational or system-level operation |
| Composition | Coordinated collection of mechanics |

This distinction prevents objectives, events, and consequences from being incorrectly treated as directly executable actions.

#### 6.4 Interaction protocols

| Protocol | Execution model |
| --- | --- |
| Unilateral | A participant attempts an independently executable action. |
| Reciprocal | Other participants independently evaluate and respond. |
| Transactional | Participants establish an agreement requiring authoritative validation and execution. |

#### 6.5 Mechanic composition

| Emergent behavior | Potential constituent mechanics |
| --- | --- |
| Friendship | Converse, assist, share, bond |
| Commercial partnership | Negotiate, promise, contract, collaborate |
| Political movement | Criticize, persuade, recruit, coordinate |
| Investigation | Observe, question, investigate, verify |
| Peace agreement | Negotiate, concede, pledge, ratify |
| Institutional formation | Recruit, negotiate, found, elect |

Compositions represent possible behavioral pathways, not predetermined execution sequences unless host rules demand them.

#### Mechanic discovery

```mermaid
flowchart TD
 A[Objective and authorized context] --> B[World enabled mechanics]
 B --> C[Filter by actor and target]
 C --> D[Check known preconditions and permissions]
 D --> E{Candidates available?}
 E -->|Yes| F[Rank and evaluate candidates]
 E -->|No| G[Wait or revise objective]
 F --> H[Propose action for host validation]
```


#### Reciprocal interaction sequence

```mermaid
sequenceDiagram
 participant A as Agent A
 participant H as Host
 participant B as Agent B
 participant R as ARK
 participant M as MYNDSET
 A->>H: Propose interaction
 H->>H: Check availability and permissions
 H->>B: Deliver authorized interaction
 B->>R: Request observer context
 R-->>B: Authorized context
 B->>M: Evaluate preferences
 M-->>B: Identity-informed preferences
 B->>H: Respond independently
 H->>H: Validate outcome and commit if permitted
 H->>R: Record confirmed events
 H-->>A: Authorized outcome
 H-->>B: Authorized outcome
```

#### Extended interaction protocols and concurrency

| Protocol | Example | Commit condition |
| --- | --- | --- |
| Multi-party | Coalition formation | Required participants accept the same proposal revision |
| Collective | Council vote | Quorum, eligibility, threshold and tie rules satisfied |
| Delegated | Representative negotiation | Valid scope and unexpired mandate |
| Competitive | Auction | Host resolves competing bids under published rules |
| Asynchronous | Letter or offer | Delivery and response deadline handled separately |

Each interaction has an ID, version, participants, eligibility, response deadline, status and cancellation policy. Silence is not consent. A slow or absent human can respond until the configured deadline; then expire, defer or apply an explicitly authorized default. Counteroffers create new revisions and invalidate incompatible acceptances. Resource reservations expire and do not transfer ownership. At commit, use revision checks and atomic transactions for shared resources; resolve conflicts by configured priority and stable tie-breaker. Record rejected attempts and allow bounded retries. Collective votes may use a fixed eligibility snapshot, secret ballots and quorum rules; expose only authorized results. N-party agreement requires the world-defined threshold, not necessarily unanimity.

```mermaid
stateDiagram-v2
 [*] --> Proposed
 Proposed --> Open: validated
 Open --> Open: response or revised offer
 Open --> Ready: threshold met
 Open --> Expired: deadline
 Open --> Cancelled: authorized withdrawal
 Ready --> Committed: atomic host validation
 Ready --> Rejected: stale or conflicting state
 Committed --> [*]
 Expired --> [*]
 Cancelled --> [*]
 Rejected --> [*]
```

#### Natural language to mechanics

Free text is untrusted input. Parse intent, resolve participant and entity references, identify registered mechanic IDs, extract typed parameters, and validate against world bindings. If ambiguous, ask for clarification or retain as non-executing dialogue. A statement such as offering half a future harvest for tool repair becomes an offer with a proposed obligation, quantity basis and deadline; no obligation exists until required acceptance and host confirmation. Human and agent dialogue use the same validation boundary. Render dialogue from authorized outcomes; do not imply success before confirmation.

```mermaid
flowchart TD
 A[Human or agent text] --> B[Semantic interpretation]
 B --> C[Registered mechanic and typed parameters]
 C --> D{Clear and available}
 D -->|No| E[Clarify or retain dialogue]
 D -->|Yes| F[Independent participant response]
 F --> G[Host validation and receipt]
 G --> H[Authorized presentation]
```

#### Mechanics extensibility

Use stable canonical IDs, semantic versions, aliases and typed schemas. A proposed mechanic requires definition, type, participant roles, preconditions, effects, protocol, visibility, world binding and tests. Designers review and approve before registration; agents may suggest new mechanics but cannot register or execute them. Discovery indexes enabled versions by intent, category, actor capabilities and authorized context. Unsupported mechanics are unavailable. Breaking changes require migration or explicit version pinning. Provide reusable binding templates for transactions, membership and votes to reduce authoring burden. Expand institutional and economic coverage according to scenario needs rather than arbitrary entry counts. The Mechanics Dictionary v0.3 remains a separate proposed reference.

## Part V. Social, economic and institutional simulation

### 7. Social simulation design

#### 7.1 Multidimensional relationships

Relationships should represent multiple directed dimensions rather than rely exclusively on a single aggregate score. Illustrative MOIRAI relationship dimensions include affection, trust, respect, fear, loyalty, resentment, envy, and obligation. These are proposed design vocabulary, not a verified production schema. Relationships may be asymmetric, conditional, and influenced by historical experiences.

#### 7.2 Information as a social resource

Information can be acquired, exchanged, withheld, distorted, verified, or discovered.

| Information property | Purpose |
| --- | --- |
| Content | What is being communicated |
| Source | Where the information originated |
| Provenance | How it was acquired |
| Confidence | Subjective assessment of reliability |
| Observability | Who can access it |
| Discovery time | When a participant acquired it |
| Transmission history | How it propagated |
| Objective status | Relationship to confirmed reality, where known |

This enables rumors, secrets, misunderstandings, investigations, revelations, and information-based conflicts.

#### 7.3 Social norms

Cultures, faiths, institutions, and communities may establish expectations regarding acceptable behavior, including hospitality, familial obligations, religious observance, commercial integrity, authority, justice, honor, and property rights. Individual agents may adhere to, reinterpret, challenge, or violate these expectations. Other participants can respond differently according to their identities and beliefs.

#### 7.4 Commitments and obligations

Promises, debts, contracts, agreements, and responsibilities should persist beyond the interactions that establish them. Fulfillment or violation may influence trust, reputation, economic state, institutional standing, and future decisions.

#### 7.5 Emergent organizations

Agents should potentially be capable of establishing households, commercial partnerships, guilds, political factions, religious communities, alliances, and mutual aid societies. Once established, an organization becomes part of the simulation's context and can influence subsequent behavior.

#### Information propagation

```mermaid
flowchart TD
 E[Confirmed event] --> A[Witness A]
 A -->|Accurate report| B[Agent B belief]
 A -->|Partial account| C[Agent C belief]
 C -->|Unverified rumor| D[Agent D belief]
 B --> V[Verification attempt]
 D --> V
 V --> U[Authorized belief revision]
```


#### Emergent institution formation

```mermaid
flowchart TD
 A[Shared interest] --> B[Communication and recruitment]
 B --> C[Negotiation of commitments]
 C --> D{Agreement and host rules satisfied?}
 D -->|No| E[Revise or abandon]
 D -->|Yes| F[Confirm organization]
 F --> G[Membership and governance]
 G --> H[New opportunities and constraints]
 H --> A
```

### 8. Economic simulation design

A functioning simulated economy creates persistent interdependence. Foundational systems include production, consumption, ownership, exchange, labor, resource availability, pricing, obligations, and institutional regulation.

#### 8.1 Economic integrity

A purchase requires valid ownership, sufficient inventory, sufficient payment, an agreed price, and consistent transfer of goods and currency. Transactions must not inadvertently duplicate or destroy resources.

#### 8.2 Economic emergence

| Domain | Illustrative causal progression |
| --- | --- |
| Environmental | Harvest failure |
| Economic | Resource scarcity and rising prices |
| Individual | Households struggle to meet their needs |
| Social | Trust and resentment begin to change |
| Political | Residents challenge existing policies |
| Institutional | New regulations or organizations emerge |

This progression is contingent on actual agent decisions and world conditions. Economic simulation becomes a source of social and political gameplay when material circumstances influence ambitions, relationships, obligations, and institutional decisions.

#### Economic interdependence

```mermaid
flowchart LR
 P[Production] --> S[Available supply]
 S --> X[Exchange and prices]
 X --> C[Consumption and wealth]
 C --> D[Needs and demand]
 D --> X
 X --> I[Production incentives]
 I --> P
 C --> R[Social and institutional responses]
 R --> X
```

#### Economic stability and feedback

| Domain | World configuration and monitoring |
| --- | --- |
| Production and land | Inputs, labor, capacity, ownership, yields and depletion |
| Demand | Needs, preferences, substitution and purchasing power |
| Prices | Negotiated, administered or market-clearing rules; update cadence and bounds |
| Money | Initial supply, explicit issuance and destruction, ledger reconciliation |
| Labor and capital | Wages, employment, mobility, investment and maintenance |
| Credit | Principal, repayment, default, collateral and exposure limits |
| Taxation | Authority, rates, collection and redistribution |
| Trade | Transport costs, delays, losses and regional availability |
| Stability | Price volatility, shortages, concentration, unemployment and insolvency |

Track stocks and flows separately. Test conservation except for explicitly authorized sources and sinks. Stress-test harvest shocks, trade disruption and credit defaults across repeated seeds. Set world-specific acceptable ranges for inflation, shortages and recovery before testing. Avoid hidden balancing interventions; if designers enable stabilizers, record their effects. Economic stability does not require eliminating meaningful scarcity or conflict.

### 9. Emergent narrative design

Narratives can develop through the accumulation of meaningful interactions and persistent consequences. Designers may establish initial conditions, environmental pressures, historical circumstances, and available mechanics.

#### 9.1 Example: An emergent political crisis

| Stage | Possible development |
| --- | --- |
| Initial condition | A storm destroys agricultural resources. |
| Individual response | A merchant purchases remaining grain. |
| Economic consequence | Grain becomes increasingly expensive. |
| Social response | Residents seek assistance from friends and relatives. |
| Interpersonal conflict | Some requests are refused. |
| Information propagation | Criticism and rumors circulate. |
| Political response | Residents question the council's policies. |
| Collective organization | Merchants and residents establish competing associations. |
| Institutional response | The council considers emergency rationing. |
| Emergent outcome | Reform, cooperation, political instability, or another outcome develops. |

No specific political crisis needs to be predetermined. Outcomes depend on participants, relationships, knowledge, motivations, and governing rules.

#### 9.2 Narrative significance

POE and host presentation systems may identify significant developments based on consequences, novelty, relationships, and relevance to the player. Narrative presentation should preserve the distinction between confirmed events and hypothetical developments.

#### Social feedback loop

```mermaid
flowchart TD
 A[Individual identity and context] --> B[Interactions]
 B --> C[Confirmed consequences]
 C --> D[Relationships and knowledge]
 C --> E[Economic and institutional state]
 D --> F[Collective behavior]
 E --> F
 F --> G[New rules and opportunities]
 G --> A
```


#### Proposed emergence management

Design pressures and dependencies rather than forcing predetermined outcomes. Use authored events, pacing constraints and narrative salience filters where appropriate. Detect repetitive behavior, deadlocks and runaway feedback; tune incentives or introduce legitimate world events rather than silently rewriting history. Surface meaningful consequences to the player while preserving uncertainty and observer knowledge.

### 10. Human participation

Human players should participate in the same simulated reality as autonomous agents. Where appropriate, both share the same semantic interaction vocabulary, contextual rules, and consequence systems.

| Dimension | Human participant | Autonomous participant |
| --- | --- | --- |
| Context | ARK | ARK |
| Behavioral identity | MYNDSET, where enabled | MYNDSET |
| Available mechanics | Host-defined | Host-defined |
| Decision authority | Human player | Agent decision system |
| Consequences | Host-confirmed | Host-confirmed |
| Historical continuity | AION | AION |

Human participants may influence the simulation through interactions with individuals, institutions, resources, and environments. Behavioral observations may provide evidence for MYNDSET learning where appropriately configured and authorized.

### 11. Designer authority and creative expression

Designers should retain control over:

- World ontology and initial conditions.
- Available mechanics and interaction protocols.
- Agent identities and behavioral parameters.
- Simulation rules and constraints.
- Economic and institutional structures.
- Authored events and narrative opportunities.
- Difficulty, pacing, and presentation.
- Permitted state changes and consequences.
- Computational budgets and execution strategies.

An AMP-powered experience may combine authored narratives, procedural systems, traditional game AI, autonomous agents, and generative AI. Different experiences can adopt different degrees of autonomy without abandoning the shared architecture.

#### Proposed world configuration workflow

Define the world ontology and initial state; select mechanic IDs from the dictionary; bind them to host handlers, costs, permissions and effects; configure agent profiles and scheduling; establish fidelity and reasoning budgets; test isolated interactions before running society-scale scenarios. Version configuration and record it with evaluation runs. GAIMS is the intended authoring and observation interface, not a claim that these workflows are already implemented.

## Part VI. Execution, time and scalability

### 12. Consequence design

AMP should distinguish intention, action, confirmed outcome, and the interpretations of affected observers.

| Dimension | Example |
| --- | --- |
| Intent | Protect personal wealth |
| Action | Disclose confidential information |
| Confirmed event | A rival receives the information |
| Subjective interpretation | A friend considers the disclosure a betrayal |
| Social consequence | The friend's trust decreases |
| Institutional consequence | Access privileges may be revoked |
| Historical consequence | The incident becomes a remembered grievance |

Different observers may interpret the same confirmed event differently.

#### 12.1 Consequence domains

| Consequence | Primary system |
| --- | --- |
| Relationship change | MOIRAI |
| Belief update | MOIRAI |
| Emotional change | MYNDSET |
| Perceived reputation change | MOIRAI |
| Formal obligation creation | GAIA |
| Perceived obligation update | MOIRAI |
| Obligation status | GAIA |
| Inventory transfer | GAIA |
| Currency transfer | GAIA |
| Membership change | GAIA |
| Authority change | GAIA |
| Physical state change | GAIA |
| Event recording | AION |
| Behavioral evidence | MYNDSET |

Consequences should be represented through typed effects that can be evaluated, validated, recorded, and incorporated into subsequent contextual projections.

#### Consequence reconciliation

```mermaid
flowchart TD
 A[Proposed action] --> V{Host validation}
 V -->|Invalid| R[Reject or retry]
 V -->|Valid| C[Commit confirmed effects]
 C --> E[Event receipt]
 E --> G[GAIA world updates]
 E --> M[MOIRAI social updates]
 E --> T[AION history]
 E --> L[Eligible MYNDSET evidence]
 G --> P[Next contextual projection]
 M --> P
 T --> P
```


#### Proposed failure and recovery rules

Use unique action and receipt IDs, revision checks, and idempotent reconciliation. Revalidate stale proposals; reject invalid permissions or insufficient resources. Atomic transactions must commit all required effects or none. Interrupted activities retain only confirmed progress. Retry bounded transient failures and record terminal failures without inventing successful outcomes. Replay should reconstruct confirmed state from retained events; stochastic decisions require recorded seeds or outcomes where replay fidelity is required.

### 13. Agentic simulation lifecycle

1. **Contextual projection:** ARK establishes available circumstances and knowledge.
2. **Motivational evaluation:** MYNDSET identifies relevant preferences, motivations and objectives.
3. **Mechanic discovery:** Applicable actions and interactions are identified.
4. **Causal evaluation:** POE explores potential outcomes where appropriate.
5. **Decision:** The participant selects an intended action.
6. **Reciprocal evaluation:** Other participants independently respond where required.
7. **Host validation:** The simulation verifies rules, permissions and resources.
8. **Execution:** The validated action occurs within the simulation.
9. **Reconciliation:** Confirmed events and consequences update contextual state.
10. **Adaptation:** Relevant experiences become memories or behavioral evidence.

Confirmed outcomes become context for subsequent decisions. Not every action requires expensive predictive reasoning or generative AI inference. Execution strategy should be proportionate to complexity, uncertainty, and significance.

#### Branching execution lifecycle

```mermaid
flowchart TD
 A[Authorized context] --> B[Goals and mechanic discovery]
 B --> C{Candidate available?}
 C -->|No| W[Wait or reconsider]
 C -->|Yes| D[Select suitable reasoning level]
 D --> E[Propose action]
 E --> F{Participant response needed?}
 F -->|Yes| G[Independent response]
 F -->|No| H[Host validation]
 G --> H
 H --> I{Valid outcome?}
 I -->|No| W
 I -->|Yes| J[Execute and record confirmed effects]
 J --> K[Reconcile and adapt]
 K --> A
 W --> A
```


#### Proposed simulation fidelity and scalability

| Fidelity | Evaluation strategy |
| --- | --- |
| High | Detailed active interactions and contextual reasoning |
| Medium | Periodic decisions and simplified ongoing activities |
| Low | Abstract background economic and institutional updates |
| Dormant | Retain state until relevant triggers occur |

Fidelity is independent of reasoning level. Promote agents based on relevance, active commitments, risk or player interaction. Preserve identity, ownership, knowledge, relationships and confirmed history across transitions. Aggregate background updates must reconcile with individual state without double counting. Use bounded work queues, cached revision-scoped projections and per-tick budgets; measure latency, throughput, memory and inference usage before making scale claims.

#### Time, ordering and fairness

Support real-time, turn-based, tick-based, event-driven and hybrid host configurations. Simulation time is authoritative; wall time is used for external latency and optional human response deadlines. Record clock domain on deadlines. Use logical sequence numbers for confirmed events, stable ordering for simultaneous commits, and a versioned priority policy. Process decisions against snapshots, then revalidate at commit. Fairness can use aging priorities and per-agent quotas; urgent events may preempt but cannot indefinitely starve ordinary work. Activities record start, progress and completion. Offline progression and time acceleration use bounded catch-up or aggregate updates with reconciliation; never silently skip obligations or duplicate resources. Pause and resume semantics must specify whether wall-clock deadlines continue.

## Part VII. Security, privacy and integrity

### 14. Security, privacy and adversarial scope

Treat player text, external data and generated content as untrusted. Only authenticated host handlers may commit effects. Enforce schema validation, actor permissions, observer-scoped access, resource limits and idempotency independently of model output.

| Threat | Proposed control and test |
| --- | --- |
| Prompt injection | Treat dialogue as data; test attempts to override rules or reveal hidden facts |
| Impersonation | Bind actor identity to authenticated session, not text |
| Resource exploits | Atomic commits, invariant checks, replay and duplicate receipt tests |
| Collusion and griefing | World-specific abuse rules, rate limits, audit trails and human review; distinguish legitimate fictional alliances |
| Inference abuse | Per-agent and session budgets, bounded retries and safe fallback |
| Generated content | World-specific content policy, moderation, age-appropriate presentation and reporting |
| Sensitive interactions | Explicit availability and presentation boundaries for violence, coercion and other sensitive content |

Human MYNDSET modeling is optional and requires informed, purpose-specific authorization. Minimize collected data; separate gameplay state from personal profiles; restrict access and retention; provide inspection, correction, export and deletion workflows where applicable. Withdrawal stops optional collection and learning; explain any necessary retention of transaction or safety records. Do not expose private profiles to other participants or use them for unrelated purposes without authorization. Test access isolation and consent withdrawal. These are proposed product requirements, not claims of legal compliance.

## Part VIII. Evaluation, benchmarks and development

### 15. Evaluation framework

| Evaluation dimension | Core question |
| --- | --- |
| Coherence | Does behavior make sense within available context? |
| Individuality | Do distinct identities produce meaningful behavioral differences? |
| Autonomy | Can participants initiate and respond independently? |
| Reciprocity | Do interactions preserve independent participant decisions? |
| Novelty | Can unexpected but plausible outcomes arise? |
| Consequentiality | Do actions meaningfully influence subsequent circumstances? |
| Persistence | Are confirmed outcomes retained consistently? |
| Social complexity | Can individual interactions influence collective structures? |
| Economic integrity | Are ownership, transactions and resources accounted for? |
| Knowledge integrity | Do participants act on appropriately available information? |
| Explainability | Can relevant contributing factors be inspected? |
| Counterfactual sensitivity | Do changes in context or identity produce meaningful differences? |
| Computational efficiency | Is reasoning proportionate to decision requirements? |
| Long-term stability | Can the simulation maintain coherence over extended operation? |

The intended quality of emergence is **coherent unpredictability**: outcomes that may surprise participants while remaining understandable through their contributing circumstances and decisions.

#### Proposed testing methodology

| Test | Evidence to collect |
| --- | --- |
| Contract validation | Invalid actions rejected; no unauthorized state changes |
| Reciprocal interaction | Recipient can refuse or counter; no forced belief updates |
| Economic invariants | Resource and currency accounting across transactions |
| Knowledge isolation | Hidden facts absent from unauthorized projections |
| Replay and recovery | Duplicate receipts do not duplicate effects; confirmed history reconstructs |
| Counterfactual evaluation | Controlled changes to identity or context alter plausible decisions |
| Emergence runs | Multiple seeds, baseline comparisons, diversity and persistence of outcomes |
| Fidelity transitions | No duplicated resources or discontinuous histories |
| Performance | Decision latency, queue depth, inference cost and throughput |

Use deterministic fixtures for invariants and repeated stochastic runs for behavioral evaluation. Establish acceptance thresholds per world before testing; report failures and uncertainty. Forecast calibration requires observed outcomes, not merely plausible explanations.

#### Behavioral diversity and emergence benchmarks

Compare traditional rule-based agents, LLM-only agents, AMP with shared identity, and AMP with individualized MYNDSET under matched worlds, opportunities, seeds and comparable budgets. Report decision distribution, identity consistency, refusal and counteroffer rates conditional on opportunity, relationship and value sensitivity, coalition diversity, narrative diversity, convergence over time, and consequential event persistence. Track invalid actions and knowledge leakage alongside novelty. Use repeated runs and uncertainty intervals; distinguish genuine interaction-driven outcomes from scripted triggers.

Illustrative pilot acceptance criteria (proposed, not universal): zero unauthorized commits or hidden-fact leaks in deterministic fixtures; all required reciprocal response branches reachable; at least two distinct choices across deliberately contrasting profiles in each of three controlled dilemmas; individualized agents exceed the shared-identity baseline on a preregistered diversity metric without reducing coherence below a preregistered threshold. Define scenario-specific refusal bands from authored identities before runs, not a universal target. Record sample size, seed, configuration, costs and failures. Forecast accuracy uses observed outcomes and appropriate scoring such as Brier score for probabilistic binary events.

### 16. AMP design maturity model

| Level | Capability | Description |
| --- | --- | --- |
| 1 | Contextual agents | Agents respond to available world context. |
| 2 | Individualized agents | Behavior reflects persistent individual identities. |
| 3 | Interactive agents | Participants initiate and reciprocate meaningful interactions. |
| 4 | Consequential societies | Interactions produce persistent social and economic changes. |
| 5 | Emergent institutions | Participants collectively establish and modify organizations. |
| 6 | Evolving realities | Individual and collective behavior continuously influence one another across interconnected domains. |

Each level builds upon preceding capabilities. This is a proposed development framework, not an assessment of current implementation maturity.

#### Proposed exit criteria

| Level | Minimum reproducible demonstration |
| --- | --- |
| 1 | Pass observer isolation and unknown-versus-false fixtures with zero violations |
| 2 | Pass contrasting-profile counterfactual tests in at least three dilemmas |
| 3 | Demonstrate independent initiation, acceptance, rejection, counteroffer and timeout |
| 4 | Replay a multi-agent social and economic scenario with no invariant violations and persistent consequences |
| 5 | In repeated seeded runs, form and modify at least one institution through participant decisions without a scripted formation sequence; record unsuccessful runs too |
| 6 | Demonstrate institution-to-agent feedback across at least three subsequent decision cycles and two simulation domains, with replay and stability checks |

These are proposed pilot gates; define run counts, duration and quantitative thresholds before evaluation. Higher levels require earlier gates. No current maturity level is asserted.

### 17. Supporting specifications

The overall design guide sits above individual technical specifications. The following is a proposed documentation hierarchy, not a representation of the current repository structure.

```text
AMP/
  DESIGN-GUIDE.md
  ark/
    World State
    Social State
    Temporal State
  myndset/
    Behavioral Identity
    Motivations
    Decision Policies
    Learning
  poe/
    Outcome Prediction
    Causal Modeling
    Decision Evaluation
  mechanics/
    Mechanics Dictionary
    Interaction Protocols
    Consequence Registry
    Composition Registry
    World Bindings
  integration/
    Host Authority
    Execution Contracts
    State Reconciliation
  evaluation/
    Behavioral Evaluation
    Social Emergence
    Economic Integrity
    Simulation Stability
GAIMS/
  World Authoring
  Agent Configuration
  Mechanic Configuration
  Simulation Management
  Observation and Testing
```

### 18. Architectural vision

AMP is designed to establish the conditions under which autonomous participants can inhabit, interpret, interact with, and collectively influence persistent realities.

Designers establish the foundations of these realities through structured context, mechanics, rules, and creative direction. Participants express individual behavioral identities through autonomous decisions and meaningful interactions.

Confirmed consequences alter relationships, economies, institutions, and world conditions. These evolving structures subsequently influence the participants that inhabit them.

Through this continuous relationship between individual behavior and collective evolution, AMP seeks to enable interactive experiences capable of producing coherent, consequential, and emergent social behavior.

**AMP | Context. Character. Causality.**

**Top-down structure. Bottom-up emergence. Bidirectional causality.**

---

This guide is a working design draft, not an authoritative specification or verified implementation audit. It complements the Mechanics Dictionary and individual system specifications.

## Appendix: terminology and revision mapping

AMP is the architecture name; its formal expansion is pending confirmation. GAIA is the world-state module of ARK; GAIMS is the separate development infrastructure. Jev is a proposed probabilistic judgment integration. Host means the authoritative game or application runtime.

| v0.2 section | v0.3 section |
| --- | --- |
| 1 | 1 |
| 2 | 2 |
| 4 | 3 |
| 3 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 9 | 8 |
| 11 | 9 |
| 12 | 10 |
| 13 | 11 |
| 8 | 12 |
| 10 | 13 |
| New | 14 |
| 14 | 15 |
| 15 | 16 |
| 16 | 17 |
| 17 | 18 |

Revision v0.3 incorporates review feedback; operational choices and pilot thresholds are proposals pending private implementation reconciliation.

**evermoot | Rooted in Reality.**


---

## II. Core intelligence

<a id="source-3"></a>

### Source 3: ark/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/ark/README.md) · Blob SHA: `21736399973d583bd15ea10289c9272707fe38ed`

# ARK | Agentic Reality Kit

**Context | The foundations of a living world.**

ARK provides structured context for autonomous agents to inhabit shared, evolving realities. Meaningful agentic simulations require persistent world state, individual knowledge and relationships, economic and institutional structures, and continuity across time.

ARK builds contextual projections from host-confirmed events, separating objective reality from what individual agents know or believe.

<p align="center">
  <img src="../assets/branding/2FF19362-E81E-4CAB-B83B-45DF46699C86.png" alt="ARK: GAIA, MOIRAI and AION" width="100%">
</p>

## Architecture

| Module | Domain | Foundational question |
| --- | --- | --- |
| GAIA | World State | What exists? |
| MOIRAI | Social State | Who exists within the world, how are they connected, and what do they know? |
| AION | Temporal State | What happened, when, and in what sequence? |

ARK evokes the Greek *archai* (ἀρχαί), meaning beginnings or first principles. Its modules draw on mythology as metaphors for reality, social existence, and temporal continuity.

The categories below describe architectural scope and world-authoring vocabulary, rather than a claim that every category has a dedicated runtime subsystem.

## GAIA | World State

*Named after Gaia, the Greek personification of Earth.*

GAIA represents objective reality through typed entities, attributes, structural relationships, and host-confirmed state changes.

| Category | Context |
| --- | --- |
| Entity and environmental | Worlds, locations, settlements, species, populations, characters, objects, resources, conditions |
| Cultural and ideological | Cultures, languages, traditions, faiths, belief systems, ideologies, customs |
| Political and institutional | Governments, factions, subfactions, organizations, offices, authority, jurisdiction, membership |
| Economic and material | Ownership, wealth, commodities, production, consumption, occupations, trade, agreements, resource dependencies |
| Structural integrity | Typed relationships, referential integrity, hierarchy validation, world-specific attributes and rules |

Designers supply world-specific entities, attributes and rules; GAIA supplies the structural vocabulary. The host remains authoritative over confirmed changes. GAIA separates objective reality from individual interpretations of it.

## MOIRAI | Social State

*Named after the Greek Fates, whose threads symbolize interconnected lives.*

MOIRAI situates agents within the world defined by GAIA. It represents world-specific agent instances, roles, directed relationships and observer-specific beliefs.

| Category | Context |
| --- | --- |
| Agent context | Unique agent IDs, roles, responsibilities, circumstances, MYNDSET profile references |
| Interpersonal context | Kinship, friendship, rivalry, loyalty, trust, reputation, obligations |
| Institutional and collective context | Membership, hierarchy, allegiance, professional relationships, authority, collective interests |
| Knowledge and perception | Subjective beliefs, available facts, observations, reports, asymmetric information, authorized projections |

Agents can inhabit the same objective reality while possessing different knowledge, relationships and responsibilities. These differences provide contextual foundations for cooperation, competition, negotiation and conflict.

### MOIRAI character agents and MYNDSET

| MOIRAI | MYNDSET |
| --- | --- |
| Situated character context | Behavioral identity |
| Who the agent is within a particular world | How the agent tends to think, decide and behave |
| Agent instance, roles and relationships | Personality, values, motivations and decision policies |
| Subjective knowledge and beliefs | Behavioral preferences and evidence-based learning |
| World-specific context | Profile that can be referenced across contexts |

The same MYNDSET profile could inform a merchant in one simulation and a military officer in another. Each MOIRAI instance has distinct roles, relationships and available knowledge. Conversely, two agents with similar circumstances may make different choices because their MYNDSET profiles differ.

MOIRAI supplies situated context; it does not duplicate the personality model or independently choose actions. Current projections require caller authorization and explicit permitted relationship IDs.

## AION | Temporal State

*Named after Aion, the Greek personification of enduring or cyclical time.*

AION organizes simulation time, confirmed events, historical relationships and observer-specific memory.

| Category | Context |
| --- | --- |
| Simulation time | Clocks, generations, revisions, temporal ordering, snapshot identification |
| Events and history | Ordered host-confirmed events, state transitions, explicit links between events |
| Knowledge and memory | Authorized event metadata, time of occurrence, time of discovery, links between visible memories |
| Continuity and integrity | Revision-specific projections, reconstruction from contiguous confirmed event streams, distinction between history and hypothetical outcomes |

What happened, when it happened, and when an agent learned about it are distinct. An agent may discover an earlier event much later without rewriting history. Hidden event payloads are not automatically disclosed. Explicit event links preserve historical relationships; they do not independently prove causation.

## How ARK works

1. **Establish reality:** GAIA represents entities, structures, attributes and relationships.
2. **Situate agents:** MOIRAI represents individual roles, relationships and available knowledge.
3. **Preserve continuity:** AION organizes confirmed events, time and observer-specific memories.
4. **Project context:** ARK supplies an authorized, observer-specific snapshot.
5. **Evaluate decisions:** MYNDSET supplies behavioral preferences; POE explores possible actions and consequences.
6. **Reconcile outcomes:** The host validates actions and confirms actual events, which inform subsequent ARK projections.

## Context provisioning for LLMs

In the intended LLM-assisted path, ARK supplies revision-scoped, observer-specific context: authorized facts, beliefs, relationships, relevant events and available knowledge. A model can interpret this context and generate situated responses without receiving unrestricted world state. Unknown facts remain unknown; reports and beliefs are not automatically objective truth.

Generated claims, memories or descriptions do not become confirmed events. Proposed actions pass through supported mechanics and host validation. Context minimization, authorization and protection against hidden-fact leakage require integration testing; this preview does not establish a production LLM context pipeline.

## Emergent social behavior

Consider a settlement experiencing a food shortage.

- **GAIA** represents resources, merchants, households, prices, ownership and governing institutions.
- **MOIRAI** represents economic responsibilities, relationships, obligations and differences in what characters know.
- **AION** preserves the events leading to the shortage, previous transactions and the sequence in which information becomes available.
- **MYNDSET** informs responses through individual values, motivations and behavioral tendencies.
- **POE** evaluates potential consequences of trade, rationing, cooperation and conflict.

A merchant may raise prices, a household may reduce consumption, a council may introduce rationing, and neighboring settlements may negotiate trade agreements. These are illustrative possibilities, not a recorded execution of this scenario.

The interaction of persistent context, individual identity and causal evaluation is intended to support emergent social behavior and functioning simulated economies.

For a bounded interactive example, explore the firewood purchase and council vote in the [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/).

## Applications

| Application | Contextual requirements |
| --- | --- |
| Colony simulations | Resources, occupations, households, relationships and economies |
| Role-playing games | Characters, factions, knowledge, reputation and history |
| Grand strategy | Governments, institutions, diplomacy, cultures and territorial relationships |
| Virtual societies | Autonomous participants, social structures, economies and evolving relationships |
| Agentic environments | Shared state, individual knowledge, authority and coordination |

Explore the [World Databases](../world-databases/) for examples of world-authoring ontologies across fantasy, science fiction, historical and contemporary settings.

## ARK within AMP

| System | Responsibility |
| --- | --- |
| ARK | Context: What exists, what happened, and what is known |
| [MYNDSET](../myndset/) | Character: How agents tend to think, decide and behave |
| [POE](../poe/) | Causality: What could happen next, and why |

## Technical integration

Inspect the [bridge request](../integrations/bridge-scene/request.json). Its contextual scope identifies the world, generation, revision, simulation time, observer and snapshot. The facts and known keys describe the available decision context. A different observer may know less or believe something different.

ARK can reconstruct state from a contiguous confirmed event stream retained by the host. The host remains responsible for durable storage, authorization, action validation and authoritative state changes.

### Implementation scope

The technical preview documents foundational contracts, typed ontologies, event projections and observer-specific context. Comprehensive access control and cross-module referential validation remain integration work. The architectural categories above do not establish a complete persistent simulation runtime or independently validated emergent society.

See the [Evidence and Provenance Guide](../docs/evidence.md) for source revision, fixtures and validation requirements.

---

**evermoot | Rooted in Reality.**


<a id="source-4"></a>

### Source 4: myndset/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/myndset/README.md) · Blob SHA: `a95ee29c9159e417b239e46955bd27289aca69f1`

# MYNDSET | Character

**Character | Individualized behavioral intelligence.**

MYNDSET represents how human and autonomous participants tend to interpret circumstances, evaluate choices and behave. Its design separates behavioral identity from the world-specific agent instance maintained by [ARK](../ark/). A profile can inform different roles without making their knowledge, relationships or circumstances interchangeable.

## Behavioral architecture

The following dimensions describe the intended modeling vocabulary, not a claim that every dimension has a verified runtime implementation.

| Dimension | Purpose |
| --- | --- |
| Personality | Big Five (OCEAN) traits and behavioral tendencies |
| Archetypes | Primary, secondary and shadow patterns of characterization |
| Values | Priorities, commitments and competing principles |
| Motivations | Immediate needs, objectives and longer-term ambitions |
| Cognition | Interpretation, judgment and decision tendencies |
| Emotional state | Dynamic influences on behavior |
| Conditional decision policies | Context-dependent preferences for available actions |

Traits are not deterministic scripts. The same identity can favor different actions as circumstances change; different identities can favor different actions in the same circumstances.

## Identity and behavioral projection

A situated participant receives authorized context from ARK, including relevant facts, relationships and roles. A behavioral projection supplies preferences to [POE](../poe/) for evaluation alongside objectives, rules and constraints. Preferences do not grant permission to act or establish the probability of success.

```mermaid
flowchart LR
 I[MYNDSET identity] --> P[Behavioral projection]
 C[Authorized ARK context] --> E[Decision evaluation]
 P --> E
 E --> A[Action proposal]
 A --> H[Host validation and execution]
 H --> O[Confirmed observation]
 O --> L[Policy-governed learning]
 L --> I
```

This diagram describes the intended feedback loop. The public bridge fixture covers selected portions, not an independently verified closed-loop demonstration.

## Individuality in practice

Consider two participants offered the same opportunity to share scarce food. One may prioritize compassion and loyalty, while another prioritizes household security and savings. Both receive the same available actions and world constraints. Their preferences may differ, but the recipient independently decides whether to accept an offer and the host validates any transfer. This is an illustrative design example.

## LLM-assisted character expression

MYNDSET is intended to condition generative outputs with relevant behavioral identity, motivations, emotional state and context-dependent preferences. An LLM can express a participant's perspective through dialogue, interpret a request or propose an action consistent with the supplied profile. ARK provides situated knowledge and relationships; the profile alone does not grant knowledge or authority.

For example, two synthetic participants can express different responses to the same request while retaining the same available facts and mechanics. Generated dialogue does not prove a trait, establish consent or independently change identity. Durable learning requires authorized, confirmed evidence and applicable policy. The disclosed policy projection tests do not establish LLM character consistency or empirical behavioral validity.

## Signal acquisition and adaptation

The v0.3 profile records one entry per signal key: typed value, explanation, basis, confidence, method and update time. A Big Five value of zero is a low score; null means unknown. An explanation can describe the reasoning behind an inference, while confidence and evidence remain separate.

POE consumes a smaller projection. Compare `identity.projection.action_weights` in the [bridge](../integrations/bridge-scene/request.json) and [gate](../poe/fixtures/goal-directed.v0.1.0.json) requests. A weight describes an actor’s preference; it does not measure the probability that an action succeeds.

Role-conditioned learning can use confirmed gameplay choices under the applicable policy. In the upstream bridge test, a synthetic courier’s choice yields a bounded shift from 50 to 51. Redelivering the same observation after restoring the identity is rejected. See the [actual assertions](../docs/evidence.md). The coefficient is authored for the fixture; it is not an empirical personality finding.


The disclosed learning excerpt weights an authored update by role relevance, decision freedom, informativeness and prior confidence. Numeric updates are bounded against the registered scale. Human learning is subject to authorization and applicable policy; roleplay is not automatically evidence of durable personal identity. The published example does not establish empirical validity of the action-to-trait mapping.

## Human and autonomous participants

Human participants retain control of their own choices. Autonomous participants may use behavioral projections in decision evaluation. Both can generate confirmed observations, subject to distinct learning and authorization policies. A profile is a model of tendencies, not a diagnosis or guarantee of behavior.

## Technical integration and evidence

- [Technical audit](../docs/technical-audit.md): selected TypeScript learning logic, Rust integration excerpts and expected assertions.
- [Bridge request](../integrations/bridge-scene/request.json): preset action preference and observer context.
- [Evidence and provenance](../docs/evidence.md): pinned upstream revision and verification boundaries.
- [Design Guide](../AMP-Design-Guide-v0.3-Preview.md): proposed identity, arbitration and learning architecture.

The public materials do not establish a verified trait-to-action mapping, subsequent decision changes after learning, or population-level behavioral calibration. These require additional runtime evidence.

---

**evermoot | Rooted in Reality.**


<a id="source-5"></a>

### Source 5: poe/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/poe/README.md) · Blob SHA: `3e263b46457b84adb4f3bc8d1929d0eab1b7e7f1`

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


---

## III. Infrastructure

<a id="source-6"></a>

### Source 6: mechanics/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/mechanics/README.md) · Blob SHA: `d64d50fd85cb53a18230780bb903b8f6ab7fe3f8`

# AMP | Mechanics Dictionary

**Interaction | A shared semantic vocabulary for interactive realities.**

The proposed AMP Mechanics Dictionary defines actions, interactions, activities, objectives, transitions, events, processes and compositions independently of a particular game's presentation. It connects contextual and behavioral intelligence to the mechanics a host makes available.

This selective preview reproduces the taxonomy and representative examples disclosed in the [Design Guide v0.3](../AMP-Design-Guide-v0.3-Preview.md). The guide reports 276 proposed entries across 12 domains, including 106 Social Interaction Primitive entries. These counts describe a design reference, not implemented runtime capabilities. The complete dictionary and proprietary bindings are not distributed here.

[Explore the dictionary preview](dictionary-preview.md).

## Integration

ARK supplies situated context; MYNDSET supplies behavioral preferences; POE evaluates hypothetical consequences using available rules. The host determines enabled mechanics, validates permissions and commits actual effects. A semantic definition does not itself implement a mechanic.

Reciprocal interactions preserve independent participant responses. Transactional interactions require authoritative validation. Agents cannot register arbitrary executable mechanics or unilaterally determine another participant's response.

See the [Design Guide](../AMP-Design-Guide-v0.3-Preview.md) for proposed discovery, versioning, concurrency and interaction protocols.

---

**evermoot | Rooted in Reality.**


<a id="source-7"></a>

### Source 7: mechanics/dictionary-preview.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/mechanics/dictionary-preview.md) · Blob SHA: `566b825c5d9c52b9a295020c50453bdec888a421`

---
document_type: "selective_mechanics_preview"
source: "AMP Design Guide v0.3, section 6"
status: "proposed_design"
runtime_verified: false
---

# AMP | Mechanics Dictionary Preview

This document contains representative public design vocabulary, not the complete proprietary dictionary or executable mechanic contracts.

## 6.1 Mechanics taxonomy

| Domain | Scope |
| --- | --- |
| Physical | Movement and environmental interaction |
| Biological | Survival and physiological processes |
| Cognitive | Perception, knowledge and reasoning |
| Social | Interpersonal interactions |
| Economic | Production, exchange and ownership |
| Institutional | Governance, authority and obligations |
| Cultural | Traditions, norms and collective identity |
| Diplomatic | Intergroup and interinstitutional relations |
| Conflict | Competition, aggression and resolution |
| Developmental | Learning, adaptation and progression |
| Temporal | Events, continuity and historical processes |
| Causal | Predictions, consequences and outcomes |

## 6.2 Social Interaction Primitives

| Category | Representative primitives |
| --- | --- |
| Communication | Greet, converse, ask, inform, warn |
| Cooperation | Assist, collaborate, share, teach, protect |
| Affiliation | Invite, recruit, court, join, bond |
| Social influence | Persuade, praise, criticize, encourage |
| Commitments | Request, offer, promise, accept, decline |
| Information | Observe, disclose, conceal, investigate |
| Interpersonal conflict | Accuse, confront, apologize, reconcile |
| Social recognition | Thank, honor, reward, condemn |

The Mechanics Dictionary v0.3 contains 276 entries across 12 domains, including 106 Social Interaction Primitive entries.

## 6.3 Mechanic classifications

| Type | Description |
| --- | --- |
| Action | Independently executable behavior |
| Interaction | Behavior involving participant responses |
| Activity | Sustained or recurring behavior |
| Objective | Desired condition or outcome |
| Transition | Change in an entity's state |
| Event | Confirmed occurrence |
| Process | Computational or system-level operation |
| Composition | Coordinated collection of mechanics |

This distinction prevents objectives, events, and consequences from being incorrectly treated as directly executable actions.

## 6.4 Interaction protocols

| Protocol | Execution model |
| --- | --- |
| Unilateral | A participant attempts an independently executable action. |
| Reciprocal | Other participants independently evaluate and respond. |
| Transactional | Participants establish an agreement requiring authoritative validation and execution. |

## 6.5 Mechanic composition

| Emergent behavior | Potential constituent mechanics |
| --- | --- |
| Friendship | Converse, assist, share, bond |
| Commercial partnership | Negotiate, promise, contract, collaborate |
| Political movement | Criticize, persuade, recruit, coordinate |
| Investigation | Observe, question, investigate, verify |
| Peace agreement | Negotiate, concede, pledge, ratify |
| Institutional formation | Recruit, negotiate, found, elect |

Compositions represent possible behavioral pathways, not predetermined execution sequences unless host rules demand them.



## Illustrative reciprocal interaction

A participant requests food. The recipient independently evaluates the request and may accept, decline, defer or counteroffer where the host enables those responses. An agreement does not itself transfer inventory; the host validates the agreed terms and commits the transfer. Confirmed effects can inform subsequent context and behavioral observations.

This example is a conceptual protocol, not a recorded execution or an authoritative mechanic schema.

[Return to Mechanics overview](README.md) · [Read the Design Guide](../AMP-Design-Guide-v0.3-Preview.md)


<a id="source-8"></a>

### Source 8: gaims/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/gaims/README.md) · Blob SHA: `f0989ddcf148a485a249398663a2415c85a99f91`

# GAIMS | Generative Agent Infrastructure Management System

**Infrastructure | Authoring, orchestration and observation.**

GAIMS is Evermoot's proposed development and orchestration infrastructure for creating AMP-powered interactive experiences. It connects world authoring, behavioral identity configuration, interaction design, simulation management and technical observation.

## Intended responsibilities

| Area | Purpose |
| --- | --- |
| World authoring | Configure ARK entities, relationships, rules and contextual structures |
| Character authoring | Configure MYNDSET profiles and behavioral preferences |
| Interaction design | Configure available mechanics and protocols |
| Causal authoring | Configure POE rules, objectives and constraints |
| Simulation management | Orchestrate simulation workflows and execution budgets |
| Observation | Inspect decisions, confirmed outcomes and behavioral observations |
| Testing and debugging | Reproduce scenarios, compare configurations and evaluate behavior |
| Engine integration | Connect authoring and orchestration workflows to host applications |

## Relationship to AMP

AMP provides the core intelligence architecture: ARK (Context), MYNDSET (Character) and POE (Causality). GAIMS is intended to support development and orchestration around those systems. [MYNDGAMES](../myndgames/) is the documented host integration interface for action intents and receipt reconciliation. The precise boundary between GAIMS orchestration and MYNDGAMES runtime responsibilities remains subject to private implementation reconciliation.

```mermaid
flowchart TD
 G[GAIMS authoring and orchestration] --> A[AMP configuration]
 A --> R[ARK]
 A --> M[MYNDSET]
 A --> P[POE]
 R --> H[Host integration]
 M --> H
 P --> H
 H <--> X[Authoritative application]
```

## Model orchestration and inference management

GAIMS is intended to configure model access and reasoning routes, supply authorized context, manage inference budgets and observe structured outputs. The proposed routing hierarchy spans traditional AI, lightweight probabilistic judgment (Jev where integrated), AMP reasoning and LLM generation. Model choice may depend on task complexity, uncertainty, latency and available budget.

Intended observability includes model calls, token consumption, latency, cost, output validation and fallback behavior. Provider portability and local versus remote inference are design objectives, not verified production capabilities. Generated outputs must remain within the host's action and authorization boundaries. No inference savings or GAIMS runtime performance are asserted here.

## Integration direction and maturity

Unity, Blender and Apple Foundation Models are intended integration directions, not verified production integrations in this preview. The MYNDGAMES documentation separately describes upstream Unity and Unreal scaffolding, Swift inference adapters and a reference LLM transport. This repository does not distribute production engine integrations or a GAIMS runtime.

The [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/) illustrates the value of inspecting simulation context, identity changes and possible consequences. It should not be treated as proof of a complete GAIMS implementation.

See the [Design Guide](../AMP-Design-Guide-v0.3-Preview.md) and [Investor Review Brief](../Evermoot-Investor-Review-Brief.md) for design scope and commercial context.

---

**evermoot | Rooted in Reality.**


<a id="source-9"></a>

### Source 9: myndgames/README.md

[Original source](https://github.com/EvermootLLC/amp-preview/blob/554a02c2e56e76c3c67ef353d2b63eb4141f95c2/myndgames/README.md) · Blob SHA: `460f00dfe546f5ce66922eff4d8d5627b9c783bb`

# MYNDGAMES | Host integration

The host supplies relevant entities, visible facts, supported actions and rules. MYNDGAMES connects that application to AMP. The native adapter binds ARK context and a MYNDSET projection to POE reasoning; the gateway manages an intent through host validation and confirmation.

A recommendation is safe to discard. Once an intent has been submitted, a lost reply creates a different problem: the host may already have committed it. The gateway can restore its local checkpoint and query the host’s retained receipt. An unknown result remains unresolved. The host must deduplicate by intent ID and persist the receipt with the action.

The ecosystem also contains a reference LLM transport, Swift inference adapters, and Unity and Unreal scaffolding. These have different levels of maturity; this preview does not distribute production engine integrations.

