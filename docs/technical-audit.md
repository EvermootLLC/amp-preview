# Technical audit | Learning from a gameplay choice

A courier sees a report that a bridge is unsafe and warns a caravan. Follow the confirmed choice into a MYNDSET profile update. The Rust scene and TypeScript test are integration fixtures. The weighting excerpt comes from the learning engine. All excerpts are verbatim from `49510866aeff4b2ec2020366b0af77a9b2b25b2e`.

## MYNDSET | From observation to inference

- **Host evidence.** The recovered journal supplies the event ID, actor ID and confirmed action.
- **Fixture inputs.** The test sets the decision maker to human, seeds openness at 50, and supplies the courier role, alternatives, relevance, freedom, informativeness and action-to-signal rule.
- **MYNDSET inference.** Applying the rule to this observation yields a +1 change in openness. The resulting profile records 51.

```typescript
const receipt=JSON.parse(readFileSync(process.argv[2],"utf8"));
const registry=createSignalRegistry();
const profile=(kind:"human"|"agent")=>({
  schema_version:"0.3.0" as const,profile_id:"00000000-0000-4000-8000-000000000011",
  subject_id:receipt.actor_id,subject_type:kind,revision:1,
  signals:[{key:"personality.big_five.openness",value:50,explanation:"Synthetic self report",confidence:null,basis:"self_report" as const,
    method:null,updated_at:"2026-10-22T00:00:00Z"}]
});

const grant={authorized:true,approved:false,scope:"identity" as const};
const identity=setLearningPolicy(createIdentity(profile("human"),"human",registry),{enabled:true,mode:"automatic",scope:"identity"},{...grant,approved:true});
const observation:LearningInput={...receipt,source:"gameplay",roleplay:true,decision_maker:"human",role:{id:"courier",portrayal:"character",objectives:["deliver warning"],constraints:["follow route"],relevance:0.5,freedom:1},informativeness:1,
 context:{schema_version:"0.1.0",context_id:"bridge",scenario_id:"caravan",decision_point_id:"warn",actor_id:receipt.actor_id,captured_at:"2026-10-22T00:00:00Z",available_actions:[{action_id:"warn",description:"Warn the caravan"},{action_id:"continue",description:"Continue"}],observations:[]}};
const rules=[{id:"fixture",version:"1",action:"warn",target_signal:"personality.big_five.openness",update:{kind:"delta" as const,delta:2},explanation:"Authored test coefficient"}];
```

[myndset/tests/bridge-scene.ts · lines 6–19](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/tests/bridge-scene.ts#L6-L19)

The engine matches rules to the chosen action and context, then bounds a numeric update using the registered scale. An unknown starting value skips this delta update.

```typescript
  const matched=rules.filter(rule=>rule.action===input.chosen_action
    && (rule.source===undefined || rule.source===input.source)
    && (rule.roleplay===undefined || rule.roleplay===input.roleplay)
```

[myndset/src/learning/engine.ts · lines 90–92](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/src/learning/engine.ts#L90-L92)

```typescript
    const current=identity.profile.signals.find(s=>s.key===rule.target_signal);
    // Confidence is retained, not estimated. This damping is an authored engineering heuristic.
    const weight=r.relevance*r.freedom*input.informativeness*(1-0.75*(current?.confidence ?? 0));
    let value: IdentitySignal["value"];
    if (rule.update.kind==="delta") {
      const scale=def.scale;
      if (!scale || !Number.isFinite(scale.minimum) || !Number.isFinite(scale.maximum) || scale.maximum<=scale.minimum
          || !Number.isFinite(rule.update.delta)) throw new Error("Delta requires a bounded registered numeric scale");
      // Unknown is not zero. Initial estimates require a separately authorized baseline.
      if (typeof current?.value!=="number") continue;
      const cap=(scale.maximum-scale.minimum)*0.02;
      const delta=Math.max(-cap,Math.min(cap,rule.update.delta))*weight;
      value=Math.max(scale.minimum,Math.min(scale.maximum,current.value+delta));
```

[myndset/src/learning/engine.ts · lines 102–114](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/src/learning/engine.ts#L102-L114)

Here, +2 is an authored test coefficient. Role relevance of 0.5, full choice freedom, full informativeness and null prior confidence yield a +1 change. The fixture checks both the resulting value and duplicate rejection after serialization. This illustrates the inference mechanism. Empirical support for mapping a warning to openness requires separate evidence.

```typescript
const factory={newId:()=>crypto.randomUUID(),now:()=>"2026-10-23T00:00:00Z"};
const apply=(i:typeof identity)=>applyLearning(i,proposeLearning(i,observation,rules,registry),grant,registry,factory).identity;
const updated=apply(identity); assert.equal(updated.profile.signals[0].value,51);
assert.throws(()=>apply(JSON.parse(JSON.stringify(updated))),/already consumed/);
```

[myndset/tests/bridge-scene.ts · lines 20–23](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/myndset/tests/bridge-scene.ts#L20-L23)

## ARK | Who saw the report?

The inspection records a reported belief for the witness. The recovery assertions check the two observers independently.

```rust
 let event=EngineEvent{world_id:world,generation:0,event_id:Uuid::from_u128(4),engine_revision:1,event_type:"bridge.inspected".into(),event_schema_version:1,sim_time_us:10,actor_id:Some(witness),causation_id:None,payload:json!({"belief_observations":[Belief{knowledge_id:Uuid::from_u128(5),agent_id:witness,subject_id:world,predicate:"unsafe".into(),object:json!(true),epistemic_status:EpistemicStatus::Reported,confidence:1.,learned_at_us:10,source_event_id:None}]})};
 fs::write(dir.join("event"),serde_json::to_vec(&event).unwrap()).unwrap(); ark.apply_confirmed_event(event).unwrap();
```

[integrations/bridge-scene/src/main.rs · lines 30–31](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L30-L31)

```rust
 let mut restored=new_world(); restored.apply_confirmed_event(serde_json::from_slice(&fs::read(dir.join("event")).unwrap()).unwrap()).unwrap();
 assert_eq!(restored.moirai_context_for(witness,&Default::default()).unwrap().beliefs.len(),1);
 assert!(restored.moirai_context_for(other,&Default::default()).unwrap().beliefs.is_empty());
```

[integrations/bridge-scene/src/main.rs · lines 45–47](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L45-L47)

## POE | What action did the request support?

The scene binds the witness view to the [public request fixture](../integrations/bridge-scene/request.json), obtains a warning recommendation and saves the trace. Recovery checks replay equality.

```rust
 let mut q:Value=serde_json::from_str(include_str!("../request.json")).unwrap();
 let view=ark.moirai_context_for(witness,&Default::default()).unwrap();
 q["context"]["facts"]["unsafe"]=view.beliefs[0].object.clone();
 q["context"]["scope"]=json!({"world_id":world,"generation":0,"revision":ark.revision,"sim_time_us":10,"observer_id":witness,"snapshot_id":"bridge:witness:1"});
 q["identity"]["projection"]["world_id"]=json!(world); q["identity"]["projection"]["subject_id"]=json!(witness);
 let req:ReasoningRequest=serde_json::from_value(q).unwrap();
 let trace=reason(&req).unwrap(); assert_eq!(trace.recommended_action_id.as_deref(),Some("warn"));
 fs::write(dir.join("trace"),serde_json::to_vec(&trace).unwrap()).unwrap();
```

[integrations/bridge-scene/src/main.rs · lines 32–39](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L32-L39)

```rust
 let saved:DecisionTrace=serde_json::from_slice(&fs::read(dir.join("trace")).unwrap()).unwrap();
 assert_eq!(serde_json::to_value(replay(&saved).unwrap()).unwrap(),serde_json::to_value(saved).unwrap());
```

[integrations/bridge-scene/src/main.rs · lines 48–49](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L48-L49)

## MYNDGAMES | Which action actually happened?

POE recommends `warn` using a request with a preset warning weight. The fixture independently submits `warn` as the host intent. The recommendation and confirmed choice agree in this scene. A subsequent decision using the updated profile is outside this test.

```rust
 gateway.submit(ActionIntent{intent_id:"bridge-choice".into(),session_id:"caravan".into(),actor:EntityRef{system:"ark".into(),kind:"agent".into(),id:witness.to_string()},action_id:"warn".into(),expected_revision:1,parameters:json!({})}).unwrap();
```

[integrations/bridge-scene/src/main.rs · line 42](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L42)

The fixture host persists its receipt and simulates a lost reply. Recovery reconciles the intent, reads the journal and emits the event ID, chosen action and actor ID consumed by the TypeScript fixture.

```rust
 fn execute(&mut self,i:&ActionIntent,r:u64)->Result<ConfirmedOutcome,HostFailure>{
    let result=ConfirmedOutcome{intent_id:i.intent_id.clone(),action_id:i.action_id.clone(),event_id:Uuid::from_u128(40).to_string(),engine_revision:r+1,changes:json!({"warned":true}),confirmed_by:"host".into()};
    // Fixture receipt also serves as the committed effect. A second execution fails the test.
    use std::io::Write;
    let mut f=fs::OpenOptions::new().write(true).create_new(true).open(&self.0).unwrap();
    f.write_all(&serde_json::to_vec(&result).unwrap()).unwrap(); f.sync_all().unwrap();
    Err(HostFailure::Uncertain("reply lost".into()))
 }
 fn lookup(&mut self,_:&ActionIntent)->Result<HostReceipt,String>{
    Ok(HostReceipt::Committed(serde_json::from_slice(&fs::read(&self.0).unwrap()).unwrap()))
 }
```

[integrations/bridge-scene/src/main.rs · lines 13–23](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L13-L23)

```rust
 let mut recovered=open(); recovered.reconcile("bridge-choice").unwrap(); assert_eq!(recovered.journal().len(),1);
 let row=&recovered.journal()[0];
 let warning=EngineEvent{world_id:world,generation:0,event_id:Uuid::parse_str(&row.event_id).unwrap(),engine_revision:row.world_revision,event_type:"caravan.warned".into(),event_schema_version:1,sim_time_us:11,actor_id:Some(witness),causation_id:None,payload:json!({"objective_fact_changes":[{"subject_id":world,"predicate":"warned","value":row.changes["warned"]}]})};
 restored.apply_confirmed_event(warning.clone()).unwrap(); restored.apply_confirmed_event(warning).unwrap();
 assert_eq!(restored.revision,2); assert_eq!(restored.export_world_context_v01().facts.len(),1);
 println!("{}",json!({"observation_id":row.event_id,"chosen_action":row.action_id,"actor_id":row.actor_id}));
```

[integrations/bridge-scene/src/main.rs · lines 50–55](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/integrations/bridge-scene/src/main.rs#L50-L55)

## Verification scope

Source inspection verifies the excerpts and expected assertions. This audit did not execute the private workflow. With upstream access, rerun the [pinned cross-language workflow](https://github.com/KrispyJones/evermoot-ecosystem/blob/49510866aeff4b2ec2020366b0af77a9b2b25b2e/.github/workflows/bridge-scene.yml) to check execution. Recovery exercises one pending intent and one stored receipt. The fixture host reads that receipt regardless of the requested intent ID. Matching receipts across multiple pending intents requires a separate test. The single-choice fixture covers one role and one authored rule. It supplies no population-level calibration or multi-writer concurrency evidence.
