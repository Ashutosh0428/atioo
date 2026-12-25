# doc-ingest: four checks that only the portal can make

doc-ingest has no user login. It believes the user, the chat number and the assignment groups that the portal sends. With this release it keeps every search inside the service and the user's own files, but it cannot know who is asking. The four points below are open today and do not come from this release.

**Can we release doc-ingest before the portal changes? Yes.** What doc-ingest answers differently is at the end.

File names and line numbers are from our copy of the portal (`AIO-14458-agent-mode`, folder `server/src`). If something is already fixed in your branch, skip it.

## 1. Any logged-in user can read any chat (please fix first)

`GET …/session/:sessionId/history` and `GET …/session/:sessionId/info` only check that the caller is a person (`routes/smartChat/index.ts:17` and `:24`, `isHumanUserGuard`). Chat numbers simply count up. So any logged-in user can go through the numbers and read the chats of other users and other customers.

**Portal ask:** load the session first (`GET /sessions/{id}` of doc-ingest returns `user_id` and `service_key`), compare `user_id` with the logged-in user, and answer 404 if they differ.

## 2. The other routes with a chat number

`routes/sessions/index.ts` (get, update, delete, export, title, upload) and `handleChatStream` (`utils/ragChatStreamingUtils.ts`) check the service role, but not whose chat it is. A member of the same service can open, change or delete a colleague's chat. They can also ask questions in it, and the answer then uses the colleague's private uploads.

**Portal ask:** the same owner check as in point 1.

## 3. Ticket chats

`GET …/ticket/:ticketId/history/:sessionId` (`controllers/TicketController.ts:194`) returns the chat of any number, because `ticketId` and `sessionId` are not compared. The TODO in that function is about the same gap.

**Portal ask:** read the `session_id` from the ticket itself. The owner check of point 1 does not work for ticket chats, because they belong to user -1. Instead:

- DoItNow ticket: its `responsible_group` has to be one of the user's groups.
- Manual ticket: its `service` has to be the service in the path.

## 4. Assignment groups come from the browser

`handleChatStream` sends the payload on as it is (`utils/ragChatStreamingUtils.ts:50`). A user who changes `search_filters.itsm` in the browser gets tickets of groups they are not in.

**Portal ask:** before sending, keep only the groups from `assignmentGroupService.getUserGroupsForService`, in `itsm.assignment_groups` and in `itsm.assignment_groups_content`. Leave out `itsm` when no group is left.

## What doc-ingest answers from now on

| Request | Answer |
|---|---|
| A search without a selection, now also in LLM mode (`/retrieve`, `/question`, deep research, service chat) | 400, "Please select at least one document or category to get an answer." |
| `private_content` of another user | 401 |
| A chat of another service | 404, the same as for a chat that does not exist. Story Generator: 403 |
| An error while an answer is streamed | the text "Internal server error" instead of the internal one |

Normal requests of the portal work as before.
