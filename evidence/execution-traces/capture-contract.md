# Execution trace capture contract (proposed)

Publish actual serialized artifacts from an authorized run, with redaction documented. Do not synthesize missing values.

| Field | Required evidence |
| --- | --- |
| Provenance | Source commit, build configuration, runtime versions, scenario and seed |
| Context | Observer ID (synthetic), world revision, authorized facts and available mechanics |
| Identity | Synthetic profile revision and resulting action weights |
| Evaluation | Candidate IDs, exclusions, scores, search bounds and assumptions |
| Decision | Selected recommendation and trace ID |
| Execution | Submitted intent, host receipt and actual confirmed effects |
| Learning | Observation ID, before/after signal and policy authorization, if applicable |
| Performance | Separate projection, reasoning and host latency; model calls, tokens and cost if measured |
| Integrity | Replay result, duplicate handling and invariant checks |

Record absent or redacted fields as such. A recommendation and an independently authored intent must remain distinct. Never expose credentials, real personal identity profiles or private source code. Retain raw artifacts privately with hashes where available. A public trace should include a manifest and reproduction instructions; do not claim reproduction until an independent run succeeds.
