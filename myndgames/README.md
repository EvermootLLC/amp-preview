# MYNDGAMES | Host integration

The host supplies relevant entities, visible facts, supported actions and rules. MYNDGAMES connects that application to AMP. The native adapter binds ARK context and a MYNDSET projection to POE reasoning; the gateway manages an intent through host validation and confirmation.

A recommendation is safe to discard. Once an intent has been submitted, a lost reply creates a different problem: the host may already have committed it. The gateway can restore its local checkpoint and query the host’s retained receipt. An unknown result remains unresolved. The host must deduplicate by intent ID and persist the receipt with the action.

The ecosystem also contains a reference LLM transport, Swift inference adapters, and Unity and Unreal scaffolding. These have different levels of maturity; this preview does not distribute production engine integrations.
