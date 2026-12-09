# Evidence and provenance

Based on ecosystem revision `49510866aeff4b2ec2020366b0af77a9b2b25b2e`. The two JSON files retain their upstream paths and contents. The system guides are condensed editorial summaries. Source links below require upstream access.

| Material | What a reviewer can check |
| --- | --- |
| [Bridge request](../integrations/bridge-scene/request.json) | Scope, identity projection, rules, objectives and search budget in one actual input |
| [Gate request](../poe/fixtures/goal-directed.v0.1.0.json) | Preconditions and effects of a three-step plan, with the same request structure |
| [Upstream scene recovery guide](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/docs/SCENE-RECOVERY.md) | Persistence responsibilities across the four modules |
| [Upstream bridge workflow](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/.github/workflows/bridge-scene.yml) | How the Rust scene feeds a recovered observation into the TypeScript learning check |
| [Upstream POE capability map](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/poe/docs/GOAL-DIRECTED-INTELLIGENCE-V0.1.md) | Search bounds, generator restrictions, replay and evaluation |
| [Upstream identity contract](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/docs/identity-contract-v0.3.md) | Typed signals, evidence basis and confidence |

Excerpt from [the upstream bridge test](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/tests/bridge-scene.ts):

```ts
const updated=apply(identity); assert.equal(updated.profile.signals[0].value,51);
assert.throws(()=>apply(JSON.parse(JSON.stringify(updated))),/already consumed/);
```

The first assertion checks the bounded identity update. The second checks duplicate delivery after a JSON round trip. This excerpt depends on the upstream test setup.

To inspect the bridge input locally, run `python3 -m json.tool integrations/bridge-scene/request.json` from the preview root. This checks JSON syntax only. Runtime behavior, performance and test pass status must be evaluated against a build of the pinned ecosystem revision.

## Historical CI update

Subsequent review retrieved successful upstream workflow records and selected checkpoint measurements associated with the pinned revision. See [historical CI records](../evidence/) and [capability status](capabilities.md). The raw bridge trace was not retrieved and the workflow was not independently rerun for this publication.
