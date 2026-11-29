# AMP | Technical preview

AMP is evermoot’s intelligence architecture for simulation games and interactive experiences. A host supplies the world, its rules and what each actor can know. AMP uses that context and the actor’s identity to explore what might happen next. The host decides what actually happens.

| System | Responsibility | Start here |
| --- | --- | --- |
| ARK | Context: what exists, what happened, and what this observer knows | [World and observer state](ark/README.md) |
| MYNDSET | Identity: how traits, motivations and conditional policies shape a character’s preferences | [Profile and learning](myndset/README.md) |
| POE | Narrative: how possible actions and reactions lead to different futures | [Planning and traces](poe/README.md) |
| MYNDGAMES | Integration: deliver a proposed action to the host and reconcile its receipt | [Host boundary](myndgames/README.md) |

**Read one real input.** In the [bridge request](integrations/bridge-scene/request.json), the observer knows a crossing is unsafe. The character favors warning the caravan. An authored rule describes what a warning could change; the goal is that the caravan be warned. Nothing in the request says the warning was delivered. A host-confirmed event establishes that fact.

**Scope.** This private edition contains system summaries, two original request fixtures, and an excerpt of a source assertion. The engine, private profiles and upstream Git history are excluded. [Evidence and source revision](docs/evidence.md) identifies what can be checked here and what requires a full build.
