# Module: automations

**Path:** `src/api/v2/modules/automations/`
**Files:** `router.js`, `service.js`, `worker.js`, `listeners.js`, `isolated-runner.js`, `dispatchers.js`, `execution.js`, `ai-analysis.js`, `scheduler.js`, `batch.js`, `lifecycle.js`, `telegram-helpers.js`, `helpers.js`, `pm-triggers.js`, `run-server-function.js`, `update-related.js` (`ls` of the module directory, minus `__tests__/`)
**Base URL:** `/api/v2/:db/automations/...`
**Auth:** JWT required. List/get: any authenticated user. Create/update/delete: `admin`. Manual run: `editor`.

## Purpose

Event-driven automation rules. Each automation has a trigger, optional condition, and one or more actions. Triggered by EAV object events, cron schedules, webhooks, form submissions, or AI analysis insights.

## Endpoints

| Method | Path | Role | Description |
|--------|------|------|-------------|
| GET | `/automations` | any | List automations for workspace (optional `?botId=N` to filter by Telegram bot) |
| POST | `/automations` | admin | Create automation (idempotency key supported) |
| GET | `/automations/:id` | any | Get automation details |
| PATCH | `/automations/:id` | admin | Update automation |
| DELETE | `/automations/:id` | admin | Delete automation |
| POST | `/automations/:id/run` | editor | Manually trigger automation with optional context |
| GET | `/automations/:id/runs` | any | Execution history (limit/offset). Each run carries `resultData`: `{ output, logs }` — the `output()` value and captured `console.log` lines of run_script actions |
| GET | `/automations/insights` | editor | AI analysis insights for workspace |
| POST | `/automations/insights/dismiss` | editor | Dismiss an insight |
| POST | `/automations/insights/feedback` | editor | Rate insight quality (+1/-1) |
| POST | `/automations/:id/run-batch` | editor | Start batch automation run (returns batchId) |
| GET | `/automations/batch-status/:batchId` | viewer | Poll batch progress (returns done, total, complete, error) |
| POST | `/automations/seed-system` | admin | Restore missing system automations (idempotent) |

## Create Body (`POST /automations`)

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | 1–255 characters |
| `trigger` | yes | `{ type, … }` — `type` is one of the [trigger types](#trigger-types) accepted by the router's Zod schema; the rest of the object is trigger-specific |
| `condition` | no | Condition object or `null`. Omitted ⇒ `null` — see [Condition](#condition) |
| `actions` | yes | Non-empty array of `{ type, … }` — see [Action Types](#action-types) |
| `active` | no | `false` creates the automation switched off. Omitted ⇒ enabled |

Unknown keys are stripped by `validate()` before the body reaches the service, so a
field this table does not list is silently dropped rather than rejected.

**`active: false` — created but not running.** The automation is stored with
`active = FALSE` and never starts on its own:

- it does not enter the schedule — `onAutomationSaved()` (`worker.js:369-388`) reads
  `active` off the `automation.saved` event and, when it is false, *removes* the
  BullMQ repeatable job key instead of upserting it (removal, not just omission, so
  that switching an existing automation off also takes it out of the schedule);
- it does not fire on events — every dispatcher in `dispatchers.js` selects
  `WHERE active = TRUE`, and `syncCronJobs()` reads the same condition on startup.

`PATCH /automations/:id` with `{ "active": true }` enables it; the same
`automation.saved` event then registers the cron job.

Omitting `active` creates an **enabled** automation — the long-standing default, kept
unchanged (`active = true` in `createAutomation`, column is `NOT NULL DEFAULT TRUE`).

**AI/MCP tool:** `create_automation` takes `active` as well, with the same meaning and
the same default. The value survives the HITL confirmation round-trip — it is part of
the pending payload, not re-read from the model's original call.

## Trigger Types

| Type | Description |
|------|-------------|
| `on_create` | Object created in a table (`typeId`) |
| `on_update` | Object updated in a table (`typeId`). Optional `condReqId`: when set, fires only if that specific reqId was among the changed fields. |
| `on_delete` | Object deleted from a table |
| `schedule` | Cron expression (`cron` field, e.g. `0 9 * * 1`) |
| `manual` | Only via `POST /automations/:id/run` |
| `on_deadline` | Object's date field reaches threshold (`dateReqId`, `offsetMinutes`) |
| `on_webhook` | Incoming webhook with matching `token` |
| `on_form_submit` | Form submission |
| `ai_analysis` | Periodic LLM analysis of selected tables (`typeIds`, `prompt`) |
| `on_metric_threshold` | Timeseries metric crosses threshold |
| `on_metric_silence` | Timeseries metric stops updating |
| `on_document` | Document created, updated, or status changed |
| `on_file_processed` | File processing reached a terminal status (bus `file.processed`). Optional `status` filter: `done`\|`error`\|`skipped`\|`confirmed` — empty fires on any terminal status. Payload: `fileId`, `objectId`, `status`, `error`, `filename`. |
| `on_workflow_event` | Событие процесса (запись в журнал согласования, bus `workflow.event`). Фильтры: `process` (имя процесса), `eventKey` (csv ключей, пусто = любые). ctx: `process`, `key`, `actor`, `objectId`, `seq`, `fields`, `terminal`. |
| `on_member_joined` | A new member joined the workspace (bus `member.joined`, emitted by invite-link acceptance after the membership transaction commits). ctx: `memberUserId`, `memberEmail`, `memberRole`, `workspaceSlug`, `meta`, `invitationId`. |
| `on_telegram_command` | Telegram bot command received. `trigger.command` field matches the `automationTrigger` from bot config. Optional `botId` field to filter by specific bot. Template vars: `_command`, `_args`, `_chat_id`, `_from_username`, `_from_first_name` |
| `on_telegram_message` | Non-command Telegram message — text **or** media. Fields: `pattern` (comma-separated keywords), `matchMode` ('contains'\|'exact'), `messageTypes` (array, intake rules only), `botId` (optional). See below for matching rules and template vars. |
| `on_ncl_run_completed` | Nightcall run finished (bus event `ncl.run.completed`). Payload: `runId`, `verdict`, `rationale`. |
| `on_ncl_requirement_created` | Nightcall requirement created (`ncl.requirement.created`). Payload: `requirementId`, `stableId`, `modality`, `status`, `rawText`. |
| `on_ncl_evidence_stale` | Nightcall evidence went stale (`ncl.evidence.stale`). Payload: `updated`, `reason`, `requirementId`, `sourceId`. |
| `on_issue_created` | PM issue created. Payload: `issueId`, `number`, `type`, `assigneeId`, `reporterId`, plus the `pm_*` context read from the issue card. `reporterId` here is whoever ran the creation, not necessarily the reporter the issue was stored with: an action that passes `reporter_id` stores that reporter, and a rule without a user (e.g. a Telegram trigger) emits `reporterId: null` while the issue's reporter falls back to the workspace owner. The stored reporter is `{{pm_reporter_id}}`; whoever ran the creation is `{{pm_actor_id}}`. |
| `on_issue_status_changed` | PM issue moved between statuses. Payload: `issueId`, `number`, `from`, `to`, `actorId`. Enriched like the other issue events: `pm_title`, `pm_status`, `pm_due_date`, `pm_assignee_id`, `pm_assignee_email`, `pm_reporter_name`, `pm_board_id`, `pm_reporter_id`. |
| `on_sprint_started` | PM sprint started. Payload: `sprintId`, `name`. |
| `on_sprint_completed` | PM sprint completed. Payload: `sprintId`, `name`, `stats`. |
| `pm_deadline` | Daily scan of open PM issues whose `due_date` falls within `config.days` (default 1). Runs as a BullMQ repeatable job at `config.hour` UTC (default 7); DB-fallback scheduler sweeps it too. Dedup via `_v2_pm_deadline_log` — one fire per issue per day. Template vars: `{{pm_issue_id}}`, `{{pm_number}}`, `{{pm_title}}`, `{{pm_status}}`, `{{pm_due_date}}`, `{{pm_assignee_id}}`, `{{pm_assignee_email}}`, `{{pm_assignee_username}}`, `{{pm_board_id}}` (the issue's board). |
| `on_issue_commented` | Comment added to a PM issue (bus `pm.issue.commented`). Payload via `ctx.pm`: `issueId`, `number`, `commentId`, `authorId`, `mentions`, plus `pm_title`/`pm_status`/`pm_due_date`/`pm_assignee_id`/`pm_assignee_email`/`pm_reporter_name`/`pm_board_id`/`pm_reporter_id`. |
| `on_issue_updated` | PM issue fields changed (bus `pm.issue.updated`). Payload via `ctx.pm`: `issueId`, `number`, `fields`, `actorId`, plus the same `pm_*` context. `{{pm_update_fields}}` lists the request's field names (snake_case, sorted) — what was sent, not a diff of values; `{{pm_actor_id}}` is `actorId`. |

The three `on_ncl_*` types are dispatched from `automations/listeners.js` off the
`ncl.*` bus events; the Nightcall module is opt-in, so in workspaces with it off
they simply never fire. The four PM types go through `dispatchPmTrigger`
(`automations/pm-triggers.js`), called from `pm/listeners.js` — that indirection
never throws, because a failing trigger must not break the creation of an issue.

### `on_telegram_message` — keyword rules vs intake rules

`pattern` decides which of the two a rule is:

| | keyword rule (`pattern` set) | intake rule (`pattern` empty/absent) |
|---|---|---|
| Matches | messages containing/equal to a keyword | **every** message from the bot |
| Chain | first match wins — later keyword rules are skipped | always runs; does not consume the keyword chain |
| Narrowing | `matchMode` | `messageTypes: ["voice","document"]` |

The two coexist: an intake rule that logs every message into a table runs
alongside a keyword rule that replies to `привет`, on the same bot.

Media messages (voice, audio, video, video_note, animation, document, photo,
sticker) and service messages reach the trigger too. For media, `pattern` is
matched against the caption, and `messageType` names the kind. Files themselves
stay in Telegram — `_file_id` is what `getFile` needs to fetch them.

**Template vars** (`buildEnv`):

| Var | Meaning |
|---|---|
| `_message`, `_tgMessage` | text, or the caption for captioned media |
| `_caption` | caption only |
| `_message_type` | `text`, `voice`, `document`, `photo`, `service`, … |
| `_message_id`, `_date`, `_reply_to_message_id` | message identity; `_date` is ISO 8601 |
| `_chat_id`, `_chat_title`, `_chat_type` | chat identity |
| `_from_user_id`, `_from_username`, `_from_first_name`, `_from_last_name`, `_from_is_bot` | author; `_from_user_id` is the only stable key — usernames change |
| `_file_id`, `_file_unique_id`, `_file_name`, `_file_size`, `_mime_type`, `_duration` | attachment, empty for text |
| `_edited` | `1` when the update is an edit of an earlier message |

Example — log every group message into a table:

```json
{
  "trigger": { "type": "on_telegram_message", "botId": 7 },
  "actions": [{
    "type": "create_object",
    "typeId": 364,
    "value": "{{_from_first_name}}: {{_message_type}}",
    "requisites": {
      "365": "{{_date}}", "368": "{{_from_user_id}}",
      "370": "{{_message}}", "371": "{{_message_type}}",
      "372": "{{_message_id}}", "797": "{{_file_name}}"
    }
  }]
}
```

> **Note — triggers only available via MCP/tool (not REST):** the following trigger types exist in `dispatchers.js` but are absent from `TRIGGER_TYPES` in the router's Zod validation schema, so they cannot be created or updated via REST API. They work only when written directly via MCP tool or SQL: `on_telegram_pre_checkout`, `on_telegram_shipping`, `on_telegram_payment`, `on_telegram_inline`, `on_telegram_join_request`, `on_telegram_business_connection`, `on_telegram_business_message`, `on_bot_chat_member`.
>
> The Nightcall and PM types are **not** on that list — `on_ncl_run_completed`, `on_ncl_requirement_created`, `on_ncl_evidence_stale`, `on_issue_created`, `on_issue_status_changed`, `on_sprint_started`, `on_sprint_completed`, `pm_deadline`, `on_issue_commented` and `on_issue_updated` are all in `TRIGGER_TYPES` and are accepted over REST like any other. The list above is the exception set, not a summary of what is new.

## Run-as Role (`run_as_role`)

Each automation carries `run_as_role` (`admin` | `editor`, column `TEXT NULL`) — the role the rule executes with. Consumed by four paths: telegram dispatchers (`buildDispatcherUser`), the in-process scheduler tick, BullMQ repeatable cron jobs (`syncCronJobs`), and `run_script` (elevation `elevated: true` only when the rule's role is `admin`; editor rules cannot use admin-only sandbox bridges like `kag_import_*`).

Semantics: `NULL` = legacy = `admin` (consumers fall back, pre-existing rules keep their behavior); new rules default to `editor`; unknown values fail closed to `editor`. Body field: `runAsRole` (validated in the service, so the MCP path is covered too). Reading path: `getAutomation`/`listAutomations` map it to `runAsRole`. Editor UI: selector in AutomationEdit. Backfill script: `backend/scripts/backfill-run-as-role.mjs` (legacy NULLs → admin, idempotent).

Режим по умолчанию для новых правил — `editor`: действие на таблице с
грант-судьёй падает «No read access to this type» (право judged ролевыми
грантами; для приёма из Telegram/schedule ставить `run_as_role: 'admin'`).

Known tail (as of 12.10.2026): the other 8 telegram dispatchers (callback/payment/join/business paths in `dispatchers.js` and the `queue-worker` fallback in `worker.js`) still hardcode `role: 'admin'` — they execute automation actions, not rules, and are out of П2 scope.

## WebSocket Events

Automation lifecycle broadcasts to connected clients via `automations` WS channel:

| Event | When | Data |
|-------|------|------|
| `automation.started` | Condition passed, before actions execute | `{ automationId, objId, typeId }` |
| `automation.finished` | All actions complete (ok/error/suspended) | `{ automationId, objId, typeId, status }` |

Frontend uses these for real-time feedback: toast on start/finish, pulsing badge during execution.

## Action Types

`update_field`, `set_requisite`, `set_field` (alias for `set_requisite`), `update_related`, `update_related_records`, `create_object`, `delete_object`, `send_notification`, `send_notification_to_group`, `fire_webhook`, `http_request`, `run_connector`, `send_email`, `send_sms`, `telegram_send_message`, `telegram_send_media`, `create_document`, `telegram_delete_message`, `telegram_send_chat_action`, `run_ai_agent`, `run_script`, `run_server_function`, `run_video_job`, `request_approval`, `if_else`, `switch`, `transform`, `wait_delay`, `delegate_to_agent`, `invoke_agent`, `create_cdek_shipment`, `reconcile_cdek`, `create_teamchat_room`, `telegram_forward`, `telegram_send_invoice`, `telegram_answer_inline_query`, `telegram_ban`, `telegram_unban`, `telegram_restrict`, `telegram_promote`, `telegram_approve_join`, `telegram_decline_join`, `telegram_pin`, `telegram_unpin`, `telegram_get_chat`, `telegram_download_file`, `telegram_post_story`, `telegram_answer_shipping`, `telegram_business_reply`, `create_issue`, `update_issue`

### Deprecated aliases (telegram family)

Old names still execute (aliases resolved at run time and canonicalized on save):
`send_telegram` → `telegram_send_message`, `send_telegram_media` → `telegram_send_media`,
`send_chat_action` → `telegram_send_chat_action`, `send_invoice` → `telegram_send_invoice`,
`delete_telegram_message` → `telegram_delete_message`, `answer_inline_query` → `telegram_answer_inline_query`,
`answer_shipping` → `telegram_answer_shipping`. Map: `ACTION_ALIASES` in `automations/action-types.js`.
Removal policy: when the runtime deprecated-usage log (throttled, one line/hour/name) stays silent for a month.

### create_object

Creates a new EAV object. Supports template variables in all fields including `parentId`.

```json
{
  "type": "create_object",
  "typeId": 151435,
  "parentId": "{{id}}",
  "value": "{{req_328}}",
  "requisites": {
    "151436": "{{NOW}}",
    "151437": "{{req_328}}"
  }
}
```

- `typeId` — target table type ID
- `parentId` — parent object ID. Supports template variables (e.g. `"{{id}}"` for trigger object). Defaults to 1 (workspace root) if omitted.
- `value` — display name for the new record. Supports template variables.
- `requisites` — map of `reqId → value`. Values support template variables.

After the action, `{{_created_id}}` holds the new record's id — used by later actions
to attach files or update the record just created.

### create_issue

Creates a PM issue. PM issues live in satellite tables, so `create_object` cannot
reach them — this action goes through `pm/service.js`.

```json
{
  "type": "create_issue",
  "title": "Follow-up for {{pm_number}}",
  "issue_type": "task",
  "priority": "high",
  "assignee_id": "{{pm_assignee_id}}",
  "due_date": "{{TODAY}}",
  "labels": "support, urgent"
}
```

- `type` is the action discriminator; the issue type is passed as `issue_type` (default `task`)

`due_date` принимает `ГГГГ-ММ-ДД`, ISO-дату/дату-время и `ДД.ММ.ГГГГ[, ЧЧ:ММ]` — действие приводит её к `ГГГГ-ММ-ДД`; неразбираемое значение — ошибка действия.
- other fields (all optional): `description`, `priority` (default `medium`), `assignee_id`, `reporter_id`, `parent_id`, `board_id`, `sprint_id`, `due_date`, `estimate`, `labels` (comma-separated string)
- `reporter_id` (PM-643) — numeric user id; overrides the running user as reporter. Without it a Telegram-triggered automation falls back to the workspace owner (who becomes a watcher of every machine-created issue). Note: `reporter_id` is automations-only — the REST create route and `pm_bulk_update` strip it (`issueCreateBody` transform in `pm/router.js`, field filter in `ai/agent/tools/pm.js`); `PATCH /issues/:id` also never accepted it.
- outputs: `{{_created_issue_id}}`, `{{_created_issue_number}}`

#### Role routing (`assigneeRole`)

Instead of a literal `assignee_id`, the issue can be routed to a member of a role:

```json
{
  "type": "create_issue",
  "title": "Анализ заявки: {{val}}",
  "assigneeRole": "Аналитики",
  "assigneeStrategy": "least_busy"
}
```

- `assigneeRole` — name of a workspace EAV role-group table: its rows are the role
  members, each carrying an Integram login in a column named `Логин` / `Username` /
  `Email` (case-insensitive). The column is matched by display name OR alias —
  `add_column` stores the display name in the `:ALIAS=` modifier and `name` may be
  empty, so a column created through the schema API is still found. This is the same kind of group `send_notification_to_group`
  uses — workspace membership roles (`owner`/`admin`/`editor`/`viewer`) and `_v2_roles`
  entries have no user→role assignment and cannot express functional roles.
- `assigneeStrategy` (optional, default `least_busy`):
  - `least_busy` — the member with the fewest open issues (status kind is not
    `done`/`canceled`, board-aware); ties broken by lower user id;
  - `first` — the first member in the role table order.
- `assignee_id` and `assigneeRole` are mutually exclusive — an automation carrying
  both is rejected with a validation error at save time.
- Fallback: if the role table is missing, has no login column, no members, or none
  of the logins resolve to a user, the issue is created **without an assignee** and
  a notification is sent to all role members (or to the triggering user when the
  role itself was not recognized). The run is not failed and not silently skipped.

### update_issue

Updates an existing PM issue.

```json
{ "type": "update_issue", "id": "{{pm_issue_id}}", "status": "done" }
```

- `id` — required; issue to update (template vars allowed, e.g. `{{pm_issue_id}}` from a PM trigger)
- optional fields: `title`, `description`, `status`, `priority`, `assignee_id`, `reporter_id`, `sprint_id`, `parent_id`, `estimate`, `due_date`, `labels`, `issue_type`
- `board_id` — moves the issue to another board via `moveIssueToBoard`
  (`pm/service.js`), which re-picks the status by board kind. Retries after a
  partial success are safe: VALIDATION_ERROR «Задача уже на этой доске» (400)
  is swallowed as success, any other error propagates.

Reporter/actor convention for both actions: `create_issue` passes the running
user's id as `reporter_id`; when the run has no user with a numeric id
(schedule runs, synthetic `tg:*` users), reporter is `null` and `pm/service.js`
falls back to the workspace owner (fst fix 2026-09-08) — never `0`, which would
orphan the issue. History entries (`pm_issue_history.actor_id`) use `0` for
system runs, per the `pm/listeners.js` convention.

### telegram_download_file

Pulls media a user sent to the bot into workspace files, so it enters the normal
processing pipeline — audio is transcribed, scans go through OCR, everything becomes
searchable. Without it an `on_telegram_message` rule can record that a voice note
arrived, but never its contents: the file stays on Telegram's servers.

```json
{ "type": "telegram_download_file", "outputReqId": 797 }
```

- `fileId` — file to fetch; defaults to `{{_file_id}}` of the triggering message
- `botId` / `botToken` — defaults to the bot that received the message
- `filename` — stored name; defaults to `{{_file_name}}`, then to the tail of Telegram's
  `file_path` (voice notes arrive nameless, and the `.oga` extension has to survive)
- `objectId` — record to attach the file to; defaults to `{{_created_id}}` of a preceding
  `create_object`, then to the triggering object
- `subdir` — target subdirectory in workspace files
- `outputReqId` — field to write the stored filename into

Sets `_downloaded_file_id`, `_downloaded_filename`, `_downloaded_size` and
`_downloaded_status` for later actions. A failure sets `_download_error` and lets the
run continue. Bot API caps downloads at **20 MB** — larger media cannot be fetched by
any bot and is reported through `_download_error`.

### update_related

Updates a field on **all child records** of the triggering object.

```json
{ "type": "update_related", "childTypeId": 315, "reqId": 359, "value": "true" }
{ "type": "update_related", "childTypeId": 315, "reqId": 362, "delta": -1 }
```

- `childTypeId` — type ID of the child table (must have `up = objId`)
- `reqId` — field to update in each child record
- `value` — new value; if text and field is a ref column, resolved to record ID by name
- `delta` — numeric increment/decrement (mutually exclusive with `value`)

### telegram_send_message

Sends a Telegram message via Bot API. Supports two token sources:

**Manual (hardcoded token):**
```json
{
  "type": "telegram_send_message",
  "integrationMode": "manual",
  "botToken": "7812345678:AAH...",
  "chatId": "-1001234567890",
  "message": "Заказ №{{val}} оформлен. Сумма: {{req_362}}"
}
```

**From credentials table (ARCH-2):**
```json
{
  "type": "telegram_send_message",
  "integrationMode": "table",
  "integrationId": 42,
  "tokenReqId": 851,
  "chatId": "-1001234567890",
  "message": "Заказ №{{val}} оформлен."
}
```

- `integrationMode` — `"manual"` (default) or `"table"`. If `"table"`: reads the bot token from EAV field `tokenReqId` of object `integrationId`.
- `message` — supports `{{val}}` (trigger object name) and `{{req_NNN}}` (field values) template variables.
- `parseMode` — optional. Telegram parse mode: `"HTML"` or `"Markdown"`. Omit for plain text.
- `replyToMessageId` — optional (template-resolved). Sends the message as a reply to that message. If the original was deleted, the message goes out as a plain one (`allow_sending_without_reply`, `utils/telegram.js`) instead of failing with «message to be replied not found».
- `buttonText` — optional. Text displayed on an inline keyboard button appended to the message.
- `buttonReqId` — optional. reqId of the field to update on the trigger object when the button is clicked.
- `buttonValue` — optional. Value to write to `buttonReqId` when the button is clicked.
- `editMessageId` / `edit_message_id` — optional. When set (template-resolved, numeric), the bot **edits** that existing message instead of sending a new one (`execution.js:906`) — used to update a persistent menu in place.
- On a successful send, the sent message id is stored into the environment as `env._tg_message_id` (`execution.js:962-964`) — this is the variable `telegram_delete_message` consumes via `{{_tg_message_id}}`.
- Button callback data format: `u:<objId>:<reqId>:<value>` — handled by the bot's callback query webhook.
- Shared helper: `backend/src/api/v2/utils/telegram.js` → `telegramSendMessage()`.

**Multi-recipient broadcast (`recipients.fromTable`):**

Instead of a single `chatId`, send the same message to every active member of an "employees-like" table:

```json
{
  "type": "telegram_send_message",
  "integrationMode": "table",
  "integrationId": 151433,
  "tokenReqId": 151432,
  "recipients": {
    "fromTable": {
      "typeId": 313,
      "chatIdReqId": 354,
      "activeReqId": 356,
      "roleReqId": 380,
      "roleIds": [419, 420]
    }
  },
  "message": "Новый заказ №{{val}}, сумма {{req_340}} руб."
}
```

- `typeId` — table to read members from (e.g. `Сотрудники`)
- `chatIdReqId` — column with the Telegram chat ID (text)
- `activeReqId` — optional bool column; only members with `val == '1'` or `'true'` are included
- `roleReqId` + `roleIds` — optional ref-column filter; only members whose role is one of the given record IDs are included
- If `recipients.fromTable` is set, `chatId` is ignored.

**Multi-button inline keyboard (`buttons[]`):**

Render several action buttons (one per row). Falls back to the legacy `buttonText`/`buttonReqId`/`buttonValue` triple if `buttons` is absent.

```json
{
  "type": "telegram_send_message",
  "message": "Заказ №{{val}} готов к сборке",
  "buttons": [
    { "text": "Взять в работу", "reqId": 378, "value": "393",
      "fromValue": "392", "requireRole": [420, 419], "trackerReqId": 264129 },
    { "text": "Отменить", "reqId": 378, "value": "399",
      "requireRole": 419,
      "requireStatusBelow": { "reqId": 378, "value": "395" } }
  ]
}
```

Per-button modifiers (all optional):

- `fromValue` — CAS guard. Only set the field if its current value equals this. Lost race → callback responds «Статус уже изменился».
- `requireRole` — record-id (or array of record-ids, or comma-separated string) of the role(s) the sender must have. Enforced **twice**: at send time the button is hidden from recipients whose `Сотрудник.Роль` does not match (so only the right people see it in their keyboard); at click time the callback handler re-checks. Pass a single number (`420`), an array (`[420, 419]`) or a string list (`"419,420"` — multiselect values arrive this way; previously such a string silently gave the button to everyone, PM ai2o #743) when the action should be available to multiple roles. An empty or unparseable list now means «no one» (fail-closed), not «everyone». On config save the `telegram_send_message` service validates `requireRole` and rejects garbage with a 400 pointing at the offending button, so an invalid config no longer persists. Parsing lives in one place — `parseRequireRole` (`automations/telegram-require-role.js`) — shared by button visibility and callback (`r=`-modifier). Encoded as `r=420` or `r=420,419` on the wire. Set up in `portal_config.notifications.telegramEmployeeTable`.
- `requireStatusBelow` — `{ reqId, value }`. Numeric comparison; the click is rejected if `obj[reqId] >= value`. Used e.g. for «отмена возможна только до В доставке».
- `requireParentStatusBelow` — `{ reqId, value }`. Same as `requireStatusBelow`, but checks the **parent record** (`obj.parentId`). Use for child-record buttons whose availability depends on parent status, e.g. «отменить дозаказ нельзя, если родительский заказ уже в доставке». Emits `lp=<reqId>:<value>` modifier.
- `trackerReqId` — record the sender's employee record-id into this field (only if the field is currently empty). Used for «кто взял в работу».

**Per-recipient keyboard filtering.** When `recipients.fromTable` is used, the keyboard is rebuilt for each recipient before sending:

- Button with no `requireRole` → visible to everyone.
- Button with `requireRole = N` → visible only to recipients whose `Сотрудник.Роль = N`.
- Button with `requireRole = [A, B, …]` (or `"A,B"` / `" A , B "`) → visible to recipients whose role is any of the listed ids.
- Button with an empty or unparseable `requireRole` → visible to no one (fail-closed).
- If no buttons survive filtering for a recipient, the message is sent **without** `reply_markup` (plain text).
- `childButtons` block supports its own `requireRole` to hide the whole checkbox block (toggles + complete) from non-matching recipients. `completeButton.requireRole` filters that single button independently within an otherwise-visible block.

For the legacy single-`chatId` path (no role lookup), buttons with `requireRole` are **hidden** — role-gated flow is opt-in via the broadcast pattern. Buttons without `requireRole` always show.

**Child checkbox buttons (`childButtons`):**

Render one toggle button per child record, optionally followed by a "complete" button that fires only when every child's toggle is `'1'`.

```json
{
  "type": "telegram_send_message",
  "message": "Заказ №{{val}} — отметьте собранные позиции",
  "childButtons": {
    "childTypeId": 315,
    "toggleReqId": 300,
    "qtyReqId": 366,
    "completeButton": {
      "text": "📦 Собран", "reqId": 378, "value": "394",
      "fromValue": "393", "requireRole": 420, "trackerReqId": 264129
    }
  }
}
```

- `childTypeId` — type of child records (e.g. «Товары заказа»). Children are looked up by `up = <trigger object id>, t = childTypeId`.
- `toggleReqId` — the bool field per child that the button flips.
- `qtyReqId` — optional. If set, the button label is `«✅ <name> ×<qty>»`.
- `requireRole` — optional. Hide the whole block (toggles + complete) from recipients whose role does not match. Accepts a single id or an array (`[420, 419]`) when multiple roles may check items / fire the complete button.
- `completeButton` — optional final button; same modifier shape as a normal button (including its own `requireRole` for additional gating). Callback verifies every child's `toggleReqId` is `'1'`/`'true'` before applying.

**Callback handling.**

Callback data format: `<op>:<args>[;<mod>=<val>...]`. Ops:

| op | args | meaning |
|----|------|---------|
| `u` | `objId:reqId:value` | set EAV field |
| `t` | `objId:reqId` | flip bool (`'1'`↔`'0'`); on success the message keyboard is re-rendered with the icon swapped (⬜↔✅) for that button only |
| `c` | `parentId:reqId:value:childTypeId:toggleReqId` | set parent reqId=value only if every child has toggle ≡ true |
| `n` | `automationId:screenId[:page]` | navigate to a screen in a multi-screen keyboard; `screenId = "_back"` pops the Redis navigation stack and returns to previous screen. Message text and keyboard are updated in-place via `editMessageText` |

Modifiers: `r=<roleId>`, `f=<expected>`, `l=<reqId>:<maxVal>`, `lp=<reqId>:<maxVal>` (same check applied to the parent record via `up`), `T=<reqId>`.

Sender resolution requires `portal_config.notifications.telegramEmployeeTable = { typeId, chatIdReqId, roleReqId? }`. Without it, `requireRole` cannot match and click is denied with «Вы не зарегистрированы как сотрудник».

Values must not contain `:` or `;` — use numeric IDs only.

**Broadcast keyboard sync.** When `recipients.fromTable` sends the same message to N recipients, each gets a separate `(chat_id, message_id)`. After one click, the dispatcher fans the keyboard transition out to the other N-1 messages too (cleared on `u`/`c`, icon flipped on `t`). Implementation lives in `portal/telegram-broadcast.js` and a per-workspace satellite `_v2_tg_sent_messages`. See `backend/docs/modules/portal.md` → «Broadcast keyboard sync» for details and trade-offs.

**Multi-screen navigation (`screens`):**

Define a hierarchy of named screens, each with its own text and buttons. The "main" screen is shown initially. Buttons with `go` navigate between screens; `go: "_back"` returns to the previous screen. Navigation state is stored in Redis (`tg_nav:{chatId}:{botId}`, TTL 1 hour).

```json
{
  "type": "telegram_send_message",
  "screens": {
    "main": {
      "text": "Главное меню",
      "buttons": [
        { "text": "⚙️ Настройки", "go": "settings" },
        { "text": "📋 Заказы", "go": "orders" }
      ]
    },
    "settings": {
      "text": "Настройки",
      "buttons": [
        { "text": "🔔 Уведомления", "go": "notifications" },
        { "text": "⬅️ Назад", "go": "_back" }
      ]
    }
  }
}
```

- `go: "screenId"` — navigates to another screen in the same `screens` config
- `go: "_back"` — pops the navigation stack, returns to the previous screen (restores page + filter)
- `goBackTo: "screenId"` — named back: jumps to a specific screen, clearing stack entries above it
- `goFilter: "value"` — adds a filter value to navigation (e.g., status filter)
- Each screen can have `url` buttons (open links) and regular `reqId`/`value` buttons (EAV mutations)
- When `screens` is present, `message` is optional — text is taken from the active screen's `text`
- Template variables: `{{_screen}}` (also available as `{{screen}}`), `{{_page}}`, `{{_items}}`, `{{_breadcrumb}}` (nav trail: «Screen1 > Screen2 > Current»)
- Navigation stack stores `{automationId, screenId, page, filterValue}` — full context preserved on back
- Screens can be paginated with `listSource` for dynamic record lists

**listSource — dynamic paginated lists:**

```json
"orders": {
  "text": "Заказы (стр. {{_page}})",
  "listSource": {
    "queryMode": "table",
    "typeId": 311,
    "pageSize": 6,
    "filterReqId": 378
  },
  "listButton": {
    "text": "Заказ №{{name}}",
    "go": "detail"
  },
  "buttons": [
    { "text": "⬅️ Назад", "go": "_back" }
  ]
}
```

- `queryMode`: `"table"` — root records (t=typeId, up=1) | `"children"` — child records (up=parentId, t=typeId)
- `typeId` — table type to list
- `pageSize` — items per page (default 8)
- `filterReqId` — EAV field for filtering (used with `goFilter` on buttons)
- `listButton.text` — template for item buttons (`{{name}}`, `{{id}}`)
- `listButton.go` — target screen when item is clicked; `{{id}}` and `{{val}}` plus EAV requisites (`{{req_NNN}}`) are available in the detail screen

**replyKeyboard — persistent bottom navigation bar (ReplyKeyboardMarkup):**

```json
"main": {
  "text": "📋 Меню",
  "replyKeyboard": [
    [{"text": "📋 Заказы", "go": "orders"}, {"text": "📦 Сборка", "go": "orders", "goFilter": "393"}],
    [{"text": "🍯 Товары", "go": "products"}]
  ]
}
```

- Replaces user's default keyboard with a persistent bottom bar — always visible, unlike inline buttons
- Button press sends plain text (NOT callback) → handled by `tryHandleReplyKeyboardNav` — scans all active automations for matching `replyKeyboard` button
- Each button must have `text` (display + match text) and `go` (target screen ID)
- Optional: `goFilter` to pre-filter the target screen
- ReplyKeyboard stays visible during inline-keyboard navigation — hybrid: bottom bar for section switch, inline for contextual actions
- Screen with `replyKeyboard` cannot also have inline `buttons`/`listSource` on the SAME message (Telegram API: one reply_markup type per message). Sub-screens use inline keyboards.
- `resize_keyboard: true` by default (compact mode). Set `replyResize: false` to disable.
- `is_persistent: true` by default (keyboard stays visible when scrolling). Set `replyPersistent: false` to disable.
- `{{_filter_label}}` resolves dynamically from EAV: if `goFilter` is a numeric record ID, its display name is loaded from the database. No hardcoded label maps — works for any workspace and any lookup table.

### telegram_delete_message

Deletes a previously sent Telegram message. Config: `{ botToken, chatId, messageId }`

```json
{
  "type": "telegram_delete_message",
  "botToken": "7812345678:AAH...",
  "chatId": "-1001234567890",
  "messageId": "{{_tg_message_id}}"
}
```

`{{_tg_message_id}}` is produced by a preceding successful `telegram_send_message`, which stores
the sent message id into `env._tg_message_id` (`execution.js:962-964`).

### telegram_send_chat_action

Sends chat action (typing indicator). Config: `{ botToken, chatId, action }`

```json
{
  "type": "telegram_send_chat_action",
  "botToken": "7812345678:AAH...",
  "chatId": "-1001234567890",
  "action": "typing"
}
```

### delegate_to_agent

Hands a task to an agent from the registry — external (HTTP callback) or internal
(workspace-defined, executed by the shared runner). Never throws: a refusal lands in
`{{_agent_error}}` and the rule goes on, so BullMQ does not retry the whole rule.

Config: `{ agentSlug, task, context?, threadKey?, resultVar?, outputReqId?, objId? }`

```json
{ "type": "delegate_to_agent", "agentSlug": "client-bot", "task": "{{_message}}", "threadKey": "tg:{{_chat_id}}" }
```

- `task` and `threadKey` are templates. The answer is put into `{{_agent_result}}` (and
  `{{<resultVar>}}` if named); on refusal `{{_agent_result}}` is null — branch with `switch`,
  not `if_else` (a missing variable makes `if_else` fail the run).
- `threadKey` — conversation thread of an **internal** agent: past exchanges with the same
  agent and key are passed as history, so a follow-up question keeps its context. Without it
  every call starts from a blank page. See `agent-registry.md`, *Conversation thread*.
- The tools of an internal agent are judged by the role and grants of the rule's user
  (`tg:*` for Telegram triggers, the scheduler user for cron), without elevation.
- Internal-агент на delegate-маршруте не получает schemaCtx: list_tables/get_table_schema/list_objects отвечают SCHEMA_CTX_UNAVAILABLE — агенту доступны только инструменты, не требующие среза схемы (search_documents, semantic_search, search_code); дефект зафиксирован платформе 14.12.
- After a successful call an episodic record with the beginning of the task and the answer is
  written to shared workspace memory — unless the agent has `memory: 'off'`
  (`agent-registry.md`, *Memory mode*): for a customer-facing agent the task is somebody's
  question, and that record is read by every agent of the workspace. The write is
  fire-and-forget and cannot turn a successful delegation into an error.

A Telegram consultant in three actions (the bot's `welcomeMessage` answers `/start`, commands
do not reach intake rules):

```json
[
  { "type": "telegram_send_chat_action", "botId": 7, "chatId": "{{_chat_id}}" },
  { "type": "delegate_to_agent", "agentSlug": "client-bot", "task": "{{_message}}", "threadKey": "tg:{{_chat_id}}" },
  { "type": "telegram_send_message", "botId": 7, "chatId": "{{_chat_id}}", "message": "{{_agent_result}}" }
]
```

### run_ai_agent

`{ type: 'run_ai_agent', objId, prompt, model, systemPrompt, maxTokens,
outputReqId, streamToTelegram }` — одиночный вызов LLM, результат в
`{{_ai_result}}` (и в колонку `outputReqId` записи `objId`, если задан).
Ограничения:
- **objId обязателен**: без него действие выходит молча (триггеры без записи —
  cron, telegram — дают пустоту). С 13.12 молчаливые выходы пишут
  `env._ai_error`, и причина попадает в `error_msg` записи прогона
  (статус остаётся 'ok' — CHECK на статусе не расширяется, см. ADR 043).
- **Ошибки модели прогон не валят**: catch пишет `env._ai_error` и warn в
  журнал; колонка остаётся пустой. Гвард последующих отправок — по
  `[_ai_result]`; на пути «переменной нет» (упал вовсе) `if_else` бросает —
  прогон `error`, отказ виден в журнале прогонов.
- Без `streamToTelegram` ответ идёт одним сообщением; стриминг в чат — см.
  telegram-bots.md (работает только в приватном чате).

### send_notification_to_group

Sends a topbar notification to every member of a table whose login field is filled.

```json
{
  "type": "send_notification_to_group",
  "typeId": 313,
  "usernameReqId": 151139,
  "title": "Заказ №{{val}} готов к сборке",
  "body": "Адрес: {{req_339}}",
  "filter": { "reqId": 315, "val": "Сборщик" }
}
```

- `typeId` — table to read members from
- `usernameReqId` — column reqId that stores the Integram username
- `filter` (optional) — only notify members where `reqId == val`
- `title` / `body` — support `{{template}}` variables from the trigger context

### run_script

Execute JavaScript in an isolated V8 sandbox (`isolated-vm`).

**Action config:**
```json
{
  "type": "run_script",
  "script": "output(row['Price'] * row['Qty'])",
  "outputReqId": 123,
  "timeoutMs": 30000
}
```

**Script API:**
- `row` — record fields as `{ ID, parentId, FieldName: value, ... }` (loaded from EAV if objId is set; empty `{}` otherwise). `parentId` is the parent object ID (null for root-level records). **Do NOT declare `const row` in a script** — it shadows this global, and any read before the declaration throws `ReferenceError` (TDZ). Use another name (`const rec = ...`).
- `objId`, `typeId` — trigger record/type IDs (`null` when there is none). In `on_create` and other record triggers the script has no `ctx` — these globals and `row` are the whole context.
- `SHAPES` — a reference string listing every data-read shape below. `console.log(SHAPES)` prints it into the run log.
- `output(value)` — set return value (string)
- `setField(reqId, value)` — write to a field on the current record. **Requires objId**: a run without a record (Telegram, schedule, manual start) has nowhere to write. The value is dropped, and the run journal names the column — see `_script_field_error` below. Write to a record you know with `updateRecord(id, { fields })`; hand values to later actions through `output()`.
- `fetch(url, opts)` — HTTP request, returns `{ status, body, ok }`. **`body` is already the response TEXT** — there is no `resp.text()` / `resp.json()`; parse JSON with `JSON.parse(resp.body)`. SSRF-protected: localhost, private IPs, `.local`, `.internal` are blocked.
  - To send a file pass `opts.bodyBase64` (plain base64: no `data:` prefix, no line breaks) instead of `opts.body` — the decoded bytes are sent, up to 20 MB. Both at once, an empty string or invalid base64 is refused with `VALIDATION_ERROR` before the request.
- `ai(prompt, model?)` — LLM call (model: `"fast"` default), returns response text
- `query(typeId, opts)` — list records. Rows carry `{ id, value, parentId, typeId, order }` plus field values keyed by column NAME (`:ALIAS=` wins) AND by numeric reqId. A column named like a metadata key lands under `<name>_` (e.g. `parentId_`). Pass `opts: { reqs: '1' }` for the legacy numeric-only shape. `typeId` accepts the type NAME as well as its number. Truncation above `pageSize` (default 50, max 1000) is silent.
- `getRecord(id)` — `{ id, value, typeId, requisites: { reqId: value } }` with the same values also under column names: `rec['Статус']` works; `rec.requisites['305']` is the raw numeric-keyed map.
- `queryPage(typeId, opts)` — the same read as `query()`, but keeps the pagination metadata: `{ rows, total, page, pageSize, hasMore, nextCursor }`. Use it whenever the table may hold more rows than `pageSize` — `query()` returns a bare array and its truncation is silent. Each page bills the `query` counter.
- `createRecord(typeId, { name, fields, parentId })` — create record, returns new ID. `fields` = `{ reqId: value }`; `parentId` makes it a child record of that object (omit for root level)
- `updateRecord(id, { name, fields })` — update record fields; `name` renames the record (omit it to keep the name; an empty or non-string name is refused before the write). Returns `{ id, value, parentId }`, where `value` is the record name
- `deleteRecord(id)` — delete record
- `moveChildren(...)` — re-parent child records
- `createDocument(...)` / `listDocuments(...)` / `getDocument(...)` — documents through the documents service, with the caller's own RBAC. The two reads bill the `query` counter, the create bills `mutation`.
- `kag_search(...)` / `kag_relations(...)` — read the knowledge graph (bill `query`)
- `kag_import_entities(...)` / `kag_import_relations(...)` — **write** to the knowledge graph. Bill `mutation`. **Require the `admin` role** — the platform keeps graph import behind `requireRole('admin')` on the REST side (`POST /:db/swarm-memory/kag/import-*`), and the bridge does not widen that.
- `search_decisions(...)` — search decisions (bills `query`)
- `delegateToAgent(...)` — hand a task to an agent
- `sendTeamchatMessage(...)` — post into teamchat
- `browse(query, source?)` — search marketplace prices via browser service, returns `[{ name, price, url, source }]`. Default source: `'komus'`. Counts against the fetch rate limit.
- `console.log(...)` — captured in `logs` array

The authoritative list of bridged names is the `__BRIDGED` array in
`automations/isolated-runner.js` — a name on that list that was **not** injected
into this particular sandbox is replaced by a stub that throws
`<name>: мост не проброшен в эту песочницу`, so an unavailable bridge fails
loudly instead of reading as `undefined`.

**Raw `__`-prefixed globals are removed before the user script runs** (issue
#256, E4-parity with `workspace-tools/sandbox.js`): `executeIsolated` deletes
every `globalThis.__*` after the bootstrap IIFE has captured the references,
because a raw `ivm.Reference` called via `.apply(...)` without transfer options
crashes with the native `A non-transferable value was passed`. The removed names
are published to `globalThis.BOOTSTRAP_BRIDGES_REMOVED` — the bridge-wiring guard
test (`isolated-runner.test.js`) checks the full bootstrap-declared list against
it: present before cleanup = wired. Public helpers survive the cleanup (the
bootstrap IIFE holds them by closure); `SHAPES` survives (no `__` prefix).

**Limits:** 128 MB RAM; 30 query / 50 mutation / 50 fetch / 10 AI / 20 agent /
50 teamchat calls per execution (`SANDBOX_PROFILES.automation` in
`utils/sandbox-profiles.js`).

**The timeout is the caller's, and 60 s is only one caller's default.**
`executeIsolated` takes `timeoutMs` and falls back to the profile's 60 s only
when the caller passes nothing; **it does not cap the value from above**. The
three callers differ:

| Caller | Timeout it passes |
|--------|-------------------|
| `execution.js` (`run_script` action) | `action.timeoutMs`, defaulting to 60 s |
| `batch.js` (batch run) | `scriptAction.timeoutMs`, defaulting to **300 s** |
| `ai/agent/index.js` (the `run_script` tool) | `Math.min(payload.timeoutMs \|\| 60000, 60000)` — hard 60 s ceiling, the only path that clamps |

**Environment variables set after execution:**
- `_script_result` — `null` on error (explicitly set — comparisons against it refuse per the TD-075 rule, `[_script_error]` stays available for optional branching)
- `_script_logs` — joined log lines (only set when logs exist)
- `_script_error` — error message (only set on failure; `_script_logs` is NOT set when error occurs, `_script_result` is `null`)
- `_script_field_error` — the run has no record, so `setField()` values or a non-empty `outputReqId` result were not written. Names the columns, never the values. The script itself did not fail: `_script_error` stays unset, the run stays `ok`, the reason goes to `error_msg` (ADR 043)

**Ref columns — read and write (PM-645):**

- Read (`query`/`queryPage`): a ref cell is the string `"id:Имя"` — e.g. `"408:ООО РоботехПро"`. The numeric id is always the part before the FIRST colon, so `String(v).split(':')[0].trim()` is a safe id extraction even when the record name itself contains colons. Формат приходит в обоих режимах `reqs`.
- Read (`getRecord`): ref cell is the RAW numeric id (`"408"`) — `getRecord` не резолвит имена; для формы «id:Имя» используйте `query`.
- Write (`updateRecord`/`createRecord`): pass the numeric id — `680` or `'680'` (the bridge stringifies every field value, both forms are identical). A display form like `"АО МикроСенс (id:395)"` or a bare name is NOT resolved here: `parseInt` fails and the column is skipped silently. Writing by name is available on the AI-tool path (`create_object`/`update_object`), not in the sandbox.

**Retries (PM-644):** a BullMQ retry resumes from the checkpoint of the last fully successful action. A run_script whose script failed does NOT advance the checkpoint — the retry re-runs the script, and actions AFTER it re-run too (a telegram_send_message/send_email below a failed script can fire again on retry — same semantics as any thrown action). Script errors are prepended to the run error, never overwritten by a later action's error.

**AI/MCP tool:** Also available as `run_script(script, typeId, objectId?, timeoutMs?)` tool (TIER_HIGH, requires confirmation).

### run_server_function

Call a codespace server function — a file `api/<fn>.js` in a workspace git repository. This is how repo code is put on a schedule: before this action, `executeServerFunction()` had a single caller, `POST /:db/portal/api/fn/:repo/:name`, so functions ran only in response to an HTTP request from the portal.

**Action config:**
```json
{
  "type": "run_server_function",
  "repo": "monitoring",
  "fn": "check-sources",
  "args": { "org": "{{req_501}}" },
  "resultVar": "mon",
  "idempotencyKey": "daily-{{today}}",
  "idempotencyMinutes": 1
}
```

- `repo`, `fn`, `idempotencyKey` and every string value in `args` go through normal `{{...}}` template resolution.
- The function runs under the automation's user with `role: 'admin'` and `source: 'automation'`.

**Sandbox:** identical to the portal path — `codespace/server-fn-executor.js`. 64 MB, 15 s (5 s when the function declares no capabilities), capabilities declared by a `// capabilities: query, fetch` comment inside the function file. This action declares no limits of its own; see ADR-023.

**Idempotency (on by default):** the unit is `repo + fn + args + record`, stored in `_v2_automation_cooldowns`. Within `idempotencyMinutes` (default `1`) the same invocation runs once. Set `0` to disable.

> Keep `idempotencyMinutes` **below the schedule interval** — a larger value silently skips runs.

The claim is taken by a single `INSERT ... ON CONFLICT DO UPDATE ... WHERE last_fired_at < NOW() - interval RETURNING`, so concurrent runs cannot both win. **A failed call releases its claim**, so the next scheduled run retries — the guard cannot latch shut after an outage. There is no session-scoped lock, so a claim left by a crashed process expires with the window instead of wedging every later attempt (the failure mode fixed in `create_cdek_shipment`).

**Environment variables set after execution:**
- `{{_server_fn_skipped}}` — `'1'` when the call was suppressed as a duplicate
- `{{_server_fn_error}}` — error message on failure
- `resultVar` — JSON-encoded return value on success

### telegram_send_media

Медиа в Telegram: голосовое (текст → Piper TTS → ffmpeg OGG; без ffmpeg — WAV документом), видео готовой джобы video-engine ({{_video_job_id}} — после действия run_video_job), файл по URL. chatId/text/caption принимают {{переменные}}.

```json
{
  "type": "telegram_send_media",
  "kind": "voice",
  "botId": 42,
  "chatId": "{{req_501}}",
  "text": "Итоги совещания: {{req_328}}",
  "caption": "",
  "videoJobId": "",
  "fileUrl": "",
  "resultVar": "tgMsg"
}
```

- `kind` — `voice` | `video` | `document`; по умолчанию `voice` (UI показывает `voice` и может не сохранить kind).
- `voice`: `text` синтезируется Piper'ом, PCM упаковывается в OGG через ffmpeg; при недоступном ffmpeg голосовое уходит как WAV-файл документом.
- `video`: `videoJobId` — id джобы video-engine, отправляется её `resultFile`.
- `document`: `fileUrl` — файл скачивается и отправляется как документ.
- `botId` опционален — иначе берётся `ctx._tgBotId`.

**Environment variables set after execution:**
- `{{_tg_media_message_id}}` — id отправленного сообщения (не выставляется при неудаче)
- `{{_tg_media_error}}` — причина неудачи

### create_document

Документ воркспейса из markdown (markdownToBlocks → documents service). Протокол совещания появляется на портале документом. Владелец: `user.id` контекста или `created_by` автоматизации (иначе отказ — документ без владельца невидим никому).

```json
{
  "type": "create_document",
  "title": "Протокол {{NOW}}",
  "markdown": "{{_script_result}}",
  "resultVar": "docId"
}
```

**Environment variables set after execution:**
- `{{_document_id}}` — id созданного документа (не выставляется при неудаче)
- `{{_document_error}}` — причина неудачи (`empty markdown`, `markdown too large`)

`created_by` автоматизации — ЧИСЛОВОЙ id пользователя (не username): owner
документов integer, строка-username даёт отказ INSERT, документ молча не
создаётся; с 13.12 строка резолвится через `_v2_users` (username ИЛИ email),
не найденный username → `env._document_error = "owner not found: …"`.

### run_video_job

Постановка джобы video-engine. Два входа:
- `scenario` (объект или JSON-строка с {{переменными}}) — готовый сценарий (steps[] для screencast или `{mode:"manim", sections[]}`);
- `description` (текст с {{переменными}}) + `kind` (`screen` по умолчанию | `manim`) — сценарий соберёт planner; если задан `scenario`, он побеждает, planner не вызывается.

Не ждёт рендер: jobId в {{_video_job_id}} / {{resultVar}}, статус и mp4 — маршруты /video-engine/jobs/:id. Отказ (в т.ч. planner): {{_video_job_error}} (`planner: …` при отказе генерации). Подробности родов сценария — backend/docs/modules/video-engine.md.

### update_related_records

Declarative cross-table update. Traverses child records, matches refs, updates a numeric field in a target table. Declarative alternative to `run_script` for patterns like inventory deduction.

```json
{
  "type": "update_related_records",
  "childTypeId": 315,
  "matchRefReqId": 381,
  "targetTypeId": 312,
  "targetMatchReqId": 379,
  "targetFieldReqId": 351,
  "sourceFieldReqId": 361,
  "operation": "subtract"
}
```

- `childTypeId` — child table type (e.g. Order Items)
- `matchRefReqId` — ref column in child pointing to the shared entity (e.g. Product)
- `targetTypeId` — target table (e.g. Inventory)
- `targetMatchReqId` — ref column in target pointing to the same entity (e.g. Product)
- `targetFieldReqId` — numeric field to update (e.g. Stock)
- `sourceFieldReqId` — numeric field in child used as the value (e.g. Quantity)
- `operation` — `subtract` | `add` | `set`

Writes go through `bus.emit('object.updated')` — triggers webhooks, graph, audit.

### `reconcile_cdek`

Periodic CDEK status reconciliation. Polls CDEK API for orders with UUID in non-terminal statuses, updates EAV when CDEK reports delivery or arrival at the pickup point.

**Config:**
| Field | Type | Description |
|-------|------|-------------|
| `connectorId` | integer | ID of the CDEK connector record (type=cdek) |
| `resultVar` | string? | Optional env variable to store result stats |

**Trigger:** `schedule` with cron (recommended: once daily `0 6 * * *`)

**Result:** `{ checked, updated, skipped, errors }`

**Status mapping:** Uses `RECONCILE_STATUS_MAP` from `cdek/actions.js` (subset of `CDEK_STATUS_MAP` — only terminal/significant statuses):
- `DELIVERED` → `Доставлен`
- `ACCEPTED_AT_PICK_UP_POINT` («Принят на склад до востребования») → `В пункте выдачи`
- `POSTOMAT_POSTED` («Заложен в постамат») → `В пункте выдачи` — at a postamat `ACCEPTED_AT_PICK_UP_POINT` lasts minutes, a daily run lands on this code
- No return mapping: `RETURNED_TO_SENDER_CITY` does not exist, and `RETURNED_TO_SENDER_CITY_WAREHOUSE` also shows up mid-route on shipments delivered later; `Отменён` is terminal, a false match could not be undone
- Setting `В пункте выдачи` also writes the pickup point address to the connector's `pvzFactReqId` (details — `connectors.md`, «Status reconciliation»)
- The CDEK status is the latest entry of `entity.statuses` by `date_time`, not the last array entry (the API lists them newest first)
- All other CDEK statuses → skipped (already mapped as В доставке by webhook)

**Idempotency:** Skips orders whose status already matches CDEK. Safe to run multiple times.

**Example automation:**
```json
{
  "trigger": { "type": "schedule", "cron": "0 6 * * *" },
  "actions": [{ "type": "reconcile_cdek", "connectorId": 1003351 }]
}
```

## Template Variables

Action fields (value, message, requisites values, parentId) support `{{variable}}` placeholders resolved at runtime via `resolveVal()`. Keys are env variable names: `{{id}}`, `{{val}}`, `{{typeId}}`, `{{req_N}}` for field N, `{{_raw_req_N}}`, `{{_script_result}}` / `{{_script_logs}}` / `{{_script_error}}` after a run_script action, `{{NOW}}`, `{{TODAY}}`, `{{NOW_ISO}}`, `{{TODAY_ISO}}`, `{{created_by}}`. A numeric-only placeholder (`{{5}}`) also resolves to field 5's value when that field exists. An unknown key silently becomes an empty string.

| Variable | Description |
|----------|-------------|
| `{{id}}` | Trigger object ID |
| `{{val}}` | Trigger object display name |
| `{{typeId}}` | Trigger object type ID |
| `{{parentId}}` | Trigger object parent ID |
| `{{created_by}}` | Username who created/updated the object |
| `{{req_NNN}}` | Value of field with reqId=NNN on the trigger object |
| `{{NOW}}` | Текущие дата и время по Москве, `ДД.ММ.ГГГГ, ЧЧ:ММ` (e.g. `09.05.2026, 19:54`). Не ISO. |
| `{{NOW_ISO}}` | Текущий момент в ISO 8601 (e.g. `2026-05-09T19:54:02.752Z`), подставляется без форматирования — для сравнений и API |
| `{{TODAY_ISO}}` | Текущая дата в ISO (`ГГГГ-ММ-ДД`) — по UTC: с 00:00 до 02:59 МСК это «вчера» |
| `{{TODAY}}` | Текущая дата по Москве, `ДД.ММ.ГГГГ` (e.g. `09.05.2026`). Не ISO. |
| `{{_trigger_user}}` | Username of the user who triggered the event |
| `{{_trigger_email}}` | Email of the user who triggered the event |
| `{{body_*}}` | Webhook body fields (for `on_webhook` triggers, e.g. `{{body_status}}`) |
| `{{metric}}`, `{{value}}`, `{{source_id}}`, `{{ts}}` | Metric context (for `on_metric_threshold`/`on_metric_silence` triggers) |
| `{{silence_minutes}}` | Minutes since the metric was last seen (for `on_metric_silence` triggers) |
| `{{doc_id}}`, `{{doc_title}}`, `{{doc_action}}`, `{{doc_status}}` | Document context (for `on_document` triggers) |
| `{{file_id}}`, `{{file_object_id}}`, `{{file_status}}`, `{{file_error}}`, `{{file_name}}` | File context (for `on_file_processed` triggers; empty fields come through as `''`) |
| `{{memberUserId}}`, `{{memberEmail}}`, `{{memberRole}}`, `{{workspaceSlug}}`, `{{meta}}` | Member context (for `on_member_joined` triggers; `meta` is a JSON string) |

Built in `buildEnv()` (`automations/helpers.js`). Available in all action types.

**Тайминг:** env собирается ОДИН раз на СТАРТЕ прогона (worker.js перечитывает
свежие данные записи) и НЕ обновляется между действиями: колонка, которую
заполнил ПРЕДЫДУЩИЙ шаг того же прогона (`run_ai_agent` → `outputReqId`),
через `{{req_N}}` в следующем действии видна ПУСТОЙ. Между шагами живут
только resultVar-переменные — `{{_ai_result}}`, `{{_agent_result}}`,
`{{_script_result}}`. Condition правила считается из того же env на старте
прогона (worker.js целенаправленно перечитывает данные свежими — не по снимку
постановки в очередь; execution.js строит env и condition из одного ctx).
Подробно — ADR 043.

## Condition

Optional filter on the trigger event. Two modes:
- `formula`: expression using `[FieldName]` column references
- `ai`: LLM evaluates a prompt with object context

`{{…}}` в формулах не поддерживается (tokenizer) — только `[имя]`;
null/неизвестная переменная бросает отказ (прогон error), а не «false».

In `ai` mode the check first tries the workspace's Jev decision model
(`settings.ai.decision.enabled` + secret `JEV_API_KEY`): a single noul call
(`p ≥ 0.5 → pass`), ~200 ms instead of a full chat completion. Any Jev failure
(disabled, no key, HTTP/timeout) falls back to the `aiService.chat` "да/нет"
call; a chat failure still answers `false` (default-deny, unchanged).

**The `formula` mode is not the bare formula engine — it goes through
`evalCondition` (`automations/helpers.js`), which is deliberately stricter and
**throws** rather than answering "no".** Four cases raise:

| Case | Message |
|------|---------|
| Empty expression | `выражение не задано` |
| `[Имя]` with no such variable in the environment — or a variable whose value is `null`/`undefined` (no value is no variable) | `в окружении нет переменной «…»` |
| Expression does not parse | `выражение «…» не разбирается — …` |
| A comparison against a non-numeric value (`>`, `<`, …) | `сравнивает нечисловое значение` — for a string use `==` or a `switch` action |
| Parsed but yielded nothing (division by zero, unknown function) | `разобрано, но не дало значения` |

**A throw is a failed run, not a skipped one.** `execution.js` catches it,
writes the run as `status: 'error'` with the message, and returns
`{ ok: false, error }`. Only a cleanly computed falsy value (`0`, `'0'`,
`false`, `''`) is logged as `skipped`. The distinction is the point: "did not
match" and "is broken" must not read alike in the run log — a mistyped field
name used to look like an automation that had worked and decided not to fire.

The same function backs the `if_else` action, under the label `if_else`.

## Worker (`worker.js`)

BullMQ consumer on `automations` queue (concurrency 10). Executes actions in sequence. On failure, retries with exponential backoff. Only a run with status `error` is retried: an `ok` run may carry the reason of a silent refusal in `error_msg` (ADR 043), its actions are done and the job completes. Results written to `_v2_automation_runs`. Error message from failed actions is captured and passed to `logRun()` as `status: 'error'`.

**Context carried through the queue.** The job payload and the worker's
`runCtx` are both built by hand, so a field must be added in **both** places or
it silently disappears between enqueue and execution. Telegram context goes
through `pickTelegramCtx()` / `buildRunCtx()` (exported from `worker.js`) for
exactly that reason — `runCtx` is what reaches `buildEnv`, and therefore the
`{{...}}` template vars.

The two callers want opposite defaults for absent keys. The payload passes
`fillMissing: true` — `undefined` vanishes in the Redis JSON round-trip, `null`
survives. `runCtx` omits them: `buildEnv` gates the command block on
`_tgCommand !== undefined`, so a null there would hand every non-Telegram
automation a set of empty `_command` / `_args` vars.

**The acting user goes through with `role` and `grants`.** They are part of the
serialized `ctx.user`: without them every permission check on the worker side
resolves to `BARRED`, so an action that writes a file (`telegram_download_file`)
or touches a guarded table fails with 403 — but only when Redis is up, since the
in-process path passes the user object as is. A job with no user at all falls
back to `queue-worker` with admin rights, which made the truncated-user case
strictly worse than the missing-user one.

⚠ This makes both paths behave the same, and that exposes an older decision:
`dispatchers.js` builds the acting user for a Telegram trigger with a hardcoded
`role: 'admin'` (`:175`, `:260`), and `repoGrant` grants `WRITE` to that role.
So anyone who writes to the bot drives file writes with administrator rights —
through the queue as well now, not only in-process. The queue used to block this
by accident, not by design. Narrowing it means giving the Telegram acting user a
role of its own, and that is a separate change.

Таблица выше — про `evalCondition` (действие `if_else`, formula-режим ИИ-условия). У ПРАВИЛА автоматизации пустое `condition.expr` — не ошибка: условие пропускается, `pass = true`, действия выполняются (API сохраняет пустую строку по умолчанию).

Cron automations: registered with BullMQ as recurring jobs. Sync'd on `automation.saved/deleted` events. `syncCronJobs()` runs on startup — iterates ALL workspaces, reads `_v2_automations` with `active=TRUE` and `trigger.type='schedule'`, registers repeatable jobs. Orphaned jobs removed.

### Scheduler user

Cron- и Telegram-прогоны исполняются от dispatcher-пользователя `{ username: 'scheduler' | 'tg:<fromUsername||chatId>', grants: {} }` с ролью из поля `run_as_role` (NULL → legacy `admin`; неизвестное значение — fail-closed в `editor`; см. «Run-as Role»). `grants: {}` означает: bridge-проверки грантов для не-admin ролей отклоняют доступ к таблицам — мосты `query`/`getRecord` editor-правилу отвечают «No read access to this type»; работают только действия, не читающие таблицы через мосты. Дефект видимости editor-правил ведётся в PM ai2o #1020.

### Stalled jobs

When the integram process restarts, active BullMQ jobs from the previous worker become "stalled" — they occupy worker slots but never complete. If many workspaces have schedule automations that fail (e.g. grants bug), stalled jobs accumulate and block all 10 worker slots.

**Automatic cleanup:** `initAutomationsWorker()` cleans stalled jobs on startup — any active job older than 2 minutes is moved to failed and purged before the new worker registers. This prevents stalled jobs from blocking production cron after pm2 restart.

## Listeners (`listeners.js`)

Subscribes to event bus:
- `object.created` → enqueues `on_create` automations. Emitted by: REST object create, AI agent `createObject`, connector import (new record)
- `object.updated` → enqueues `on_update` automations. Emitted by: REST object update, AI agent `updateObject`, connector import (existing record with changed field values). Script button writes go through REST `PATCH /objects/:id` from the browser, so they emit `object.updated` normally.
- `object.deleted` → enqueues `on_delete` automations
- `object.created` with `source: 'form'` → enqueues `on_form_submit` automations (matched via `on_create` + `ctx.source === 'form'`)
- `approval.resolved` → resumes suspended `request_approval` actions
- `member.joined` → enqueues `on_member_joined` automations. Emitted by: invite-link acceptance (`acceptInvitation`, after the membership transaction commits)
- `automation.saved/deleted` → syncs cron schedule with BullMQ

## Idempotency

`X-Idempotency-Key` header supported on POST. Cached results served for 30 seconds.

## DB Tables

- `_v2_automations` (per-workspace) — automation definition, trigger, condition, actions (JSONB). Column `is_system BOOLEAN` marks automations seeded by the system at workspace creation (informational only — user can edit/delete freely).
- `_v2_automation_runs` (per-workspace) — execution log: status, output, error, duration
- `_v2_automation_cooldowns` (per-workspace) — PK `(automation_id, cooldown_key)`, `last_fired_at`. Backs both the metric-trigger cooldowns (`on_metric_threshold` / `on_metric_silence`) and the `run_server_function` replay guard.

## System Automations

Two automations are seeded automatically at workspace creation via `seedSystemAutomations()`:

| Name | Trigger | Purpose |
|------|---------|---------|
| AI-анализ данных | `ai_analysis` cron `0 3 * * *` | Nightly LLM analysis of all tables, generates insights |
| Здоровье автоматизаций | `schedule` cron `0 4 * * *` | Checks for active automations that haven't fired in 14+ days |

`is_system = true` automations show a "Системная" badge in the UI. Users can delete them and restore via `POST /seed-system` (or the button in WorkspaceEdit → AI tab). `seedSystemAutomations()` is idempotent — skips automations whose name already exists with `is_system=true`.

**System automations are created with `active = FALSE` by default** — they are opt-in. The workspace owner must explicitly enable them. This prevents LLM workload from running in every workspace without consent.

Existing workspaces that were created before this change will simply not have system automations at all — nothing to worry about.

## ai_analysis → agent_memory (vector recall)

After generating insights, `runAiAnalysis()` writes each one to `agent_memory` via `swarmWrite`:

```
agent_id     = '$shared'          ← found by all agents via hybridSearch
scope        = 'shared'
key          = 'insight:<dismissed_type_key>:<timestamp>'
value        = '<headline>. <reasoning>'
tags         = ['scan', 'ai_analysis', 'source_type:<typeId>']
temporal_type = 'permanent'
```

`swarmWrite` handles semantic deduplication automatically (cosine threshold 0.85 + LLM ADD/NOOP/UPDATE decision). Insights are recalled by the agent via `recallFacts()` without any extra code — they appear in the agent's memory context when the question is semantically related.
