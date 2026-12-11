<h1 align="center">The Evermoot Intelligence Ecosystem</h1>

<p align="center"><strong>Technical Preview</strong></p>

<p align="center"><strong>Agentic architecture for<br>emergent sandbox simulations</strong></p>

> **Public Preview | Limited Disclosure**
>
> This repository selectively previews AMP. Full implementation details and internal workflows are withheld to protect proprietary technology and intellectual property.
>
> **Review scope:** This is a limited public preview, not a comprehensive review of Evermoot’s proprietary implementation.

## The Problem | The Intelligence Gap

Traditional sandbox simulation games are largely constrained by pre-authored content and scripted outcomes. Large language models introduce generative capabilities but the lack of structure leads to context rot, inconsistent behavior, and incoherent storytelling for meaningful simulation experiences.

## Our Solution | AMP

AMP is a proprietary intelligence framework that integrates structured world context, behavioral modeling, and anticipated causality to enable dynamic worldbuilding, autonomous characters, evolving societies, and personalized emergent storytelling.

Its engine- and model-agnostic architecture is designed to support reusable intelligence, modular mechanics, and continuous improvement across interactive experiences.

**Context. Character. Causality.**

Evermoot's primary focus is advancing and commercializing AMP through interactive simulation experiences. **Colonai**, an AMP-powered, moddable colony simulation game framework, is our initial commercial wedge. Subsequent commercialization is intended to expand through additional first-party products and third-party licensing.

*Pre-seed. Read-only preview; no public SDK or installation required.*

[Investor deck](https://evermootllc.github.io/investor-deck/) · [Investor Review Brief](Evermoot-Investor-Review-Brief.md) · [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/)

## Core Technology

<p align="center">
  <img src="assets/branding/amp-banner.png" alt="AMP | ARK, MYNDSET, POE" width="100%">
</p>

### What is AMP?

AMP is an acronym derived from its three interconnected systems: **ARK, MYNDSET, and POE** (Context, Character, and Causality).

### ARK | Agentic Reality Kit

<p align="center">
  <img src="assets/branding/ark.PNG" alt="ARK banner" width="100%">
</p>

**Context · What exists, what happened, and what is known.**

Models persistent realities, social structures, relationships, observer-specific knowledge and historical events.

[Explore ARK →](ark/)

### MYNDSET

<p align="center">
  <img src="assets/branding/myndset.png" alt="MYNDSET banner" width="100%">
</p>

**Character · How agents act, and why.**

Models and evolves human and artificial behavioral identities through traits, values, motivations, observations and contextual decision policies. Profiles inform interpretation, reasoning, dialogue and behavior.

[Explore MYNDSET →](myndset/)

**Sample profile:** [Kris Jones | MYNDSET](myndset/samples/Kris-Jones-MYNDSET.md) — 69 behavioral signals and 28 abstract conditional decision policies for LLM-based contextual interpretation.

### POE | Predictive Outcome Engine

<p align="center">
  <img src="assets/branding/poe.png" alt="POE banner" width="100%">
</p>

**Causality · What could happen next, and why.**

Serves as the Storyteller, orchestrating dynamic simulation experiences through causal reasoning, outcome prediction and narrative progression. Evaluates possible actions, competing objectives and consequences to shape emerging events and coherent storylines within the world's context, behavioral identities and host-defined rules.

[Explore POE →](poe/)

## AMP in Action

| Experience | What it illustrates | Status |
| --- | --- | --- |
| [Colonai](https://colonai.gaims.ai/) | Autonomous settlers, persistent social structures and emergent colony simulation | Exploratory prototype |
| [AMP Observatory](https://evermootllc.github.io/investor-deck/colonai-hud/) | Inspection of individual identities, relationships, social structures and events | Exploratory demonstration |
| [The signet at the ferry](docs/architecture-overview.md#the-signet-at-the-ferry) | Individual knowledge, loyalty, discretion and consequences | Illustrative scenario |
| [Lord of the Kings](scenarios/lord-of-the-kings/burning-forest.md) | Political strategy, asymmetric knowledge and competing interests | Conceptual scenario |
| [Emergent Civilization](scenarios/Emergent_Civilization.md) | Cultural, institutional and societal emergence | Validated LLM demonstration |
| [World databases](world-databases/) | Structured world authoring across six representative settings | Authoring examples |

Third-party fictional settings are illustrative ontology examples; no affiliation, endorsement or license is implied.

## Experiential Learning

*“You learn more about a person from an hour of play than you do in a year of conversation.”* (attributed to Plato)

**AMP is designed to generate contextual behavioral data from signals inferred through decision-making.**

Interactive experiences expose participants to competing values, motivations, incentives and priorities. ARK supplies context, MYNDSET interprets authorized observations, and POE evaluates potential consequences. The host confirms actual actions and outcomes.

```mermaid
flowchart LR
 C[ARK context] --> D[Participant decision]
 I[MYNDSET identity] --> D
 P[POE causal evaluation] --> D
 D --> H[Host-confirmed observation]
 H --> L[Policy-governed signal inference]
 L --> I
```

The intended learning architecture distinguishes individual profile refinement from reusable attribute-level learning: evidence may inform how profiles with particular attributes respond to circumstances, without requiring a named individual as the learning target.

**Privatized Personalization** separates personal identifiers from behavioral identity and supports authorized, selective disclosure. Human profile learning must distinguish roleplay from evidence of personal identity.

[Explore experiential learning →](myndset/#experiential-learning)

## Development infrastructure

| Component | Responsibility |
| --- | --- |
| [GAIMS](gaims/) | Intended authoring, orchestration, production learning, simulation management and observation infrastructure |
| [MYNDGAMES](myndgames/) | Documented host integration, action intents and receipt reconciliation |
| [Mechanics Dictionary](mechanics/) | Proposed semantic interaction vocabulary and protocols |

AMP is designed to support traditional AI, lightweight probabilistic judgment, structured reasoning and LLM generation. The host validates executable proposals and confirms actual effects.

[Architecture and integration overview](docs/architecture-overview.md#integration) · [Design Guide](AMP-Design-Guide-v0.3-Preview.md)

## Ecosystem | One Ecosystem. Endless Experiences.

**Intelligence → Interaction → Insight**

GAIMS is intended to power a reciprocal learning ecosystem connecting production and interactive experiences. Specialized agents learn from design, development, testing, deployment and operations, capturing reusable production knowledge, workflows and technical insights. That intelligence informs subsequent AMP-powered products.

In turn, products generate insights from authorized contextual interactions, decisions, outcomes, testing and operational performance. These insights inform AMP's intelligence and GAIMS's production processes, improving the development and operation of subsequent experiences.

```mermaid
flowchart LR
 G[GAIMS production] --> P[AMP-powered products]
 P --> O[Interaction and operational insights]
 O --> A[AMP intelligence refinement]
 O --> G
 A --> P
 G --> K[Reusable production knowledge]
 K --> G
```

The intended result is compounding capability across two complementary learning domains: **production intelligence** (how experiences are created and operated) and **experiential intelligence** (how participants behave and worlds evolve). Shared technology, modular mechanics and governed learning connect both domains across products.

## Customers & Commercialization

**Initial commercial wedge | Colonai**

Colonai is an AMP-powered, moddable sandbox colony simulation game framework, rather than the name of an individual game. Its shared gameplay foundation is designed to enable an endless variety of themes, art styles and worlds while supporting autonomous settlers, persistent social structures, dynamic economies and emergent storytelling. Our initial customers are sandbox simulation gamers. Colonai provides a focused entry into this market and an environment for demonstrating AMP’s commercial and technical value.

| Expansion channel | Objective |
| --- | --- |
| First-party products | Develop and commercialize additional AMP-powered interactive experiences. |
| Third-party licensing | License AMP and its supporting development infrastructure to compatible creators. |
| Compounding intelligence | Develop reusable behavioral and production intelligence through authorized observations and shared workflows across compatible experiences. |

## Development status & technical evidence

AMP is a proprietary architecture under development. The preview includes selected specifications, actual input fixtures, implementation excerpts and historical upstream CI records.

| Evidence level | Current scope |
| --- | --- |
| Historical upstream tests | Typed identity signals, conditional policies, bounded learning, observer isolation and bridge recovery |
| Public inputs and specifications | Bridge and gate requests, integration contracts and benchmark specifications |
| Exploratory prototypes | Observatory and Colonai |
| Designed or planned | Sustained emergent societies, broader multi-party interactions, GAIMS orchestration and empirical behavioral validation |

Historical tests were not independently rerun for this publication. Public request fixtures are inputs, not recorded execution traces. End-to-end behavioral differentiation, empirical inference accuracy, forecast calibration, production scalability and inference economics remain validation objectives.

**Development priorities:** publish sanitized execution traces; execute controlled behavioral differentiation benchmarks; measure inference quality, latency and cost; advance the Colonai vertical slice.

## Founder | Kris Jones

**Founder & CEO, Evermoot**

Kris Jones brings over 15 years of commercial game development experience, spanning 40+ releases and 100M+ downloads. His experience in sandbox simulation design, systemic gameplay and emergent storytelling informs the development of AMP.

| Commercial game development | Sandbox simulation expertise |
| --- | --- |
| 40+ commercial releases; 100M+ downloads | Licensing experience involving Re-Logic and Rocketcat Games |
| EA/Chillingo licensing | Recognition by Paradox Interactive for Crusader Kings III modding |
| Commercial iOS development: [Trenches, Spell Sword and 1001 Attempts](https://www.engadget.com/2013-04-02-everplay-interactive-plans-a-solid-lineup-this-year.html) | Multiple top-ranked RimWorld modifications |
| PC game development: [Cannibal Crossing (2022)](https://store.steampowered.com/app/1304090/Cannibal_Crossing/) | Systemic gameplay and emergent simulation design |

AMP represents the convergence of this domain expertise with advances in agentic AI, behavioral intelligence and causal reasoning.

[Explore the founder's professional background](https://evermoot.com/kris-jones)

## Technical resources

| Resource | Review focus |
| --- | --- |
| [Detailed architecture overview](docs/architecture-overview.md) | Architectural boundaries, scenarios, reasoning routes and integration examples |
| [AMP Design Guide](AMP-Design-Guide-v0.3-Preview.md) | Design philosophy and proposed operational architecture |
| [Capability status matrix](docs/capabilities.md) | Evidence and verification boundaries |
| [Technical audit](docs/technical-audit.md) | Selected upstream implementation excerpts and assertions |
| [Historical CI and validation records](evidence/) | Historical execution evidence and provenance |
| [Bridge request](integrations/bridge-scene/request.json) · [Gate request](poe/fixtures/goal-directed.v0.1.0.json) | Actual input contracts |
| [Behavioral differentiation benchmark](evidence/benchmarks/behavioral-differentiation.md) | Historical policy tests and proposed end-to-end evaluation |
| [Investor Review Brief](Evermoot-Investor-Review-Brief.md) | Consolidated investor review paths |

## Preview and intellectual property

The full AMP implementation remains proprietary. Publication of this preview does not itself grant an open-source license or rights to third-party material. Formal licensing terms are not established by this README.

## Explore AMP | Suggested Questions

Use these optional questions to explore AMP and Evermoot through the documentation or your preferred LLM.

- How does AMP overcome the limitations of traditional sandbox simulations and standalone LLMs?
- How do ARK, MYNDSET and POE work together?
- How does AMP enable recursive worldbuilding and emerging civilizations?
- How does MYNDSET enable personalized experiences and behavioral learning?
- How does POE orchestrate emergent storytelling?
- How does GAIMS enable compounding intelligence across products?
- How does AMP support reusable mechanics and diverse simulation experiences?
- What distinguishes AMP from existing agentic AI architectures?
- What are Evermoot's potential competitive advantages and commercial opportunities?

For further technical and commercial due diligence, see the [Investor Review Brief](Evermoot-Investor-Review-Brief.md).

---

**evermoot | rooted in reality**
