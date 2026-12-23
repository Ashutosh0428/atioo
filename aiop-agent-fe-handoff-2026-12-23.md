# Agent mode: log analysis tool, and eight changes for the Agent page

Follow-up to the message of 11 December (`aiop-agent-fe-handoff-2026-12-11.md`, AIO-14875). That message still stands, with one correction: its point 1.3 (stop button) is not enough, see point 8 here.

New in the backend: the tool `analyze_log`. It reads a whole log file in one call and draws a timeline chart. It comes with the next agent release and is then on in every environment (gateway setting `AIOP_AGENT__EXTRA_TOOLS`).

**Can we release it before the portal changes? Yes.** The portal rejects no event and no history row because of it:

- The portal server passes the live stream on unchanged (`server/src/utils/sseClientUtil.ts:6-11`), and the page falls back to the raw tool name.
- The `enum` with the tool names in the history schema (`server/src/routes/sseAgent/swaggerDefinition.ts:44,76`) does not filter. Fastify only drops fields that are not declared.

Until the portal changes, the user sees a step called `analyze_log` without an icon, the status "Agent is analyze_log…", and the chart as a file card to download.

Points 1 to 7 are in order of value; point 8 was added last and matters as much as 1 and 2. They do not depend on each other, except that 1 needs 2. Line numbers are from our copy of the portal (`AIO-14458-agent-mode`) and can differ a little in yours. `Agent/…` stands for `client/src/vue/components/modules/Agent/…`.

## 1. Show pictures in the answer

**Today:** every file of the agent is a small card with a download button, pictures too (`Agent/Middle/AgentArtifacts.vue:56-77`). The user must download the chart to see it.

**Backend now:** the chart arrives as a normal `artifact` event, right after the tool's `tool_result`:

```json
{ "type": "artifact", "name": "order-service-timeline-fc56.png", "url": "/v1/services/{service_key}/sessions/{session_id}/artifacts/order-service-timeline-fc56.png", "content_type": "image/png", "path": "charts/order-service-timeline-fc56.png", "title": "Log timeline: order-service.log" }
```

`path` and `title` are new, and only this tool sends them. `path` is for the backend, please ignore it. `title` is a ready caption, in English or German ("Logverlauf: …").

**Portal asks:**

1. New file `Agent/Middle/AgentArtifactImage.vue`:

```vue
<script lang="ts" setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';
import AgentService from '@services/http/AgentService';

const props = defineProps<{ sessionId: number; fileName: string }>();

const src = ref('');
const controller = new AbortController();

// Not a plain <img src="...">: the download route needs the Authorization header.
onMounted(async () => {
  try {
    const { data } = await AgentService.downloadArtifactFile(props.sessionId, props.fileName, {
      signal: controller.signal,
    });
    src.value = URL.createObjectURL(data as unknown as Blob);
  } catch {
    // No picture then. The file card below still offers the download.
  }
});

onBeforeUnmount(() => {
  controller.abort();
  URL.revokeObjectURL(src.value);
});
</script>

<template>
  <img v-if="src" class="artifact-image" :src="src" :alt="fileName" />
</template>

<style scoped lang="scss">
.artifact-image {
  align-self: flex-start;
  max-width: min(100%, 900px);
  border-radius: 12px;
}
</style>
```

2. `Agent/Middle/AgentArtifacts.vue`: the pictures go above the file cards. The cards stay as they are.

```diff
+import AgentArtifactImage from './AgentArtifactImage.vue';
 ...
   sessionId?: number;
+  /** Also show pictures, not only their file cards. Set in the answer, not in the side panel. */
+  preview?: boolean;
 }>();
 ...
+const pictureSessionId = computed(() => props.sessionId ?? currentSession.value?.id);
+const pictures = computed(() =>
+  props.preview ? props.artifacts.filter((name) => /\.(png|jpe?g|gif|webp)$/i.test(name)) : [],
+);
 ...
   <div class="artifact d-flex gap-12 flex-col">
+    <template v-if="pictureSessionId">
+      <AgentArtifactImage
+        v-for="(fileName, i) in pictures"
+        :key="i"
+        :session-id="pictureSessionId"
+        :file-name="fileName"
+      />
+    </template>
 ...
 .artifact {
-  max-width: 260px;
-
   .artifact-file-card {
+    max-width: 260px;
```

3. `Agent/Middle/AgentSseResponse.vue:166`:

```diff
-        <AgentArtifacts :artifacts="accumulatedArtifacts" />
+        <AgentArtifacts :artifacts="accumulatedArtifacts" preview />
```

We decide by the file ending and not by `content_type`, because a reloaded chat keeps only name and URL (`Agent/utils.ts:173-186`). Pictures from `blob:` are already allowed (`server/src/plugins/headers.ts:20`).

If you want `title` as a caption: add it to `SseChatResponse` and `AgentArtifact` (`shared/Types/SseTypes.ts:208-231`, `:270-274`), pass it on in `Agent/utils.ts:173-186`, and add `title: { type: 'string' }` to `artifact` in the history schema (`swaggerDefinition.ts:92-96`). Without the schema line the caption is gone after a reload.

**Test:** this works with today's agent. Ask the agent: "Draw a bar chart of 3, 5 and 8 and publish it as PNG." The picture is in the answer, the download button still works, both are there after a reload, and the side panel still shows only the card.

## 2. Wrong session type on the Agent page (please check first)

This is in our copy of the portal. If it is already fixed in your branch, skip it.

**Today:** the session store keeps one current chat per type (`client/src/vue/stores/useSessionStore.ts:23-27`). The Agent page uses `PI_AGENT` (`client/src/vue/views/Agent/index.vue:26-28`, `Agent/Middle/Middle.vue:33-35`, `Agent/Left/LeftSide.vue:29-30`), but the message box and the file cards ask for `SERVICE_CHAT`. In an agent chat opened from the sidebar:

- Sending a message creates a new Service Chat session and opens that one (`Agent/Middle/ChatLayout.vue:96-110`). The Agent page does not find it in its list and goes to the home page (`client/src/vue/views/Agent/index.vue:46-54`).
- The download button in an answer does nothing, without a message (`Agent/Middle/AgentArtifacts.vue:30-34`).

**Portal asks:** use `FEATURE_TYPES.PI_AGENT` in these three places:

- `Agent/Middle/ChatLayout.vue:61`
- `Agent/Middle/ChatLayout.vue:100`
- `Agent/Middle/AgentArtifacts.vue:28`

**Test:** open an existing agent chat from the sidebar and send a message. The chat id in the address stays the same. Then download a file from an older answer.

## 3. Log files with the names they really have

**Today:** the portal checks only the last part of the file name (`server/src/preHandlers/fileValidationPreHandler.ts:22-30`). Many real logs are called `app.log.1`, `syslog` or `app.log.2.gz`. They get a 400, and the user reads only "File upload failed. Please try again."

**Backend now:** from the next release on, the gateway accepts them.

| Accepted | Refused |
|---|---|
| `catalina.out`, `app.err`, `syslog`, `messages` | `x.exe`, `x.sh` |
| `app.log.1`, `messages-20261201`, `app.log.2026-12-01`, `app.log.old` | `x.php.1`, `lib.so.1` |
| `app.log.gz`, `app.log.2.gz`, `syslog.2.gz` | `evil.exe.gz`, `bundle.tar.gz`, `logs.zip` |

Until then it refuses them as before, and the user sees the same message as today. So you can release this before or after us.

**Portal asks:**

1. `shared/Types/SseTypes.ts`, after `ACCEPTED_FILE_EXTENSION`:

```ts
/** Names real log files have: app.log.1, catalina.out, syslog-20261201, app.log.2.gz. Same rule as the agent gateway. */
export const LOG_FILE_NAME =
  /^(?:[\p{L}\p{N}_ .()-]+\.(?:log|out|err|txt|json|jsonl)|[\p{L}\p{N}_ ()-]*[\p{L}\p{N}_)])(?:[.-][0-9](?:[0-9._t-]{0,30}[0-9])?|\.old)?(?:\.gz)?$/iu;
```

2. `server/src/preHandlers/fileValidationPreHandler.ts:24-26` (and import `LOG_FILE_NAME`):

```diff
-  const hasInvalidFile = files.some((file) => {
-    return !allowedExtensions.has(extname(file.filename).toLowerCase());
-  });
+  const hasInvalidFile = files.some(
+    ({ filename }) =>
+      !allowedExtensions.has(extname(filename).toLowerCase()) && !LOG_FILE_NAME.test(filename),
+  );
```

Please do not add `.gz` to the enum instead: that would also let `bundle.tar.gz` through, which the gateway refuses.

3. Add `EML = '.eml'` and `MSG = '.msg'` to `ACCEPTED_FILE_EXTENSION` (`SseTypes.ts:3-29`). The gateway already accepts Outlook mails today, only the portal refuses them.
4. Optional: tell the user the reason. The server sends it (`{ "error": "Some files are not supported" }`), but `Agent/Middle/ChatLayout.vue:128,192` and `Agent/store/AgentStore.ts:101` do not show it. A translated text exists: `error.file.type` in `client/src/i18n/globalLocales.json:28,61`.

**Test:** upload one file from each row of the table. The size limit stays 50 MB.

## 4. Text in angle brackets disappears from answers

**Today:** the answer is rendered with `html: true` (`client/src/utils/StreamingFormatUtils.ts:12`) and put into the page with `v-html` (`Agent/Middle/AgentSseResponse.vue:153-158`). Outside of code formatting this means:

- `List<String>` is shown as `List`, and `Payment <n> failed` as `Payment  failed`. The new log tool avoids angle brackets for this reason, but log lines, code and documents are full of them.
- HTML inside a quoted log line or document becomes part of the page. The content policy blocks scripts (`server/src/plugins/headers.ts:14-15`), but such a line can still place its own heading, link or overlay in the answer.
- While a code block is being written, the user sees `<span class="sse-typing-cursor"></span>` in it (`Agent/Middle/AgentSseResponse.vue:61-64`).

**Portal asks:**

1. `client/src/utils/StreamingFormatUtils.ts`: a new option. The other pages keep today's behaviour.

```diff
-  { isStreaming = false }: { isStreaming?: boolean } = {},
+  { isStreaming = false, allowHtml = true }: { isStreaming?: boolean; allowHtml?: boolean } = {},
 ...
-    html: true,
+    html: allowHtml,
 ...
+  if (!allowHtml) {
+    // Models write <br> in table cells: the one tag that stays.
+    markdownObject.renderer.rules.text = (tokens, idx) =>
+      markdownObject.utils.escapeHtml(tokens[idx].content).replace(/&lt;br\s*\/?&gt;/gi, '<br>');
+  }
+
   const defaultRender =
 ...
       case 'mermaid':
-        return renderMermaid(code);
+        return renderMermaid(markdownObject.utils.escapeHtml(code));
```

The Mermaid line applies to all pages. Diagrams stay the same, because the browser turns the text back before it is drawn.

2. `Agent/Middle/AgentSseResponse.vue:57-67`:

```ts
// Marks the place of the typing cursor in the text. No answer contains this character.
const CURSOR = '\uE000';

const renderedHtml = computed(() => {
  if (!accumulatedText.value) {
    return '';
  }
  const isTyping = props.isStreaming && !isDone.value;

  return formatStreamResponse(accumulatedText.value + (isTyping ? CURSOR : ''), {
    isStreaming: isTyping,
    allowHtml: false,
  }).replace(CURSOR, '<span class="sse-typing-cursor"></span>');
});
```

**Test:** send this as a `text` event, without the backticks: `Payment <n> failed, List<String>, <h1>x</h1>`. All of it is visible as text. A table cell with `first<br>second` still has two lines.

## 5. A name and an icon for the new step

**Today:** the raw tool name, see the top of this message (`Agent/Middle/AgentSseResponse.vue:99-113`, `Agent/utils.ts:436-440`).

**Backend now:**

```json
{ "type": "tool_call", "tool_name": "analyze_log", "arguments": { "path": "uploads/order-service.log" }, "tool_call_id": "01a2a2c3-…" }
{ "type": "tool_result", "tool_name": "analyze_log", "content": "LOG REPORT: uploads/order-service.log (2.2 MB, 19,032 lines, text log) …", "tool_call_id": "01a2a2c3-…", "status": "ok" }
```

**Portal asks:**

1. `shared/Types/SseTypes.ts`: in `SSE_TOOL_NAME` (`:70-99`)

```ts
  // Reads a whole log in one call and draws its timeline.
  ANALYZE_LOG = 'analyze_log',
```

and next to the other argument types (`:200-203`), also added to the union in `SseChatResponse.arguments` (`:216-230`):

```ts
export interface AnalyzeLogArguments {
  path: string;
  start?: string;
  end?: string;
  match?: string;
  level?: string;
  compare_to?: string;
}
```

2. `Agent/utils.ts`: one line in `TOOL_ICON_MAP` (`:252-271`) and one entry in `mapSSETools` (`:273-407`). TypeScript asks for both.

```ts
  [SSE_TOOL_NAME.ANALYZE_LOG]: '▥',
```

```ts
  [SSE_TOOL_NAME.ANALYZE_LOG]: {
    group: TOOL_GROUP_TYPE.WORKSPACE_FILE,
    labels: { running: 'Analyzing a log', done: 'Analyzed a log' },
    getVisibleArgs: ({ path, start, end, match, level, compare_to }) => ({
      path,
      ...(start && { start }),
      ...(end && { end }),
      ...(match && { match }),
      ...(level && { level }),
      ...(compare_to && { compare_to }),
    }),
    icon: TOOL_ICON_MAP[SSE_TOOL_NAME.ANALYZE_LOG],
  },
```

The step labels are only in English today, they are not in `client/src/vue/components/translation/locales.json`. If you translate them, the German texts are "Log wird analysiert" and "Log analysiert". The status line is built from the running label ("Agent is analyzing a log…"), so German needs its own sentence there.

`run_node`, a tool that exists already, is missing in the same places. The entries of `RUN_PYTHON` fit for it, the arguments are the same.

**Test:** upload a log and ask "What happened here?" The step reads "Analyzing a log", then "Analyzed a log". Before our release: send the two events above through `AppSseStreamingStore` (`startTurn`, then `pushEvent`).

## 6. Mermaid diagrams stay code

**Today:** when the agent cannot draw a diagram as a picture, it answers with a Mermaid block. The page shows the source text in a dark box. The function that draws it, `renderNewMermaidDiagrams()` (`client/src/utils/helpers.ts:368`), is called in Smart Chat (`SmartChat/Middle/Middle.vue:44`) and Knowledge Transition (`KnowledgeTransition/Middle/index.vue:70`), but nowhere on the Agent page.

**Portal asks:**

1. `Agent/Middle/AgentChatResponse.vue`, after `historyTurns` (import `nextTick`, `watch` and `renderNewMermaidDiagrams`):

```ts
// Mermaid blocks are plain text until this runs. Here, once for the whole page:
// two runs at the same time would give a diagram two toolbars.
watch(
  [() => props.history, () => props.turns.filter((turn) => turn.isDone).length],
  async () => {
    await nextTick();
    await renderNewMermaidDiagrams();
  },
  { immediate: true },
);
```

2. `Agent/Middle/AgentSseResponse.vue`, after the `:deep(pre)` rule (`:273-281`). Without it the black lines of the diagram are on a dark background and cannot be seen.

```scss
    :deep(pre.mermaid) {
      background: none;
      color: inherit;
      margin: 0;
    }
```

**Test:** ask "Show me a login as a Mermaid sequence diagram, as a code block." The diagram appears when the answer is finished, with one toolbar (SVG, PNG, MMD, Copy), and again after a reload.

## 7. After a reload the steps lose their arguments

**Today:** while the agent works, a step shows what it was called with, for example the file and the time range. After a reload `Args` is empty (`{}`). The history schema declares only `todos` (`server/src/routes/sseAgent/swaggerDefinition.ts:47-64`), and Fastify drops the rest.

**Portal asks:** one line in `server/src/routes/sseAgent/swaggerDefinition.ts:48`:

```diff
                   args: {
                     type: 'object',
+                    additionalProperties: true,
                     properties: {
```

**Test:** ask the agent something about an uploaded file, reload the chat, open a step: `Args` still shows the file.

## 8. The stop button must stop the agent

**Today:** `stopStreaming` is an empty function (`Agent/Middle/ChatLayout.vue:163`), so the button does nothing. On 11 December we wrote: call `useAgentStream().stop()`. That alone is not enough. It ends only the connection between browser and portal server. The portal server does not pass that on (`server/src/utils/sseClientUtil.ts:5-25`), so the agent keeps working, and the next message can be refused with "The assistant is still answering your previous message in this chat."

**Backend now:** nothing new, this route exists today:

```
POST /v1/services/{serviceKey}/sessions/{sessionId}/cancel      (no body)
{ "status": "cancelled" }          also possible: "no_active_task", "no_pod", "cancel_failed"
```

The open stream then sends `event: cancelled` and closes, and the answer so far is saved.

**Portal asks:**

1. `shared/API/ApiRoutes.ts`, in `agentRoutesApi`:

```ts
  CANCEL: `${AGENT_API}/sessions/:sessionId/cancel`,
```

2. Server. In this order: `server/src/routes/httpRouteList.ts` (`agentRoutes`), `services/sse/sseService.ts`, `controllers/SseController.ts`, `routes/sseAgent/index.ts`:

```ts
  CANCEL: (sessionId: number, serviceKey: string) =>
    `${AGENT_SERVICE_API}/services/${serviceKey}/sessions/${sessionId}/cancel`,
```

```ts
  async cancelChat(sessionId: number, serviceKey: string): Promise<{ status: string }> {
    return await RequestUtils.post<{ status: string }>(agentRoutes.CANCEL(sessionId, serviceKey));
  }
```

```ts
  static async cancelChat(request: FastifyRequest) {
    const { sessionId, serviceKey } = request.params as { sessionId: number; serviceKey: string };

    return await sseService.cancelChat(sessionId, serviceKey);
  }
```

```ts
    {
      method: 'POST',
      url: agentRoutesApi.CANCEL,
      preHandler: [isHumanUserGuard, serviceAccessGuard],
      handler: SseController.cancelChat,
    },
```

3. `client/src/services/http/AgentService.ts`:

```ts
  /** Stop button: the agent ends the answer it is working on, and the open stream closes. */
  static async cancelChat(sessionId: number): Promise<void> {
    await RequestUtils.post(buildServiceKeyRoute(agentRoutesApi.CANCEL, sessionId));
  }
```

4. `Agent/Middle/ChatLayout.vue`: import `AgentService` from `@services/http/AgentService`, take `stop` from `useAgentStream` as well, and:

```ts
const stopStreaming = async () => {
  try {
    await AgentService.cancelChat(Number(currentSessionId.value));
  } catch {
    stop(); // the agent goes on, but the user can type again
  }
};
```

Please do not cancel when the user only switches to another chat or closes the tab. The agent then finishes its answer, and it is there when the user comes back (point 1 of 11 December).

**Test:** ask for something long ("Write a script that counts to 60, one number per second, and run it"), press stop after a few seconds, then send "Hello". The answer ends at once, and "Hello" is answered normally.

## 9. Unchanged

All event types, existing fields and endpoints stay the same. A failed `analyze_log` call arrives like every failed step, with `status` and `label` as described on 11 December.

**How this was checked:** we applied the code above to a copy of the portal, formatted it with your Prettier settings, ran the type check of the client (no new messages) and tested the old and the new behaviour with vitest. For point 8 we ran the type check of the client, and a small test that shows the portal server does not pass on a closed connection; its server code is not type-checked. We did not run the whole portal in a browser, and we did not run the history schema change (7): there we only read the source of the serializer (`fast-json-stringify` 6.4.0, the version in your lock file).
