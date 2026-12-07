# ARK | Context

The Agentic Reality Kit builds projections from host-confirmed events. GAIA represents world facts and entities. MOIRAI represents social context and observer-specific beliefs. AION tracks simulation time, ordered events and links between confirmed memories.

<p align="center">
  <img src="../assets/branding/2FF19362-E81E-4CAB-B83B-45DF46699C86.png" alt="ARKAI: GAIA, MOIRAI and AION" width="100%">
</p>

## Design philosophy: first principles for AI

The name ARK evokes the Greek *archai* (ἀρχαί), meaning beginnings or first principles. Its three modules draw on Greek mythology as metaphors for the foundations of contextual intelligence: reality, social existence, and continuity through time.

### GAIA | The Living World

In Greek mythology, Gaia personifies the Earth and is a primordial source of life. GAIA applies that metaphor to the shared reality in which agents exist.

GAIA provides a typed ontology for agents, organizations, factions, subfactions, cultures, belief systems, institutions and resources, together with directed relationships such as membership, governance, affiliation and opposition. Designers supply world-specific entities, attributes and rules; GAIA supplies the structural vocabulary. Host-confirmed events establish authoritative changes. Referential integrity and hierarchy validation help maintain coherent world state.

The design philosophy is to separate the structure of reality from any individual observer's interpretation of it.

### MOIRAI | The Fates

The Moirai are the three Greek Fates: Clotho spins the thread of life, Lachesis measures or apportions it, and Atropos cuts it. Their interconnected threads provide a metaphor for characters whose lives are situated within a network of relationships, roles and circumstances. The metaphor does not imply predetermined decisions.

MOIRAI is ARK's agent-context boundary. It represents world-specific agent instances, assigned roles, directed relationships and observer-specific beliefs. A character can have a MYNDSET profile reference while retaining a distinct agent ID and social position. Host-authorized projections determine which relationships and beliefs are available to the observer.

#### MOIRAI character agents versus MYNDSET

| MOIRAI | MYNDSET |
| --- | --- |
| Who the character is within this world | How the character tends to think, decide and behave |
| Agent instance, roles and social relationships | Personality, values, motivations and decision policies |
| Subjective knowledge and situated social context | Behavioral preferences and evidence-based learning |
| World-specific context | Character profile that can be referenced across contexts |

For example, the same MYNDSET profile could inform a merchant in one simulation and a military officer in another. Each MOIRAI instance has its own role, relationships and available knowledge. Different circumstances can produce different decisions even when the underlying behavioral profile is identical. Conversely, two agents with similar roles and information can make different choices because their MYNDSET profiles differ.

MOIRAI does not duplicate the personality model or independently choose actions. It supplies situated context to MYNDSET and POE. The host remains authoritative over roles, relationships and confirmed events. The current projection requires caller authorization and explicit permitted relationship IDs; comprehensive access control and cross-module referential validation remain integration work.

### AION | Eternal Time

Aion is a Greek personification of enduring or cyclical time. AION applies this metaphor to the continuity of a simulated reality.

AION tracks simulation time, ordered host-confirmed events, generations and revisions, and explicit links between events. Its observer-memory projection exposes authorized event metadata learned by a particular observer as of a requested revision, along with links between visible events. Hidden payloads are not automatically disclosed.

The design philosophy is that what happened, when it happened, and when an actor learned about it are distinct. A character may learn about an earlier event much later, changing its available context without rewriting history. Event links preserve explicit historical relationships; they do not independently prove causation.

### The three modules together

GAIA establishes the world, MOIRAI situates characters within it, and AION preserves its temporal continuity. MYNDSET supplies Character and POE evaluates Causality using authorized context. These are foundational contracts and projections, not a claim of a complete persistent simulation runtime.

## Technical integration

Inspect `context` in the [bridge request](../integrations/bridge-scene/request.json): world, generation, revision, time and observer identify the snapshot. The two visible facts are the input to this decision. A different observer may know less or believe something different. The host must authorize the projection before giving it to an agent.

ARK can reconstruct state from a contiguous confirmed event stream retained by the host. Durable world storage and access control remain host integration responsibilities.
