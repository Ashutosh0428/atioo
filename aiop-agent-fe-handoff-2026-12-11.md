# Agent mode: backend changes the portal can use (AIO-14875)

Everything below is additive. Nothing existing changes shape, and every behaviour sits behind a backend switch that is off until we turn it on, so the portal works unchanged today.

## 1. History after a session switch (switch `messages.earlySave`)

**Today:** if the user switches sessions while the agent is still answering and comes back before it finishes, that turn is missing. The backend saved a turn only when it ended.

**Backend now:** the question is saved when the turn starts. `GET .../sessions/{id}/messages` returns one new field:

```json
{ "messages": [ ... ], "running_turn_id": 1234 }
```

- `running_turn_id`: the turn the agent is still answering, or `null`.
- That turn's question is already in `messages` (same `turn_id`). Its answer rows arrive when the turn ends.

**Portal asks:**
1. When `running_turn_id` is not null, show "Agent is still working…" under that turn, and reload `/messages` every 3–5 s until it is `null`.
2. On a session switch, don't wipe a running turn without a way back. Either keep stream state per session, or rely on point 1.
3. `stopStreaming` in `Agent/Middle/ChatLayout.vue` is an empty function: call `useAgentStream().stop()`.
4. `useAgentStream.stream()` aborts the previous stream, including one from another session. Abort only the same session's stream.

## 2. Tool steps instead of errors (always on)

`tool_call` and `tool_result` events get optional fields:

```json
{ "type": "tool_result", "tool_name": "kb_search", "content": "", "tool_call_id": "run-…", "status": "failed", "label": "Knowledge base search did not work, trying another way" }
```

- `status`: `"ok"` or `"failed"`. On `"failed"`, show `label` as a normal step (grey or amber, not red). The agent keeps working and the turn is **not** over.
- `tool_call_id` pairs a `tool_call` with its `tool_result`, which matters when the same tool runs twice in a row.
- Before this, a failed tool sent no result at all, so the step looked stuck.

## 3. One clear error when a turn really fails

`error` events get `retryable: true|false`. With the backend switch `agent.friendlyErrors` on, `content`/`message` is plain language with no technical text. Gateway-side errors (pod unreachable, timeout) are now always followed by `done`.

- Show the message, plus a "Try again" button when `retryable` is true.

## 4. Busy answers (switches `gateway.maxActivePods`, `agent.rejectConcurrentTurns`)

| HTTP | Body `code` | When | Portal |
|---|---|---|---|
| 503 + `Retry-After: 60` | `AGENT_BUSY` | all agent slots are in use | "All agents are busy, please try again in a minute." |
| 409 | `SESSION_BUSY` | a second message while this chat is still answering | "Still answering your previous message." |

`useAgentStream.ts` does not check `response.ok` today, so a non-200 shows as an empty turn. Check `response.ok` first; on a non-200 read the JSON body (`{status, error, message, code?, detail?}`) and show `message`.

## 5. Memory across chats (switch `memory.enabled`)

The agent can remember things about a user across chats (preferences, corrections, their systems), like Claude's memory. While it works, saving shows up as a normal tool step: `tool_call` / `tool_result` with `tool_name: "memory"`.

Two new endpoints for a "What the assistant remembers" panel in settings. Both need the portal token.

| Call | Returns |
|---|---|
| `GET /v1/services/{service_key}/users/{user_id}/memory` | `{ "files": [ { "path": "/memories/preferences.md", "content": "..." } ] }` |
| `DELETE /v1/services/{service_key}/users/{user_id}/memory` | `{ "deleted": 1 }`: forgets everything about that user |

**Portal asks:**
1. Show the tool step with the label "Updated memory" (or "Gedächtnis aktualisiert") instead of the raw tool name.
2. Add a settings panel that lists the files and has a "Forget everything" button calling DELETE. Users should be able to see and erase what is kept about them.
3. **Security:** the portal server must take `user_id` from the logged-in user, never from the browser request. The gateway trusts the portal token, so a forwarded id would let one user read or erase another user's memory.

## 6. Unchanged

All event types, existing fields and endpoints stay the same.
