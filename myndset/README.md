# MYNDSET | Character

**Behavioral intelligence for contextual interpretation, reasoning, expression and experiential learning.**

MYNDSET models and evolves behavioral identity through structured profiles that inform how human and autonomous participants interpret information, evaluate circumstances, express themselves and make decisions.

Within AMP, [ARK](../ark/) (Agentic Reality Kit) supplies situated context, knowledge and relationships; MYNDSET supplies behavioral identity; and [POE](../poe/) (Predictive Outcome Engine) evaluates possible outcomes and causal relationships.

*Pre-seed technical preview: the capability status table distinguishes upstream implementation, historical test evidence and development objectives.*

Behavioral identity is separate from personal identifiers and world-specific agent instances. A profile can inform different roles without making their knowledge, relationships or authority interchangeable.

## Document metadata

| Field | Value |
| --- | --- |
| Document revision | 0.4 (documentation revision, not a runtime release) |
| Updated | 2026-12-09 |
| Identity contract | v0.3 |
| Development stage | Pre-seed technical preview |
| Pinned upstream evidence revision | `49510866aeff4b2ec2020366b0af77a9b2b25b2e` |

## Core capabilities

| Capability | Purpose |
| --- | --- |
| Behavioral Modeling | Represent individualized behavioral identity through structured profiles. |
| Behavioral Interpretation | Interpret events, dialogue and interactions through profile attributes. |
| Behavioral Reasoning | Inform judgment, decision-making and expression through identity. |
| Experiential Learning | Acquire contextual behavioral signals, refine profiles and investigate reusable behavioral relationships. |

## Behavioral architecture

Conditional decision policies connect descriptive behavioral identity to situated action preferences. They operate alongside complementary dimensions of identity.

| Dimension | Purpose |
| --- | --- |
| Conditional decision policies | Context-dependent preferences for available actions |
| Personality | Big Five (OCEAN) traits and behavioral tendencies |
| Archetypes | Primary, secondary and shadow patterns of characterization |
| Values | Priorities, commitments and competing principles |
| Motivations | Immediate needs, objectives and longer-term ambitions |
| Cognition | Interpretation, judgment and decision tendencies |
| Emotional state | Dynamic influences on behavior |

**Implemented upstream; historical CI:** The v0.3 profile records one entry per signal key: typed value, explanation, basis, confidence, method and update time. A Big Five value of zero is a low score; null means unknown. Evidence and confidence remain separate from the explanation.

## Conditional decision policies

A situated participant receives authorized ARK context. MYNDSET supplies a behavioral projection for POE to evaluate alongside objectives, available actions, rules and constraints.

The same identity can favor different actions as circumstances change; different identities can favor different actions in the same circumstances. A profile does not grant knowledge or authority. Action weights express preferences, not probabilities of success.

**Historical fixture evidence:** The public [bridge request](../integrations/bridge-scene/request.json) contains an actual projection excerpt:

```json
{
  "action_weights": {
    "warn": 1
  }
}
```

The [gate request](../poe/fixtures/goal-directed.v0.1.0.json) uses the same integration structure. The host remains authoritative over execution.

Conditional preferences can be authored directly, proposed through semantic reasoning over profile attributes and context, or refined through experiential learning. Authored policies and projections are the existing operational foundation; semantic inference and reusable attribute-level learning extend that design. No universal trait-to-weight formula is assumed.

## Behavioral Interpretation

**Architectural design:** MYNDSET provides a reciprocal interpretation source for events, dialogue, decisions and interactions.

| Direction | Utility |
| --- | --- |
| Inputs | Interpret events, dialogue, intentions and circumstances through behavioral identity and authorized context. |
| Outputs | Inform dialogue, reasoning, decisions, narrative, communication style and adaptive experiences. |
| Feedback | Use authorized observations to refine profile values and evaluate behavioral hypotheses. |

Generative models can use relevant identity attributes to express a participant's perspective, interpret requests and propose contextually appropriate responses. Generated dialogue alone does not establish a trait or change identity.

## Profile-Centric Learning

**Research objective:** The reusable learning objective focuses on relationships between profile attributes, contextual circumstances and observed behavior rather than named individuals.

For example, evidence may inform a hypothesis about how profiles characterized by high Openness and a Creator archetype respond to novel opportunities. Such relationships can inform subsequent input interpretation and output generation for compatible profiles.

| Learning operation | Purpose |
| --- | --- |
| Individual profile refinement | Update an authorized profile from relevant contextual evidence. |
| Reusable attribute-level learning | Investigate generalizable relationships across appropriately governed observations. |

Neither operation requires personal identifiers as reasoning inputs. Behavioral relationships are contextual hypotheses rather than deterministic rules.

## Privatized Personalization

**Design principle:** MYNDSET is designed to enable personalized experiences through authorized behavioral profiles without requiring applications to know the personal identity of participants.

Applications should receive only relevant profile attributes, with access, modification and disclosure governed by applicable permissions. Portable behavioral identity can inform compatible experiences while keeping situated knowledge and relationships separate.

Human behavioral profiling is designed around informed, voluntary authorization, purpose-limited collection and controlled disclosure. Participants should be able to review, correct, export and withdraw authorization for their profiles. Behavioral attributes may remain sensitive personal data even without direct identifiers; data minimization, retention controls and protection against reidentification are part of the governance design.

### Behavioral data provenance and withdrawal

The proposed governance policy distinguishes individual profiles, source observations and reusable behavioral relationships. Withdrawal should revoke authorized access and stop further processing based on the withdrawn authorization, subject to applicable legal obligations. Profile and observation deletion should be supported under applicable retention requirements.

Retention of learned relationships depends on provenance, authorization, identifiability and applicable data-protection requirements. Deleting a profile does not automatically remove its influence from previously learned relationships. Provenance tracking, recomputation or unlearning may be needed. These are governance design objectives.

## Experiential Learning

*“You learn more about a person from an hour of play than you do in a year of conversation.”* (Attributed to Plato\*)

**AMP is designed to generate contextual behavioral data from signals inferred through decision-making.**

Interactive experiences expose participants to competing values, motivations, incentives and priorities. A decision to defend an ally may reflect loyalty, duty, compassion or strategic self-interest. Available alternatives, incentives, risks and relationships help distinguish these interpretations.

### Behavioral interpretation and reasoning

```mermaid
flowchart TD
 C[ARK context] --> R[Interpretation and reasoning]
 M[MYNDSET profile and policies] --> R
 R --> E[Dialogue and expression]
 R --> P[POE evaluation]
 P --> H[Host validation and execution]
```

ARK context and MYNDSET profile attributes and policies jointly inform interpretation and reasoning. Dialogue and expression can be generated from that reasoning; proposed actions are evaluated by POE and validated by the host before execution.

### Experiential learning

```mermaid
flowchart TD
 O[Authorized contextual observation] --> S[Signal inference]
 S --> P[Individual profile refinement]
 S --> A[Reusable attribute-level learning]
 P --> R[Subsequent interpretation and reasoning]
 A --> R
```

Authorized contextual observations feed signal inference, which can refine individual profiles and support research into reusable attribute-level relationships. Both forms of learning can inform subsequent interpretation and reasoning.

Human participants retain control of their choices. Autonomous participants may use behavioral projections to evaluate actions. Both can generate confirmed observations under distinct authorization and learning policies. Roleplay is not automatically evidence of durable personal identity.

\*The disputed attribution intentionally illustrates ARK's distinction between objective reality and subjective belief.

## Worked behavioral example

**Illustrative design example, not a captured runtime trace.**

A council proposes establishing a new settlement despite limited resources and uncertain trade routes. Both profiles receive the same available facts, actions and constraints.

| Profile excerpt (illustrative values) | Profile A | Profile B |
| --- | --- | --- |
| Openness (0–100) | 93 | 35 |
| Conscientiousness (0–100) | 78 | 92 |
| Primary archetype | Creator | Ruler |
| Example priorities | Autonomy, creation, discovery | Security, order, stability |
| Input interpretation | Opportunity to explore an unconventional solution | Risk to existing resources and stability |
| Output dialogue | What if we establish a smaller experimental settlement? | We should secure existing settlements before committing resources. |

The following weights are explicitly authored for this example to represent contrasting conditional preferences. They are not calculated from the displayed trait scores. Each weight is an independent preference value between 0 and 1; the weights do not form a probability distribution or need to sum to 1. These are projection excerpts, not complete contract payloads:

```json
{
  "profile_a": {
    "action_weights": {
      "experimental_settlement": 0.85,
      "investigate_locations": 0.65,
      "consolidate_settlements": 0.30
    }
  },
  "profile_b": {
    "action_weights": {
      "experimental_settlement": 0.25,
      "investigate_locations": 0.50,
      "consolidate_settlements": 0.90
    }
  }
}
```

Profile A favors proposing an experimental settlement; Profile B favors proposing consolidation. POE evaluates feasibility and consequences, and the host validates execution. The proposed actions here illustrate the authored preferences. Subsequent confirmed observations could provide evidence for refining the profiles or testing reusable behavioral hypotheses.

## Signal acquisition and adaptation

The disclosed learning logic weights an authored update by role relevance, decision freedom, informativeness and prior confidence. Numeric updates are bounded against the registered scale.

In the upstream bridge test, a synthetic courier's confirmed choice yields a bounded signal shift from 50 to 51. Redelivery of the same observation after restoring the identity is rejected. See the [actual assertions](../docs/evidence.md).

The pinned upstream test includes these assertions:

```ts
const updated=apply(identity); assert.equal(updated.profile.signals[0].value,51);
assert.throws(()=>apply(JSON.parse(JSON.stringify(updated))),/already consumed/);
```

The first assertion checks a synthetic update from 50 to 51; the second checks rejection of duplicate observation delivery after a JSON round trip. The coefficient is authored for the fixture; it is not an empirical personality finding.

## Capability status

| Capability | Status | Evidence or next milestone |
| --- | --- | --- |
| Structured behavioral profiles | Implemented upstream; historical CI | Versioned identity contract, typed signals and validation |
| Conditional decision policies | Fixture-tested historically | Policy projection tests and expected weights |
| Behavioral projections | Fixture-tested historically | Public bridge and gate inputs; historical policy tests |
| Bounded profile refinement and replay rejection | Fixture-tested historically | Synthetic 50 to 51 update and duplicate rejection |
| Gameplay signal acquisition | Earlier prototypes | Exploratory decision records, reasoning and scoring; current AMP integration not established |
| Reciprocal interpretation and expression | Design intent | Profile-conditioned semantic interpretation and generation evaluation |
| Cross-profile attribute learning | Research objective | Generalization across governed contextual observations |
| Privatized personalization | Design principle | Selective disclosure and privacy control verification |
| Empirical behavioral validity | Outstanding | Controlled validation and held-out evaluation |

Historical CI records were retrieved rather than independently rerun; raw bridge output was not retrieved. This preview does not claim empirical personality validity, a verified general trait-to-weight mapping, a captured end-to-end identity differentiation demonstration, or production readiness.

## Research and validation

**Research hypothesis:** Contextual decisions within interactive experiences can provide informative behavioral signals when interpreted alongside available knowledge, alternatives, incentives, motivations and consequences.

### Comparative evaluation

| Configuration | Inputs |
| --- | --- |
| Context only | Shared circumstances without behavioral identity |
| Prompt-only persona | Same profile attributes expressed as natural-language instructions |
| Structured MYNDSET | Structured profile and conditional policies |
| Integrated AMP | MYNDSET, ARK context and POE causal evaluation |
| Experientially refined AMP | Integrated AMP with profiles refined from prior observations |

Use matched scenarios, available actions, model versions and inference budgets where applicable. Compare both equal-budget performance and quality-cost tradeoffs.

| Evaluation | Proposed success criterion |
| --- | --- |
| Behavioral consistency and differentiation | Structured MYNDSET improves consistency across equivalent scenarios and distinguishes contrasting profiles relative to the prompt-only baseline. |
| Contextual sensitivity and semantic fidelity | Interpretations and dialogue remain identity-consistent while responding appropriately to changed circumstances, outperforming the prompt-only baseline on blinded assessments. |
| Causal coherence | Integrated AMP reduces invalid proposals and improves outcome reasoning relative to structured MYNDSET alone. |
| Experiential learning | Refined profiles improve held-out prediction or preference alignment relative to unchanged profiles, using confirmed observations and before/after values. |
| Efficiency and portability | Measure token cost, latency and quality across compatible experiences and models; identify a favorable quality-cost tradeoff and stable profile behavior. |
| Governance | Unauthorized disclosure, updates and replayed observations are rejected in targeted tests. |

Numerical acceptance thresholds, sample sizes and scoring rubrics will be set after pilot measurements and preregistered before formal evaluation. If structured profiles do not improve on prompt-only personas, that result informs the architecture and its development priorities.

A profile models tendencies; it is not a diagnosis or guarantee of behavior.

## Questions this document answers

### What is MYNDSET and how are profiles used?

MYNDSET is a behavioral intelligence architecture for contextual interpretation, reasoning, expression and experiential learning. A profile is structured, revisable behavioral identity that can inform both interpretation of incoming events and dialogue and generation of outgoing responses, narratives and decisions.

### What does MYNDSET do today?

The upstream implementation includes typed identity signals, profile validation, conditional policy projections and bounded learning logic. Historical tests cover policy weights, a synthetic 50-to-51 update and duplicate observation rejection. Earlier gameplay prototypes explore decision acquisition and scoring. The public preview supplies documentation and selected fixtures rather than an installable SDK.

### How is it different from a prompt-only persona?

MYNDSET represents identity as persistent structured data with explicit values, evidence, confidence and conditional policies. This enables task-specific projections, explicit profile modification and reuse across compatible reasoning systems. The proposed advantage is consistent, inspectable and portable identity, rather than a demonstrated superiority over prompt-only personas. The comparative evaluation includes both prompt-only and context-only baselines.

### How does MYNDSET learn, and does it learn about specific people?

Individual refinement updates an authorized profile using contextual observations. Reusable attribute-level learning investigates relationships between profile attributes, circumstances and behavior, such as how profiles with high Openness and a Creator archetype respond to novel opportunities. The reusable learning target is the attribute relationship, not a named individual. Both operations can inform subsequent interpretation and expression.

### What is Privatized Personalization?

It is the design principle of enabling individualized experiences through authorized behavioral attributes without requiring personal identifiers as reasoning inputs. Applications should receive only relevant attributes. Removing direct identifiers does not guarantee anonymity.

### Can profiles be used across applications, and does MYNDSET require an LLM?

The architecture is designed for profile portability across compatible applications, with situated knowledge, roles and authority kept separate. Structured profiles and conditional policies can inform traditional AI, probabilistic judgment, structured reasoning and generative models. An LLM is useful for semantic interpretation and expression but is not a requirement of the profile representation or authored policy projection.

### How does MYNDSET work with ARK and POE?

ARK supplies situated context, knowledge and relationships. MYNDSET supplies behavioral identity and preferences. POE evaluates possible outcomes and causal relationships. The host validates and confirms executable actions. A profile does not grant knowledge or authority.

### What are the commercial applications?

Intended applications include simulation games, autonomous characters, interactive storytelling, adaptive experiences, personalized AI interactions and behavioral research. Reusable behavioral identity can inform interpretation and expression across compatible products.

### Is MYNDSET validated?

Historical fixture tests support selected computational mechanisms. They do not establish empirical psychological accuracy, cross-experience generalization or superiority to prompt-only personas. The research and validation section defines the proposed comparative evaluation.

### Is MYNDSET open source?

This repository is a public technical preview containing documentation and selected fixtures. The full upstream implementation is private and proprietary; the preview does not distribute a public SDK or establish an open-source license for that implementation.

### How does MYNDSET handle consent, privacy and withdrawal?

The governance design calls for informed voluntary authorization, purpose-limited collection, selective disclosure, profile review and correction, portability and withdrawal. Withdrawal should revoke access and stop further processing under that authorization. Deletion of individual records and treatment of learned generalizations depend on provenance, applicable obligations and retention policy; deleting a profile does not automatically unlearn its contribution.

## Glossary

| Term | Definition |
| --- | --- |
| Profile | Structured representation of behavioral identity. |
| Signal | Evidence-associated behavioral attribute or inferred tendency. |
| Observation | Contextual record of an interaction, decision or confirmed outcome. |
| Conditional decision policy | Context-dependent representation of behavioral preferences. |
| Learning policy | Rules governing authorized evidence use and profile updates. |
| Projection | Task-specific representation of relevant behavioral attributes or preferences. |
| Interpretation | Evaluation of information through behavioral identity and situated context. |
| Expression | Identity-informed responses, dialogue or behavior. |
| Refinement | Evidence-informed modification of an individual profile. |
| Generalization | Learning reusable relationships between behavioral attributes and contextual behavior. |
| Privatized Personalization | Personalization through authorized behavioral attributes without requiring personal identifiers. |

## Technical integration and evidence

- [Technical audit](../docs/technical-audit.md): selected TypeScript learning logic, Rust integration excerpts and expected assertions.
- [Bridge request](../integrations/bridge-scene/request.json): preset action preference and observer context.
- [Evidence and provenance](../docs/evidence.md): pinned upstream revision and verification boundaries.
- [Capability status](../docs/capabilities.md): public evidence and historical CI.
- [Design Guide](../AMP-Design-Guide-v0.3-Preview.md): proposed identity, arbitration and learning architecture.

---

**evermoot | Rooted in Reality.**
