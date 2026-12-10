# MYNDSET | Character

**Behavioral intelligence for contextual interpretation, reasoning, expression and experiential learning.**

MYNDSET models and evolves behavioral identity through structured profiles that inform how human and autonomous participants interpret information, evaluate circumstances, express themselves and make decisions.

Within AMP, [ARK](../ark/) (Agentic Reality Kit) supplies situated context, knowledge and relationships; MYNDSET supplies behavioral identity; and [POE](../poe/) (Predictive Outcome Engine) evaluates possible outcomes and causal relationships.

*Pre-seed technical preview: the capability status table distinguishes upstream implementation, historical test evidence and development objectives.*

Behavioral identity is separate from personal identifiers and world-specific agent instances. A profile can inform different roles without making their knowledge, relationships or authority interchangeable.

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

The v0.3 profile records one entry per signal key: typed value, explanation, basis, confidence, method and update time. A Big Five value of zero is a low score; null means unknown. Evidence and confidence remain separate from the explanation.

## Conditional decision policies

A situated participant receives authorized ARK context. MYNDSET supplies a behavioral projection for POE to evaluate alongside objectives, available actions, rules and constraints.

The same identity can favor different actions as circumstances change; different identities can favor different actions in the same circumstances. A profile does not grant knowledge or authority. Action weights express preferences, not probabilities of success.

The public [bridge request](../integrations/bridge-scene/request.json) contains an actual projection excerpt:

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

MYNDSET provides a reciprocal interpretation source for events, dialogue, decisions and interactions.

| Direction | Utility |
| --- | --- |
| Inputs | Interpret events, dialogue, intentions and circumstances through behavioral identity and authorized context. |
| Outputs | Inform dialogue, reasoning, decisions, narrative, communication style and adaptive experiences. |
| Feedback | Use authorized observations to refine profile values and evaluate behavioral hypotheses. |

Generative models can use relevant identity attributes to express a participant's perspective, interpret requests and propose contextually appropriate responses. Generated dialogue alone does not establish a trait or change identity.

## Profile-Centric Learning

The reusable learning objective focuses on relationships between profile attributes, contextual circumstances and observed behavior rather than named individuals.

For example, evidence may inform a hypothesis about how profiles characterized by high Openness and a Creator archetype respond to novel opportunities. Such relationships can inform subsequent input interpretation and output generation for compatible profiles.

| Learning operation | Purpose |
| --- | --- |
| Individual profile refinement | Update an authorized profile from relevant contextual evidence. |
| Reusable attribute-level learning | Investigate generalizable relationships across appropriately governed observations. |

Neither operation requires personal identifiers as reasoning inputs. Behavioral relationships are contextual hypotheses rather than deterministic rules.

## Privatized Personalization

MYNDSET is designed to enable personalized experiences through authorized behavioral profiles without requiring applications to know the personal identity of participants.

Applications should receive only relevant profile attributes, with access, modification and disclosure governed by applicable permissions. Portable behavioral identity can inform compatible experiences while keeping situated knowledge and relationships separate.

Human behavioral profiling is designed around informed, voluntary authorization, purpose-limited collection and controlled disclosure. Participants should be able to review, correct, export and withdraw authorization for their profiles. Behavioral attributes may remain sensitive personal data even without direct identifiers; data minimization, retention controls and protection against reidentification are part of the governance design.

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

### Experiential learning

```mermaid
flowchart TD
 O[Authorized contextual observation] --> S[Signal inference]
 S --> P[Individual profile refinement]
 S --> A[Reusable attribute-level learning]
 P --> R[Subsequent interpretation and reasoning]
 A --> R
```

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

The coefficient is authored for the fixture; it is not an empirical personality finding.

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

Historical CI records were retrieved rather than independently rerun; raw bridge output was not retrieved.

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

## Technical integration and evidence

- [Technical audit](../docs/technical-audit.md): selected TypeScript learning logic, Rust integration excerpts and expected assertions.
- [Bridge request](../integrations/bridge-scene/request.json): preset action preference and observer context.
- [Evidence and provenance](../docs/evidence.md): pinned upstream revision and verification boundaries.
- [Capability status](../docs/capabilities.md): public evidence and historical CI.
- [Design Guide](../AMP-Design-Guide-v0.3-Preview.md): proposed identity, arbitration and learning architecture.

---

**evermoot | Rooted in Reality.**
