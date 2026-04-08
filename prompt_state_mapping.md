# SARA Prompt → State Mapping Algorithm

This document defines how a chat-style request is transformed into the structured SARA state before the runtime loop starts.

## 1. Input contract

A user message is normalized into three layers:

1. **surface text**: the raw user utterance
2. **interaction context**: active session, recent turns, uploaded files, selected datasets
3. **execution hints**: UI mode, policy profile, debug preference, connector availability

The normalization output is:

```json
{
  "query": "semantic repair compressed state",
  "session_id": "tablet-demo-session",
  "ui_mode": "chat",
  "attachments": [],
  "dataset_refs": [],
  "debug": false
}
```

## 2. Intent parsing

The intent parser converts raw text into a bounded control intent.

```json
{
  "intent_type": "run_query",
  "entities": ["semantic", "repair", "compressed state"],
  "confidence": 0.91,
  "requires_retrieval": true,
  "requires_execution": true
}
```

The parser must prefer bounded action classes over open generation. Recommended intent classes are:

- `run_query`
- `repair_artifact`
- `ingest_dataset`
- `search_knowledge`
- `search_web`
- `admin_action`

## 3. Goal projection

The parsed intent is converted into `GoalState`.

```json
{
  "name": "chat_execution_goal",
  "payload": {
    "intent_type": "run_query",
    "entities": ["semantic", "repair", "compressed state"],
    "source": "desktop_chat"
  }
}
```

## 4. Constraint construction

The constraint builder injects product policy, user role, runtime limits, and connector restrictions.

```json
{
  "max_cost": 100.0,
  "risk_tolerance": 0.5,
  "allowed_actions": ["retrieve", "generate", "execute", "repair", "summarize"],
  "policy_flags": {
    "strict_policy": true,
    "web_disabled": false,
    "local_only": false
  }
}
```

## 5. Memory assembly

The memory assembler retrieves four kinds of knowledge before compression:

1. prior successful actions for the session
2. local dataset facts
3. indexed knowledge-store records
4. optional web search records

This produces `MemoryState` with bounded facts and priors.

## 6. Artifact bootstrap

If the session already contains an artifact, it is reused as the artifact seed. Otherwise the runtime starts without an artifact and the selected action creates one.

## 7. Compression input

The five structured channels passed into the compressor are:

- goal
- constraints
- memory
- observation summary
- failure summary

The compressor transforms them into the relational latent described in the paper. This is the only representation that should drive action selection.

## 8. Output formatting

After the step finishes, the formatter produces a chat-friendly response envelope.

```json
{
  "message": "Processed query successfully.",
  "artifact_regions": ["SELECT", "FROM", "WHERE FIXED_SEMANTIC"],
  "debug": {
    "selected_action": "generate_candidate",
    "estimated_cost": 12.0,
    "repair_applied": true
  }
}
```

The UI may suppress the `debug` block by default and show it only in advanced mode.
