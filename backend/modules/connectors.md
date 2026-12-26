# Module: connectors

**Path:** `src/api/v2/modules/connectors/`
**Files:** `router.js`, `service.js`, `presets.js`, `config-validation.js`, `odata-1c.js`, `order-items-parser.js`, `cdek/`, `pochta/`, `smsru/`
**Base URL:** `/api/v2/:db/connectors/...`
**Auth:** JWT required. Create/update/delete: `admin`. Run: `editor`. List/get: any.

## Purpose

Integrations with external HTTP APIs. Each connector has a JSONB config describing the API endpoint, authentication, field mappings, and import rules. Execution fetches data from the external API and creates/updates EAV objects. Connectors run synchronously (up to 10 minutes per request).

## Storage layout

Коннектор — две строки EAV:

- контейнер: корневая запись `(up=1, t=0, val=<имя>)`. `t=0` — generic-тип:
  сканы по типу его не отдают (фильтр `a.t = ?`), а `up=1` выводит его из
  подзапроса маркеров в `objectWhere` (`shared/sql-guards.js`) — без этого
  дочерний конфиг невидим `query(226)`/`list_objects` (PM-493);
- конфиг: ребёнок `(up=<id контейнера>, t=226 /* TYPE.CONNECT, константа
  глобальная */, val=<JSON>)`.

Модульные читатели (`listConnectors`, `getConnector`, `executeConnector`) ищут
коннекторы только по паре «контейнер + конфиг-ребёнок t=226» — `up`/`t`
контейнера не читают. Коннекторы, созданные до 16.09.2026, переводит
`backend/scripts/fix-connector-markers.mjs` (холостой прогон по умолчанию).

Маска конфиг-строки стоит на МОДЕЛЬНЫХ дверях, а НЕ в объектной службе
(ревью #475): песочница — `getRecord`/`query`/`queryPage` автоматизаций
(`automations/isolated-runner.js`) и серверных функций
(`codespace/server-fn-executor.js`) — вызывает `getObject`/`listObjects`
службы напрямую и читает конфиг КАК ЕСТЬ; на проде так живут семь
серверных функций (CDEK: cdek-calculate, cdek-config, cdek-pvz,
cdek-shipment, cdek-track-refresh; UDS: notify-client, uds-catalog-watch).
Маскируются значения `[конфиг коннектора]` только двери, за которыми человек
или модель: REST-роутер (`GET /objects`, `GET /objects/:id` —
`objects/router.js`) и ИИ-инструменты (`get_object`, `list_objects` в
`ai/agent/tools/objects.js`; `export_data` идёт через `list_objects`, и
CSV-колонки — алиасы реквизитов, значение строки попадает только в замаскированный
`name`). Предикат один для всех дверей — `isConnectorConfigRow` в
`objects/connector-config-mask.js`, СТРУКТУРНЫЙ (t=226 И родитель — ОБЪЕКТ
ДАННЫХ, `up ≠ 0`; контейнер — частный случай, коннектор может быть создан и
записью таблицы, как «UDS Заказы» в «Интеграции» usadba-3): маска намеренно НЕ
по одному t=226 — в a2025 и kval это живой тип «EXECUTE», определения типов
(`up = 0`) не маскируются. В областях, где 226 — живой тип (a2025, kval),
записи этого типа под родителями-объектами теперь показываются маской —
проверить при жалобах. Контракт: легитимные читатели конфига — двери модуля коннекторов
(`GET /connectors/:id`, `get_connector` — санитизированным,
`getConnectorRawConfig` — сырым для запуска) и песочница. Песочница пока
читает конфиг как есть; закрывается вместе с дверью ключа для CSF (своя
область, роль функции).

Обратный путь закрыт тем же договором (ревью #475): запись, РАВНАЯ маске,
у конфиг-строки и у реквизита 226 родителя (контейнер или запись) — «без изменений»
(`restoreMaskedConfigNodes` в `objects/connector-config-mask.js`), у
секретных колонок (Secret 130, PWD 6, имя «пароль/token/ключ…» —
`secret-mask.js`) — `restoreMaskedSecrets` в `objects/service.js`; оба
стоят в `updateObject`, до `saveRequisites` (покрывают REST-правку, окно
правки строки и `update_object`). Не равная маске — пишется как прислана.

## Endpoints

| Method | Path | Role | Description |
|--------|------|------|-------------|
| GET | `/connectors` | any | List connectors |
| POST | `/connectors` | admin | Create connector |
| GET | `/connectors/presets` | any | List built-in preset configs |
| GET | `/connectors/:id` | any | Get connector |
| PATCH | `/connectors/:id` | admin | Update connector config |
| DELETE | `/connectors/:id` | admin | Delete connector |
| POST | `/connectors/:id/run` | editor | Execute connector (fire-and-forget, tracks progress via notification) |
| POST | `/connectors/:id/discover` | admin | Discover OData schema from connector's configured URL |
| POST | `/connectors/cancel` | editor | Cancel a running connector by `notifId` |

## Connector Config Structure

```json
{
  "url": "https://api.example.com/data",
  "method": "GET",
  "auth": { "type": "bearer", "token": "{{TOKEN}}" },
  "headers": {},
  "params": { "company": "{{COMPANY_ID}}" },
  "pagination": { "type": "page", "pageParam": "page", "limitParam": "limit", "location": "body" },
  "mapping": { "response.path": reqId, ... },
  "targetTypeId": 123,
  "incremental": { "cursorField": "updatedAt", "cursorParam": "updatedAfter" },
  "incrementalMode": "stop-when-seen",
  "writeMode": "upsert"
}
```

### Auth formats

- `{ "type": "bearer", "token": "..." }` — `Authorization: Bearer <token>`
- `{ "type": "basic", "username": "...", "password": "..." }` — `Authorization: Basic <base64>`
- `{ "type": "basic", "credentials": "login:password" }` — single interpolatable credentials string
- `{ "type": "apikey", "header": "X-Api-Key", "value": "..." }` — custom header
- `{ "type": "google_service_account", "credentials": "{{service_account_json}}" }` — Google OAuth2 JWT flow. Signs a JWT (RS256) with the private key from the Service Account JSON, exchanges it for an access_token at `https://oauth2.googleapis.com/token`. Token cached in memory with 1-min early-refresh buffer (~59 min effective lifetime). Scopes: `documents`, `spreadsheets`, `drive`.

### Interpolation

**Secrets on read and write-back.** `GET /connectors/:id` returns the full config only to owner/admin (R26 — the connector editor writes it back); everyone else gets it sanitized (`stripSecretValues`: secret-named keys, and an auth form with `type` from `CONNECTOR_AUTH_TYPES` is cut whole to `{}`). The AI tool `get_connector` (MCP and the platform agent) returns the sanitized config to **every** role — its answer goes into a model's context. Writing back: `updateConnector` merges the incoming config into the stored one (PM-1021, `preserveSecrets`) and treats a node that came back exactly in its sanitized form (e.g. `auth: {}`) as unchanged (`restoreSanitizedNodes`), so a config read without secrets and saved whole keeps its auth; `null` still deletes. Execution reads the stored config directly (`getConnectorRawConfig`) and is not affected by either.

`{{VAR}}` placeholders in `url`, `headers`, and `params` are substituted from `config.params` at runtime. This lets templates define connector shapes without hardcoding secrets — tokens are filled via `POST /workspaces/:slug/fill-connector-tokens`.

**Official door for server-side code.** The sandbox bridge `connectorConfig(id)` (server functions and automations of the caller's own workspace; `id` — the connector object, not its config row) returns exactly what `getConnectorRawConfig` returns — the raw execution config with secrets. It exists because workspace-admin code legitimately executes connectors and needs the same data the executor reads; the model doors stay masked — the bridge is deliberately absent from `CAPABILITY_BRIDGES`, so no AI-declared capability grants it (`get_connector` keeps returning the sanitized config).

### Incremental sync

`incremental: { cursorField, cursorParam }` — enables cursor-based incremental sync:
- `cursorField` — JSON path in each fetched item to read the cursor value (e.g. `"updatedAt"`)
- `cursorParam` — query param name to pass the cursor to the API (e.g. `"updatedAfter"`)
- Cursor state persisted in `_v2_connector_state` per connector
- Pass `fullResync: true` in run body to clear the cursor and fetch all data
  - `fullResync` also disables `incrementalMode: "stop-when-seen"` — pagination runs to the end instead of stopping at the first page without new records. Without an `incremental` block the flag changes nothing (there is no cursor).

`incrementalMode: "stop-when-seen"` — stops pagination early when an entire page contains only already-known records (no new inserts). Useful for APIs that return newest-first.

**Ошибки источника (PM-1022):** не-2xx ответ страницы (401/403/429/5xx) — ошибка прогона с HTTP-кодом и началом тела; пустой 2xx — легальный успех «0 записей».

### Write mode

`writeMode` controls how existing records are handled during import:

- `"upsert"` (default) — update existing records matched by `idField`, create new ones if not found
- `"append"` — always create new records, never update existing ones

### Body-based pagination

Set `pagination.location: "body"` for APIs that accept pagination params in the JSON request body (e.g. Ozon v3). When set, pagination params (`cursorParam`, `pageParam`, `limitParam`) are merged into the body JSON on each page request instead of being appended to the query string.

### Detail fetching (per-item)

When a list API returns only summary data, use detail fetching to call a secondary URL per item:

| Field | Type | Description |
|-------|------|-------------|
| `detailUrl` | string | URL template for per-item detail fetch (e.g. `https://api.example.com/items/{{id}}`) |
| `detailIdField` | string | Field in the list item to substitute into `detailUrl` (default: `idField`) |
| `detailDataPath` | string | Dot-path to extract from the detail response |
| `detailDelay` | int (ms) | Delay between detail requests to avoid rate limiting |

Detail data is merged with the list item before mapping is applied.

### Field-level `skipIfExists`

When a field mapping object has `"skipIfExists": true`, the connector will **not** overwrite existing field values on update. New records still get the field written. Use when multiple data sources feed the same table and one source is more authoritative (e.g. UDS fills sum/address accurately; Sheets should not overwrite them).

```json
{
  "sum": { "reqId": 340, "skipIfExists": true },
  "address": { "reqId": 339, "skipIfExists": true }
}
```

### CSRF flow (SAP)

Set `csrfFlow: true` for SAP APIs that require x-csrf-token preflight. On POST/PUT/PATCH requests, the connector first sends a HEAD/GET to fetch the CSRF token, then includes it in the mutation request.

## Execution Flow

1. Router creates "running" notification, registers `AbortController`, returns immediately with `{ status: 'running', notifId }`
2. `service.executeConnector()` runs in the background: fetches data from external API, applies field mapping, creates/updates EAV objects
3. For each **newly created** object: `bus.emit('object.created', ...)` fires via `sideEffect` — triggers `on_create` automations (e.g. Telegram notifications)
4. For each **updated** object where at least one field value actually changed: `bus.emit('object.updated', { changedReqIds })` fires — triggers `on_update` automations (e.g. status change notifications). Old vs new value is compared per field; no event if nothing changed.
5. On completion or error, router updates the notification to "done", "error", or "cancelled" (on abort)
5. `AbortController` enables mid-run cancellation via `POST /connectors/cancel`

## Presets

Static JSON configs for common integrations. Returned by `GET /connectors/presets`.

Available presets: `1c_odata`, `1c_http`, `1c_product`, `sap_rest`, `uds`, `uds_partner`, `moysklad`, `scada_rest`, `bitrix24`, `bitrix24_product`, `wildberries`, `amocrm`, `hhru`, `tbank`, `ozon`, `google_sheets_read`, `google_sheets_append`, `google_docs_create`, `cdek`, `pochta`, `vk_market`, `sms_ru`, `alfabank`.

**ADR-016 Object Layer presets:**
- `1c_product` — 1C Nomenklyatura import to canonical Product
- `bitrix24_product` — Bitrix24 catalog products to canonical Product

**Google Workspace presets** (`google_sheets_read`, `google_sheets_append`, `google_docs_create`) use `auth.type = "google_service_account"`. Require a Service Account JSON from Google Cloud Console with the target spreadsheet/document shared with the service account email.

## CDEK Submodule (`cdek/`)

Special handling for CDEK (Russian courier) API v2: delivery cost calculation, shipment creation, and webhook-based status tracking.

**Files:** `token.js` (OAuth2), `client.js` (API wrapper), `actions.js` (business logic), `router.js` (CRM routes)

### Authentication

OAuth2 client credentials flow. Base URLs:
- Production: `https://api.cdek.ru/v2`
- Test: `https://api.edu.cdek.ru/v2`

Token cached per `clientId:testMode`, refreshed 60s before expiry.

### CRM Routes

| Method | Path | Role | Description |
|--------|------|------|-------------|
| POST | `/:db/cdek/shipment` | editor | Create CDEK shipment from order |
| GET | `/:db/cdek/points?city=<code>` | editor | List pickup points by city code |
| GET | `/:db/cdek/label/:orderId` | editor | Download barcode label PDF for shipment |

### Portal Routes (in `portal/router.js`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/:db/portal/api/delivery/calculate` | none (rate-limited) | Calculate tariffs for checkout |
| POST | `/:db/portal/api/cdek/webhook/:secret` | secret validation | Receive CDEK status webhook |

### Webhook auto-registration

When a CDEK connector is created or updated (`type: 'cdek'`), `autoRegisterCdekWebhook()` is called as a side-effect. It registers the webhook URL `{PUBLIC_URL}/api/v2/{db}/portal/api/cdek/webhook/{webhookSecret}` with CDEK API. Requires `PUBLIC_URL` env var.

### Webhook status mapping (`handleWebhook`)

When `ORDER_STATUS` webhook arrives, maps CDEK status codes to Integram order statuses if `orderStatusReqId` is set in connector config:

| CDEK code | Integram status |
|---|---|
| ACCEPTED, RECEIVED_AT_SHIPMENT_WAREHOUSE, READY_FOR_SHIPMENT_IN_SENDER_CITY, TAKEN_BY_TRANSPORTER_FROM_SENDER_CITY | 🚚 В доставке |
| ACCEPTED_AT_PICK_UP_POINT («Принят на склад до востребования»; кода READY_FOR_PICKUP у СДЭК нет), POSTOMAT_POSTED («Заложен в постамат») | 📍 В пункте выдачи |
| DELIVERED | ✅ Доставлен |

Codes are the ones the live API sends (29 usadba-3 shipments, 2026-11-06); the official SDK `cdek-it/sdk2.0` still lists `RECEIVED_AT_SENDER_WAREHOUSE` and has no postamat codes. There is no return mapping on purpose: `RETURNED_TO_SENDER_CITY` does not exist, and the real `RETURNED_TO_SENDER_CITY_WAREHOUSE` («Возвращен на склад отправителя») also shows up mid-route on shipments that are delivered later. «Отменён» is terminal — neither the webhook nor reconciliation moves an order out of it, so a false match could not be undone.

**Connector config fields:**
- `clientId`, `clientSecret` — CDEK API credentials
- `testMode` — use edu.cdek.ru instead of api.cdek.ru
- `webhookSecret` — secret for webhook URL validation
- `senderCity`, `senderAddress` — origin for shipments
- `defaultTariffCode` — tariff for shipment creation
- `ordersTypeId` — EAV type ID of orders table
- `trackingReqId`, `cdekUuidReqId`, `cdekNumberReqId` — tracking fields
- `orderStatusReqId` — ref column for status; resolved to lookup record ID
- `pvzFactReqId` — pickup point address field. The webhook writes `attributes.location.address` on `ACCEPTED_AT_PICK_UP_POINT`; reconciliation writes the point's address from `GET /orders/{uuid}` when it sets «📍 В пункте выдачи» (see below)
- `weightReqId`, `lengthReqId`, `widthReqId`, `heightReqId` — dimension fields for shipment creation
- `recipientNameReqId`, `recipientPhoneReqId`, `recipientAddressReqId`, `recipientCityReqId` — recipient fields
- `newStatusId`, `sourcesTypeId`, `sourceReqId`, `clientsTypeId`, `clientReqId`, `clientPhoneReqId` — Telegram bot new-order flow (`/new` → name → phone → address → source button `nos`): the status record set on creation, the sources table and the order's source column, the clients table, the order's client column and the client's phone column. Together with `ordersTypeId`, `orderStatusReqId`, `recipientNameReqId`, `recipientPhoneReqId`, `recipientAddressReqId` they are REQUIRED for `/new`: with a key missing the bot refuses up front, naming the missing keys, and writes nothing. No ids are hardcoded in the flow (TD-030).
- `sumReqId` — Deprecated — no longer used. Package composition is taken from the order's child items table (see below).
- `itemsTypeId`, `itemQtyReqId`, `itemPriceReqId` — REQUIRED keys of the order's child items table (type id, qty column, price column)
- `itemNameReqId`, `itemWeightReqId` — optional item keys (name falls back to the row's `_value` without `itemNameReqId`; weight falls back to the parcel weight without `itemWeightReqId`)
- `declarationItemName`, `declarationItemCost` — optional: declare the parcel as ONE line with this name instead of reading the order's items. Item mapping is not required then. An empty/blank `declarationItemName` is an error (remove the key instead); a name longer than 255 chars is an error too — the configured name is never truncated silently. Missing `declarationItemCost` means cost 0 — same rule as an item with no price; a non-numeric or negative `declarationItemCost` is an error (one line serves every shipment, so a typo here is systemic).
- `linkedOrderReqId` — Ref requisite ID for linked orders — used to propagate CDEK webhook status changes to linked orders
- `_deliveryPoint` — internal flag for PVZ-mode shipments

**Package composition (`packages[0].items`).** Built from the child items table of the order using the config keys above. Without the items mapping or without item rows `createShipment` REFUSES (the fake «Медовая продукция ×1 @1000 ₽» composition is removed, PM ai2o #744). Idempotency guard R29 untouched. One-off migration of the keys from the portal `orders` module config: `backend/scripts/cdek-items-config-migrate.mjs` (dry-run by default).

**Generic declaration line (`declarationItemName`).** #744 banned a composition INVENTED by the code — the hardcoded «Медовая продукция ×1 @1000 ₽» the owner never chose. A name written in the connector config is a different thing: it is the owner's decision, visible in the settings and made under their responsibility (a honey seller, for one, finds that a detailed declaration earns the carrier's questions and inspections). With the key set, exactly one item line is sent and the order's items are not read at all; without it, nothing changes.

### Status reconciliation (`reconcileStatuses`)

Polls CDEK API for orders with `cdekUuidReqId` whose status is not terminal (Доставлен / Завершён / Отменён). Updates status if CDEK reports terminal/significant statuses. Uses `RECONCILE_STATUS_MAP` (subset: `DELIVERED`, `ACCEPTED_AT_PICK_UP_POINT`, `POSTOMAT_POSTED`). `POSTOMAT_POSTED` is there because at a postamat `ACCEPTED_AT_PICK_UP_POINT` lasts minutes and the parcel then waits in the cell for hours — a daily run lands on the postamat code. The CDEK status is the latest entry of `entity.statuses` by `date_time` (`latestStatusCode` in `cdek/client.js`): the API lists them newest first, so the last array entry is the oldest one («Принят»). Rate-limited at 300ms per order.

Setting «📍 В пункте выдачи» also writes the pickup point address to `pvzFactReqId` — only when it changed; the rules get both fields in one `on_update`. The address is `getOrder().pvzAddress`: `to_location.address` of a shipment to a point (`delivery_point` set) — CDEK fills `to_location` from the point («город, адрес пункта», checked against `/deliverypoints?code=…` on 12 usadba-3 shipments, 2026-11-07). For door delivery `to_location` is the recipient's address, `pvzAddress` is null and nothing is written. The address goes before the status: if that write fails, the order stays in the list for the next run.

Called by automation action `reconcile_cdek` and AI tool `reconcile_cdek`.

## Pochta Rossii Submodule (`pochta/`)

Russian Post tracking via SOAP API. Polling-based — no webhooks.

**Files:** `client.js` (SOAP client), `actions.js` (polling logic), `router.js` (CRM routes)

**API:** `https://tracking.russianpost.ru/rtm34` (SOAP 1.2, `getOperationHistory`)

### How it works

1. `pollTracking()` finds active orders with tracking numbers and delivery method = Почта России
2. For each order, calls SOAP API to get operation history
3. Maps the latest operation type to Integram order status
4. Updates EAV fields (status, PVZ address) and fires `on_update` automation

### CRM Routes

| Method | Path | Role | Description |
|--------|------|------|-------------|
| POST | `/:db/pochta/poll` | editor | Poll tracking for all active orders |
| GET | `/:db/pochta/track?barcode=<num>` | editor | Get tracking history for single barcode |

### Execution via `run_connector`

When `executeConnector()` encounters a config with `type: 'pochta'`, it delegates to `pollTracking()` instead of the HTTP flow. This means Pochta connectors can be triggered by automations via `run_connector` action (e.g. scheduled every 30 minutes).

### Status mapping

| Pochta operation type | Integram status |
|---|---|
| 1 (Приём), 2 (Обработка), 3 (Пересылка), 7 (Досылка) | В доставке |
| 8 (Временное хранение), 12 (Прибытие в место вручения) | В пункте выдачи |
| 5 (Вручение) | Доставлен |
| 6 (Возврат) | Отменён |

### Connector config fields

- `login`, `password` — tracking.pochta.ru credentials
- `ordersTypeId` — EAV type ID of orders table
- `trackingReqId` — reqId where tracking number is stored
- `orderStatusReqId` — ref column for status
- `pvzFactReqId` — PVZ address field
- `deliveryMethodReqId` — ref column for delivery method
- `pochtaDeliveryId` — record ID for "Почта России" in delivery method lookup
- `terminalStatusIds` — status record IDs to skip (Доставлен, Завершён, Отменён)

### Rate limiting

Pochta API allows 100 requests/day for regular accounts (unlimited for postal contracts). `pollTracking` adds 200ms delay between requests when processing >10 orders.

## Enrichment Mode (Mode 3)

Set `enrichMode: true` in the connector config to switch from import mode (API → EAV) to enrichment mode (EAV → API → EAV). The connector reads existing rows from a source table, calls the external API once per row, and writes results back to the same row's fields.

```json
{
  "enrichMode": true,
  "sourceTypeId": 301,
  "url": "https://api.example.com/price/{{code}}",
  "method": "GET",
  "rowContext": {
    "code": { "reqId": 389, "regex": "[?&]CODE=(\\d+)" }
  },
  "skipIfMissing": ["code"],
  "mapping": { "data.0.value": 307 },
  "rateLimit": 500
}
```

### Config fields (enrichment mode only)

| Field | Type | Description |
|-------|------|-------------|
| `enrichMode` | boolean | Enables enrichment mode |
| `sourceTypeId` | int | Type ID of the table to enrich (reads all objects of this type, including child records) |
| `rowContext` | object | Maps URL template param names → EAV field config. Each entry: `{ reqId: N, regex?: "pattern" }`. If `regex` provided, extracts capture group 1 from the field value. |
| `skipIfMissing` | string[] | Skip rows where any of these param names resolved to null/empty |
| `rateLimit` | int (ms) | Delay between per-row API calls to avoid rate limiting |

### Built-in URL template variables (enrichment mode)

In addition to `rowContext`-derived params, the following variables are always available in the URL template:

| Variable | Value |
|----------|-------|
| `{{val}}` | URL-encoded display name of the source row (`encodeURIComponent(row.val)`) |
| `{{val_raw}}` | Raw display name (not encoded) |
| `{{id}}` | Object ID of the source row |

### Single-row enrichment via `_objectId`

When an automation triggers enrichment (e.g. `run_connector` action on `on_create`/`on_update`), it passes `_objectId: ctx.objId` to the connector. In this case, enrichment runs for **only that one row** instead of the entire source table. This makes automation-triggered enrichment efficient regardless of table size.

### Execution flow (enrichment)

1. If `_objectId` param provided → load only that row; otherwise load all root objects of `sourceTypeId` (ordered by id)
2. For each object: load its EAV fields, apply `rowContext` extraction to build URL template params
3. If any `skipIfMissing` param is empty → skip row
4. Interpolate URL with `rowContext` values + built-in variables (`{{val}}`, `{{id}}`), validate SSRF
5. Call external API, parse JSON response
6. Apply `mapping` paths to resolved values, upsert into EAV (UPDATE existing field or INSERT new)
7. Apply `rateLimit` delay between rows
8. Return `{ enriched, skipped, errors, total }` summary

**Note:** enrichment mode does NOT emit `bus.emit('object.created')` or `bus.emit('object.updated')` — automations will not trigger from enrichment runs.

**Not compatible with:** `targetTypeId`, `dataPath`, `writeMode`, `idField`, `pagination`, `incremental`.

## Relations (nested child import)

`config.relations[]` — массив вложенных маппингов для импорта child-записей вместе с родительскими.

Каждый relation:
```json
{
  "path": "items",
  "targetTypeId": 200,
  "parentReqId": 301,
  "nameField": "title",
  "idField": "sku",
  "mapping": { "sku": { "path": "sku", "reqId": 202 }, "qty": 203 },
  "keepMissing": false,
  "replaceEmpty": false,
  "skipDeleteIf": { "reqId": 150, "values": ["Оплачен", "Доставлен"] }
}
```

- `path` — **required** — dot-path to the child array in the API response item. Without this field the relation is silently skipped.
- `targetTypeId` — **required** — тип дочерней таблицы
- `parentReqId` — reqId ссылки на родителя в дочерней таблице
- `nameField` — поле из API-ответа для display name дочерней записи
- `mapping` — маппинг полей (аналогично основному): путь в элементе → колонка дочерней таблицы (`reqId` или `{ "path", "reqId", … }`); `skipIfExists` и `priorityMap` в связях не действуют
- `idField` — необязательный ключ ребёнка: имя записи в `mapping`, чья колонка (`mapping[idField].reqId`) — базовая одиночная колонка дочерней таблицы. С ним дети обновляются на месте, а не пересоздаются — см. ниже
- `keepMissing` — `true`: ребёнок, которого нет в источнике, остаётся как есть (id, поля, ссылки). Только вместе с `idField`; с `replaceEmpty: true` несовместим. Для таблиц, где источник ведёт не всех детей: часть заведена в области или снята с продажи только в источнике
- `replaceEmpty` — пустой массив в источнике удаляет всех детей родителя; только `true` (без флага пустой список детей не трогает, #281)
- `skipDeleteIf` — не трогать child-записи (не удалять, не править, не пересоздавать), если поле родителя (`reqId`) содержит одно из `values`
- `parseFn` — optional parser function name. When `rel.parseFn === 'parseOrderItems'`, the relation parses free-text composition fields into structured child items instead of reading from a JSON array path

### Замена и обновление на месте (`idField`)

Без `idField` дети родителя с непустым списком в источнике заменяются: прежние удаляются, из источника создаются заново. Id детей меняются на каждом прогоне, поля вне `mapping` пропадают, а ребёнка, на которого ссылается другая запись, удалить нельзя (`cascade: false`) — замена откатывается, прогон предупреждает «дети не заменены».

С `idField`, у каждого родителя:

- ребёнок с тем же ключом обновляется на месте (`updateObject`): id прежний; колонки `mapping` из дочерней таблицы становятся такими, какими их записала бы замена — колонка, значения которой в источнике нет, очищается, у одиночной ссылки наследные дубли строк хранения снимает сама запись (`saveRequisites`, #467 — см. `objects.md`, «EAV Ref Write»; так же у записей верхнего уровня, статуса СДЭК и переноса полей в запись); имя — так же, если у связи есть источник имени (`nameField` или `_value` в `mapping`), иначе не трогается; колонки вне `mapping`, дочерние записи ребёнка и его место (`up`) остаются; относительный порядок прежних детей сохраняется, новые встают в конец;
- ключ новый или пустой — ребёнок создаётся;
- ребёнок, чьего ключа нет в источнике, удаляется, как при замене (`cascade: false`, мимо корзины); с `keepMissing: true` — остаётся без правок и предупреждений, как и ребёнок без ключа, а вернувшись в источник, обновляется на месте. Если на него ссылается другая запись, удалить его нельзя — он остаётся как есть, остальные правки и создания родителя проходят, прогон предупреждает «дети, которых нет в источнике, не удалены: на них ссылаются…». Пометки у оставленного ребёнка нет: для читателей он неотличим от действующего;
- один ключ у нескольких прежних детей — остаётся ребёнок с меньшим id, остальные удаляются;
- ключ повторяется в источнике — дети этого родителя заменяются, как без `idField`; прогон предупреждает «ключ связи повторяется»; с `keepMissing: true` заменяются только дети с ключами источника;
- маппленная обязательная колонка (`:!NULL:`) пуста в источнике у совпавшего ребёнка — для этого родителя не пишется ничего, «дети не заменены» (замена на таком ребёнке тоже откатилась бы).

Ключ сверяется в канонической форме колонки (`formatVal`): так приводятся и ключ источника, и ключ прежнего ребёнка. Дата, вписанная человеком в своём поясе, может не совпасть — такой ребёнок заменяется. Удаления (первыми — дубль ключа уходит до правки), правки и создания — одна сделка на родителя: отказ любой записи, кроме удаления ребёнка со ссылками, откатывает все, прежние дети остаются. Колонка-ключ — ссылка, многозначная, «Пользователь», автополе или её нет в дочерней таблице: связь заменяет детей, как без `idField`, и прогон предупреждает; с `keepMissing: true` детей не трогает вовсе — не понять, каких нет в источнике.

Чем обновление на месте отличается от замены, кроме id и колонок вне `mapping`:

- пустое имя из источника записывается пустым — умолчания `createObject` (дата «сейчас», `1`, автономер) действуют только при создании;
- если оставшийся ребёнок получает значение уникальной колонки (или составной уникальной группы), которое ещё держит другой оставшийся ребёнок — обмен, сдвиг, — сделка откатывается («дети не заменены»): правки идут в порядке источника, а замена удалила бы прежнее значение раньше.

Включение `idField` на работающей связи: колонка-ключ уже в `mapping`, значит, замена её писала, и у детей, созданных коннектором, ключ есть — первый прогон обновит их на месте. Дети без ключа (заведённые руками или до появления колонки в `mapping`) удаляются и создаются заново, как при замене.

## resolvePath features

### Static values
When a mapping path starts with `=`, the literal value after `=` is used instead of resolving from the API response. Example: `"=pending"` maps to the string `"pending"`.

### Array wildcard
`data.variants[].price` — резолвит в массив значений из всех элементов массива.

### Array coalesce
`["a.b", "c.d"]` — массив путей, берёт первый non-null результат.

### fn aggregation
Для array wildcard результатов:
```json
{ "reqId": 100, "fn": "min", "path": "data.prices[].value" }
```
Поддерживаемые функции: `min`, `max`, `sum`, `first`, `join`.

### Transforms
- `invert` — boolean negation (`true` → `false`)
- `epoch` — Unix timestamp → ISO date string

## Ref Resolution in Mapping

Mapping entries can include a `resolve` object to auto-resolve foreign keys during import:

```json
{
  "response.status": {
    "reqId": 150,
    "resolve": {
      "typeId": 50,
      "byReqId": 151,
      "valueMap": { "PAID": "Оплачен", "NEW": "Новый" },
      "create": true,
      "createNameField": "name"
    }
  }
}
```

| Field | Description |
|-------|-------------|
| `typeId` | Lookup table type ID to search in |
| `byReqId` | Column reqId to match against the API value |
| `valueMap` | Optional value mapping applied before lookup (API value → EAV value) |
| `create` | If `true`, auto-create a lookup record when no match found |
| `createNameField` | Field name for the auto-created record |
| `stripAfterColon` | If `true`, strips variant suffix from IDs before lookup (e.g. `"14233619:50 ml"` → `"14233619"`) |

Resolution results are cached per connector run for performance.

## Builtin Connector Types

`executeBuiltinConnector(connectorType, config, ctx)` — non-HTTP connector types. ВАЖНО: они НЕ вызываются действием `run_connector` — оно всегда идёт в `executeConnector` (HTTP-импорт; коннектор без `url` даст «Connector has no url configured»). Встроенные типы зовут ОТДЕЛЬНЫЕ действия автоматизаций:

| Type | Действие |
|------|----------|
| `email` | `send_email` |
| `http` | `http_request` |
| `sms_ru` | `send_sms` |
| `telegram` | telegram-действия (send_telegram и пр.) |
| `internal` | внутренние операции платформы (зарезервирован, AgentBus) |

REST `/connectors/:id/run` встроенные типы тоже не исполняет — тот же `executeConnector`. Исключение: `sms_ru` перехватывается раньше проверки url и отвечает «SMS.RU is outbound-only; use send_sms automation action» без отправки; HTTP-коннектор без `url` даст «Connector has no url configured» (service.js).

## Additional Config Fields

| Field | Type | Description |
|-------|------|-------------|
| `dataPath` | string | Dot-path to extract the items array from the API response (e.g. `"data.items"`) |
| `idField` | string | Field name in each API item used as the unique key for upsert (e.g. `"id"`, `"externalId"`) |
| `body` | object | Static JSON body to send with POST/PUT requests |
| `timeout` | int (ms) | Request timeout (default: 10000) |
| `csrfFlow` | boolean | Enable CSRF token preflight for SAP APIs |
| `skipExistingRecords` | boolean | When `true`, only create new records — skip updating existing ones entirely |

## AI Tools

### CRUD

| Tool | Risk Tier | Description |
|------|-----------|-------------|
| `list_connectors` | TIER_LOW | List all connectors in the workspace |
| `get_connector` | TIER_LOW | Get connector config by ID |
| `create_connector` | TIER_HIGH | Create a new connector |
| `update_connector` | TIER_HIGH | Update connector config |
| `delete_connector` | TIER_HIGH | Delete a connector |
| `run_connector` | TIER_HIGH | Execute a connector (import/enrich) |
| `list_connector_presets` | TIER_LOW | List available connector preset configs |

**Note:** `create_connector`/`update_connector` TOOL_DEFs accept a `type` param; the tool layer copies it into `config.type` (explicit `config.type` wins). CDEK/Почта resolve their connector by `config.type` — creating without it leaves the connector invisible to built-in handlers.

### Wizard

| Tool | Risk Tier | Description |
|------|-----------|-------------|
| `fetch_api_docs` | TIER_LOW | Fetch and parse external API documentation from a URL |
| `generate_connector_config` | TIER_MEDIUM | Generate a connector config from API docs and user requirements |
| `test_connector_draft` | TIER_HIGH | Test a draft connector config by running a limited fetch |
| `generate_connector_schema` | TIER_HIGH | Generate a target table schema from connector sample data |
| `reconcile_cdek` | TIER_HIGH | Reconcile CDEK shipment statuses |
| `discover_connector_schema` | TIER_LOW | Discover OData schema from connector URL |
| `search_prices` | TIER_LOW | Search prices via browser scraper |

## SSRF Protection

All connector URLs are validated through `utils/url-guard.js` before execution — blocks private IP ranges and localhost.

## DB Tables

- `_v2_connectors` (per-workspace) — connector definitions with JSONB config
- `_v2_connector_state` (per-workspace) — incremental sync cursors per connector

## Config validation on save (#255)

`createConnector`/`updateConnector` валидируют конфиг ДО любой записи
(`config-validation.js` → `parseConfigStrict` + `assertConfigValid`):

- resolve-ключи (`typeId`, `byReqId`, `create`, `createName`, `createNameField`,
  `valueMap`, `stripAfterColon`) на верхнем уровне записи маппинга — ошибка:
  читаются только внутри `resolve` (`resolveRef`);
- `resolve` обязан быть объектом с `typeId` и `byReqId` (не null);
- неизвестные ключи записи маппинга — ошибка (перечень: `reqId`, `path`, `fn`,
  `epoch`, `invert`, `skipIfExists`, `priorityMap`, `priorityAlwaysAccept`, `resolve`);
- `relations` — массив, если задан;
- `relations[].idField` — имя записи `mapping` связи с номером колонки: имени нет
  в `mapping`, запись `"_value"`, запись с `resolve` или колонка не номером —
  ошибка (тип колонки — ссылка, многозначная — проверяет уже прогон);
- `relations[].keepMissing` — только `true`/`false`; `true` без `idField` или вместе с
  `replaceEmpty: true` — ошибка;
- невалидная JSON-строка конфига — `VALIDATION_ERROR`, а не пустой конфиг;
  пустая строка по-прежнему значит «конфига нет».

Валидируются только Mode 1 конфиги (`targetTypeId` задан); Mode 2 (маппинг
ответа в объект, как в пресетах) — другой контракт, не проверяется.

Прогон возвращает `imported.refResolution` — по каждой ссылочной колонке
`{attempted, resolved, skippedNoValue, skippedUnresolved}` (relations — с ключом
`<targetTypeId>:<reqId>`) и warning, когда колонка не записала ничего.

Скан существующих конфигов перед выкладкой: `node backend/scripts/scan-connector-configs.mjs`
(только чтение; код 0 — чисто, 1 — есть конфиги, которые сохранение после
выкладки отвергнет, 2 — не смог измерить целиком: ошибка базы, пустой перечень
воркспейсов). Воркспейс без собственной схемы пропускается (это замер, а не
пробел).
