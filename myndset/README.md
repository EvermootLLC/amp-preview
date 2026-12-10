# MYNDSET | Character

**Character | Individualized behavioral intelligence.**

MYNDSET is a behavioral intelligence system designed to model and evolve human and autonomous identities, informing how participants interpret circumstances, evaluate choices and behave. Its design separates behavioral identity from the world-specific agent instance maintained by [ARK](../ark/). A profile can inform different roles without making their knowledge, relationships or circumstances interchangeable.

## Core capabilities

| Capability | Purpose |
| --- | --- |
| Behavioral Modeling | Represent individualized behavioral identity through structured profiles. |
| Behavioral Interpretation | Interpret events, dialogue and interactions through profile attributes. |
| Behavioral Reasoning | Inform judgment, decision-making and expression through identity. |
| Experiential Learning | Infer contextual behavioral signals from observed decisions and interactions to refine identity models. |

Identity informs interpretation, decisions and expression; observed interactions provide evidence for refining identity and learning reusable behavioral relationships.

## Behavioral Interpretation

MYNDSET provides a structured behavioral interpretation layer for events, dialogue, decisions and interactions. Personality, archetypes, values, motivations and cognition inform how a participant may perceive, interpret and evaluate incoming information and how a response may be expressed.

| Direction | Utility |
| --- | --- |
| Inputs | Interpret events, dialogue, intentions and circumstances through behavioral identity and authorized ARK context. |
| Outputs | Inform dialogue, reasoning, decisions, narrative, communication style and adaptive experiences. |
| Feedback | Use authorized observations to refine profile values and evaluate behavioral hypotheses. |

The same event can produce different interpretations under different profiles without changing the underlying facts. A profile does not grant knowledge or authority.

## Profile-Centric Learning

MYNDSET separates behavioral identity from personal identity. The intended reusable learning layer focuses on relationships between profile attributes, contextual circumstances and observed behavior rather than named individuals.

For example, an observation may inform a hypothesis about how a profile with high Openness and a Creator archetype responds to a novel opportunity. The hypothesis can inform subsequent interpretation and expression for compatible profiles, subject to context, uncertainty and validation. It is not a deterministic prediction.

Individual profile refinement and reusable attribute-level learning are distinct operations. The former updates an authorized profile from relevant evidence; the latter seeks generalizable relationships across appropriately governed observations. Neither requires personal identifiers as reasoning inputs.

## Privatized Personalization

MYNDSET is designed to enable personalized experiences through authorized behavioral profiles without requiring applications to know the personal identity of participants. Applications should receive only the attributes relevant to the interaction, with access, modification and disclosure governed by applicable permissions.

This supports portable behavioral identity, reciprocal input interpretation and output generation, and individualized human and autonomous experiences. Profiles may still constitute sensitive personal data even without direct identifiers. Data minimization, consent, access controls, retention limits and protection against reidentification are necessary design requirements, not established privacy guarantees.

## Experiential Learning

*“You learn more about a person from an hour of play than you do in a year of conversation.”* (Attributed to Plato*)

AMP generates contextual behavioral data from signals inferred through decision-making.

Interactive experiences provide circumstances in which participants encounter competing values, motivations, incentives and priorities. ARK establishes the participant's available knowledge, relationships, role and circumstances. MYNDSET interprets confirmed observations under applicable learning policies. POE evaluates possible consequences and causal relationships, while the host confirms actual actions and outcomes.

A decision to defend an ally, for example, may reflect loyalty, duty, compassion or strategic self-interest. The available alternatives, incentives, risks and relationships provide evidence for distinguishing these interpretations. No single choice establishes a durable trait.

```mermaid
flowchart LR
 C[ARK context] --> D[Participant decision]
 I[MYNDSET identity] --> D
 P[POE causal evaluation] --> D
 D --> H[Host-confirmed observation]
 H --> L[Policy-governed signal inference]
 L --> I
```

The intended learning loop supports adaptive experiences, persistent behavioral profiles across compatible experiences, individualized autonomous agents and behavioral research. Human profile learning requires authorization and must distinguish roleplay from evidence of personal identity. These applications are design objectives; empirical inference accuracy and cross-experience generalization require validation.

\*Quotation commonly attributed to Plato; original attribution unverified.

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

The following mechanisms support the experiential learning design described above.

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
