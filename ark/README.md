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
