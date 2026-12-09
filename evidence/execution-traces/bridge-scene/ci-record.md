# Bridge scene | Historical CI execution record

**Evidence classification:** historical CI pass and selected measured checkpoint results; not a raw decision trace or independent reproduction.

Upstream revision: `49510866aeff4b2ec2020366b0af77a9b2b25b2e` (workflow search filtered by this head SHA). Run [47006060618](https://github.com/KrispyJones/evermoot-ecosystem/actions/runs/47006060618), job [143911386957](https://github.com/KrispyJones/evermoot-ecosystem/actions/runs/47006060618/job/143911386957), December 3, 2026 UTC. Upstream links may require authorization.

The job and both relevant steps reported success. The workflow executes the Rust bridge fixture, redirects the observation to a temporary file, then runs the TypeScript learning assertions against that file. It separately runs the ignored release-mode campaign checkpoint test.

## Bridge assertions

The [public technical audit](../../../docs/technical-audit.md) describes the expected assertions: observer-specific belief isolation, warning recommendation, replay equality, receipt recovery, deduplicated event application, bounded signal update from 50 to 51, and duplicate learning rejection. Successful CI supports execution of the fixture; the retrieved logs do not contain the actual serialized decision trace, receipt, observation or identity profile. The host intent is independently authored, so this is not proof of autonomous recommendation execution.

## Recorded checkpoint measurements

| Metric | Logged value |
| --- | ---: |
| Actions | 1000 |
| Bytes | 502037 |
| Last action | 524.551588 ms |
| Reopen | 278.025189 ms |
| Test duration | 261.44 s |
| Tests passed / failed | 1 / 0 |

These values are from the campaign checkpoint test log. The bytes field is reported as logged; it is not a memory footprint measurement. Last-action duration is not general agent decision latency. Hardware details, repeated trials, percentile distributions and inference costs were not established by this review.

## Reproduction with authorized upstream access

Check out the pinned revision, use Node 22 and the Rust toolchain, install the MYNDSET lockfile dependencies, and run the [pinned workflow](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/.github/workflows/bridge-scene.yml). Its relevant commands are:

```sh
npm ci --prefix myndset
dir=$(mktemp -d)
cargo run --quiet --manifest-path integrations/bridge-scene/Cargo.toml -- "$dir" > "$dir/observation.json"
(cd myndset && node --import tsx tests/bridge-scene.ts "$dir/observation.json")
(cd myndgames && cargo test --release -p myndgames-gateway campaign_checkpoint_cost -- --ignored --nocapture)
```

This publication did not execute these commands. Preserve and sanitize the generated trace and receipt before public release. See the [capture contract](../capture-contract.md).
