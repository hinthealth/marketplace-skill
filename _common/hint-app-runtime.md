# Hint App Runtime Contract (shared fragment)

A **Hint App** runs entirely on Hint: a static front end Hint builds and hosts, server-side **functions** Hint runs in a sandboxed JavaScript runtime, and **records** Hint stores. The partner runs no server and no database, there is no handshake, and no Hint API key ever reaches the app's code. Read this file before writing any part of a Hint App; [`create-app/SKILL.md`](../create-app/SKILL.md#hint-app-mode) walks through building one end to end.

A Hint App is a different contract from a server app (`server.js`, handshake, `/hint/connect/:code`, `DATABASE_URL`). None of [`marketplace-contract.md`](./marketplace-contract.md), [`node-template.md`](./node-template.md) or [`caching-patterns.md`](./caching-patterns.md) applies to it. An app keeps its runtime for life: once it has taken a Hint App package it refuses a server package, and a server app refuses a Hint App package ("This app runs its own server, so it cannot take a Hint Apps package. Create a new app for it.").

## Package layout

The app is one zip, with `hint.app.json` at its root (or inside a single top-level folder, as a Git archive has it):

```
hint.app.json          # the manifest
web/                   # the front end: Hint runs `npm install && npm run build` in web/ and serves web/dist/
  package.json         # must define a `build` script that writes web/dist/
functions/<name>.ts    # one entry file per function (.ts, .js, .mjs, .tsx or .jsx)
functions/lib/...      # code the functions share, imported by relative path
vendor/                # optional: pure-JS library source, imported by relative path
assets/                # optional: files a function imports (embedded in its bundle)
```

- **No npm packages in functions.** A root `package.json` that declares `dependencies` fails the build ("npm packages are not supported yet: package.json declares … Commit pure-JS library source under vendor/ and import it from there instead."). `web/package.json` may have dependencies: they are installed for the front-end build only.
- A function may import only files inside the app. Importing a Node built-in (`fs`, `http`, `crypto`, `buffer`, …) fails the build.
- Importing a `.pdf`, `.docx`, `.xlsx`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.ttf`, `.otf`, `.woff` or `.woff2` file gives a `Uint8Array` of its bytes; a `.txt`, `.html`, `.csv`, `.svg` or `.xml` file gives a string.
- Limits: 5,000 zip entries, 50 MB extracted, 5 MB per bundled function. No symlinks.
- There are no model files: models live in Hint and are created through the Partner API (below).

## `hint.app.json`

```json
{
  "schemaVersion": 1,
  "surfaces": {
    "core_page": "web/dist/index.html",
    "clinical_chart": "web/dist/chart.html",
    "clinical_interaction": { "lab": "web/dist/lab.html", "erx": "web/dist/rx.html" },
    "partner_admin": "web/dist/admin.html"
  },
  "models": ["visit_note"],
  "functions": {
    "lookup":    { "entry": "functions/lookup.ts",    "trigger": { "type": "request",  "scope": "installation" } },
    "approve":   { "entry": "functions/approve.ts",   "trigger": { "type": "request",  "scope": "partner" } },
    "nightly":   { "entry": "functions/nightly.ts",   "trigger": { "type": "schedule", "scope": "installation", "cron": "0 6 * * *" } },
    "vendor":    { "entry": "functions/vendor.ts",    "trigger": { "type": "webhook",  "scope": "installation" } },
    "on_patient":{ "entry": "functions/on_patient.ts","trigger": { "type": "event",    "scope": "installation", "events": ["patient.updated"] } },
    "sync_page": { "entry": "functions/sync_page.ts", "trigger": { "type": "enqueue",  "scope": "installation" } }
  },
  "egress": ["api.vendor.com"],
  "connections": ["other-partner-slug"],
  "config": ["VENDOR_API_KEY"],
  "browserSources": { "script": ["https://cdn.example.com"], "style": ["https://fonts.googleapis.com"], "font": ["https://fonts.gstatic.com"], "frame": ["https://calendly.com"] },
  "hintApi": { "scopes": ["patients:read", "partner_charges:write"], "pageScopes": ["patients:read"] }
}
```

The manifest is validated strictly: an unknown key anywhere is a build error, not ignored.

| Key | Rules |
|---|---|
| `schemaVersion` | Required, `1`. |
| `surfaces` | Surface type → page path. Types: `core_page`, `clinical_interaction`, `clinical_chart`, `settings`, `partner_admin`. Each path must be an `.html` file under `web/dist/`; several surfaces may share one page. `clinical_interaction` may instead map interaction types (`lab`, `erx`) to pages. Don't map `general`: it starts a partner interaction, which is deprecated for new apps ([Showing data vs. recording it](../create-app/SKILL.md#showing-data-vs-recording-it)). Declaring a surface does not place it: see [Place the surfaces](#place-the-surfaces). |
| `models` | Names of the app's models this revision uses. The build fails if one does not exist in the revision's environment (sandbox or live): "Models not defined in the app's sandbox schema: …". |
| `functions` | Name (`[a-z][a-z0-9_]*`) → `{ entry, trigger }`, no other keys. `trigger.type` is `request`, `schedule`, `webhook`, `event` or `enqueue`. **`trigger.scope` is required**: `installation` or `partner` for `request`, `installation` for every other type. `schedule` needs `cron` (5 fields, read in UTC, at most every 5 minutes). `event` needs `events`, a list of Hint event names (the partner webhook event names, such as `patient.updated`). |
| `egress` | Hostnames `hint.fetch` may call, each written out exactly: lowercase, no scheme, port, path or IP address. **No wildcards**: `"*.vendor.com"` fails the build (`egress: "*.vendor.com" is not valid`), so list every subdomain the functions call (`api.vendor.com`, `auth.vendor.com`). A call is allowed only to a host that matches an entry exactly. |
| `connections` | Product slugs of other partners whose practice credential `hint.withCredentialFetch` may use. A connection's host needs no `egress` entry. See [`partner-credentials.md`](./partner-credentials.md). |
| `config` | Config names (`[A-Z][A-Z0-9_]*`) functions may read. Values are set through the Partner API, never in the manifest. |
| `browserSources` | `script`, `style`, `font`, `frame`: https origins (no path) the page may load from. |
| `hintApi.scopes` | `<resource>:read` or `<resource>:write` for `/api/provider/<resource>`, held by functions. `:write` allows every method, `:read` only GET. `<resource>` is always the first segment after `/api/provider/`, however deep the path goes: `GET /api/provider/patients/:id/interactions/lab/:id` needs `patients:read`, and `POST /api/provider/patients/:id/interactions/clinical_note` needs `patients:write`. Each call is checked against the scopes of the revision the run belongs to, so a scope a new revision adds applies in every installation as soon as that revision is live. The build refuses a scope no call can use, and `build_log` names it (`hintApi.scopes: "x:read" is not a scope any Provider API call a function makes can use`): `:read` needs a public Provider API GET for that resource, and `:write` any public Provider API endpoint for it. |
| `hintApi.pageScopes` | The subset the page's own `HintSDK.api` may use; each must be in `scopes` (or be the `:read` of a declared `:write`). Absent or empty = the page has no Hint API access. See [`provider-api.md`](./provider-api.md#hintsdkapi-on-hint-apps). |

## Models and config (Partner API, partner key)

Create the models a revision names **before** uploading it. The body is wrapped in `model`:

```bash
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/models" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"model": {"name": "visit_note", "display_name": "Visit note", "schema": {
        "fields": [
          {"key": "external_id", "type": "string", "required": true},
          {"key": "status", "type": "enum", "values": ["open", "closed"]},
          {"key": "taken_on", "type": "date"},
          {"key": "photo", "type": "file", "content_types": ["image/jpeg", "image/png"]},
          {"key": "reviewer_note", "type": "string", "function_only": true, "sensitive": true}
        ],
        "key": ["external_id"]
      }}}'
```

> **The page's records ignore the app's roles.** Any practice user who opens the app's page gets a session that reads and writes every model and field that is not `function_only`, from the browser console as easily as from your code. Hint does not check `partner_roles` on the page's records API. Keep patient data, and anything only some roles may see or change, in `function_only` models or fields, and reach it through `request` functions that check `ctx.user.partner_roles` first.

- `name` (`[a-z][a-z0-9_]*`) never changes; it is the path segment the page uses (`/api/apps/models/<name>`).
- Field types: `string`, `number`, `decimal`, `boolean`, `date`, `datetime`, `currency`, `enum` (needs `values`), `file` (needs `content_types` from `image/jpeg`, `image/png`, `image/webp`, `image/gif`, `image/heic`, `application/pdf`; optional `max_bytes`, at most 25 MB). Optional on any field: `display`, `required`, `max_length`, `function_only` (hidden from the page, visible to functions and the Partner API), `sensitive` (a hint to mask it in UIs).
- **A record's whole `data` is at most 64 KB** (65,536 bytes), measured as JSON across all its fields together, after the write is merged into what the record already holds. A write past it is refused as `'invalid'` with `data: is larger than 65536 bytes`. A `string` field has no length cap of its own: without `max_length` it can take up to what is left of the 64 KB. `max_length` caps its characters. Split larger content across several records.
- `key`: the fields a record is unique by **within one practice**. A create that repeats it is a conflict (409). There is no upsert. Only live records count: a deleted record frees its key, so a create with the same key succeeds.
- To hide a whole model from the page, set `function_only` on the model, next to `name`, not inside `schema`: `{"model": {"name": "sync_state", "display_name": "Sync state", "function_only": true, "schema": {...}}}`. Only its functions and the Partner API can then read or write it. `PATCH .../app/models/:id` with `{"model": {"function_only": true}}` changes it later. `schema` takes only `fields` and `key`, and a field only the keys listed above; any other key is refused with a 422 that names it.
- `PATCH .../app/models/:id` takes the whole new schema. A field's type never changes (remove it and add a new key); a removed field keeps its old values and can come back only with the same type; the `key` cannot change once the model has records.
- Models are per environment: a sandbox partner key creates sandbox models, used by sandbox revisions.

Config values: `POST .../app/configs` with `{"config": {"name": "VENDOR_API_KEY", "value": "…", "secret": true}}`, then `PATCH .../app/configs/VENDOR_API_KEY` with `{"config": {"value": "…"}}`. A secret value is never returned by the API again, cannot be made plain, and is scrubbed from the run's log and error once read. Config is per app, not per practice.

## Functions

```ts
// functions/lookup.ts
export default async function handler(request, ctx) {
  const patient = ctx.patient ? await hint.api('get', `/api/provider/patients/${ctx.patient.id}`) : null;
  return { patient };
}
```

The default export receives `(request, ctx)` and may be async. Each run gets a fresh isolate: nothing survives between runs (keep state in records).

### `request`, by trigger

| Trigger | `request` |
|---|---|
| `request` | `{ trigger: 'request', method, path: '/<name>', query, headers: { 'content-type', accept }, body }`; `body` is parsed JSON when the page sent JSON, else text, else null |
| `schedule` | `{ trigger: 'schedule', scheduledAt }` (ISO 8601). Runs once per tick **for every installation**. |
| `webhook` | `{ trigger: 'webhook', method, path, query, headers, body, rawBody }` (`rawBodyBase64` instead when the body is not UTF-8 — exactly one of the two is there). Every header the sender sent, lowercased, minus cookies. Hint checks no signature: verify it yourself with `hint.crypto`, as in [Verify a webhook signature](#verify-a-webhook-signature). |
| `event` | `{ trigger: 'event', type, method: 'POST', headers, body }`: the body and headers a partner webhook endpoint gets for that event. Runs once per event. |
| `enqueue` | `{ trigger: 'enqueue', payload }` |

### `ctx`

Every run: `app: { id }`, `revision: { id }`, `invocationId`, `trigger`, `attempt` (1 on the first try), `chainDepth`, `deadlineMs` (epoch ms the run must finish by), `sandbox`, `product: { id, name, … }`, and `scope`.

- **`scope: 'installation'`**: `installation: { id }`, `practice: { id, name }`, `integration: { id }`. A `request` run called from a page adds `user` (with `partner_roles`), `access_context` (`standard` or `platform_support`), `browser_allow_list`, and `patient: { id }` (clinical surfaces) or `interaction: { id }` (clinical interaction).
- **`scope: 'partner'`**: `partner: { id, name }`, plus `user`, `access_context` and `browser_allow_list` of the admin page that called it. No practice, installation or integration.

`ctx.user`, on a run a page called, is `{ id, email, first_name, last_name, name, phones, partner_roles }`. Every key is always there. `phones` is a list of `{ number, type }` and may be empty. `partner_roles` is the list of the app's roles this user holds in this practice, and is empty when they hold none (treat that as no access). On a `platform_support` run, and on the partner admin page, it is the app's `default_admin_role`. Background runs have no `user`.

### Partner roles

Roles are the app's own, for its own access rules; Hint's practice permissions are separate. Define them on the app, with the body wrapped in `app`:

```bash
curl -s -X PATCH "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app" \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{"app": {
        "partner_roles": [{"name": "reviewer", "description": "Reviews and approves"}, {"name": "viewer"}],
        "default_admin_role": "reviewer",
        "default_non_admin_role": "viewer"
      }}'
```

- `partner_roles` replaces the whole list. Each role has a `name` (required, unique) and an optional `description`.
- `default_admin_role` and `default_non_admin_role` must each name one of the roles. When a practice installs the app, it picks the role its admins get and the role its other users get; with `"prepopulate_role_mappings": true` on the app, those choices start at the two defaults. The user who installs the app gets `default_admin_role`, and so does Hint support. The practice can change a user's roles in Hint afterwards.
- The same body works for a server app, whose handshake carries the roles as `user.partner_roles`.

### Response

- Return any JSON value → `200` with it as JSON.
- Return exactly `{ status, headers?, body }` (an integer `status`, no other keys) → that HTTP response. `body` may be a string, a `Uint8Array`/`ArrayBuffer` (sent as bytes; set `content-type`) or JSON.
- The page receives only these headers: `content-type`, `content-disposition`, `content-language`, `cache-control`, `etag`, `last-modified`, and `x-*` other than `x-hint-*` and the security headers. Cookies and CORS are Hint's.
- Over 1 MB → the run fails ("The response is over 1 MB").
- **A throw, timeout or memory overrun never reaches the page as your message.** The page gets Hint's own answer, `{ "status", "message" }`: `500` "The function failed", `504` "The function went over its time limit", `500` "The function went over its memory limit". Your error message and stack are in the run's log on the Partner API. To tell the page why something failed, return a status yourself (`return { status: 422, body: { error: '…' } }`).
- What a background run (schedule, webhook, event, enqueue) returns goes nowhere. A webhook sender always gets an empty `200` the moment Hint stores the delivery, before the function runs.

### The `hint` global and other globals

**Every `hint.*` call returns a promise, so `await` it**, except four that answer at once: `hint.crypto.*`, `hint.log`, `hint.now()` and `hint.data.model(name)`. A missing `await` hands the code a pending promise instead of the value, with no error: `hint.config.get('KEY')` without one is a promise, not the key.

| Call | Scope | What it does |
|---|---|---|
| `hint.data.<model>.list(query)` · `.get(id)` · `.create(data, { links })` · `.update(id, data, { links })` · `.delete(id)` | installation | The app's records for this installation's practice, function-only fields included. `list` takes the records query (below) with `limit` up to 1,000 (default 10) and `patient: 'pat-…'` for records linked to a patient. `get` resolves null when there is none. `hint.data.model('name')` reaches a model whose name is a method name. |
| `hint.data.<model>.createMany(rows)` · `.deleteWhere({ filter, patient?, created_at?, updated_at? })` · `hint.data.batch([{ action, model, id?, data?, links? }])` | installation | Function-only writes. `createMany` takes at most 500 `data` objects; `deleteWhere` takes the list query's conditions, so a field goes inside `filter`: `deleteWhere({ filter: { status: 'open' } })`. It refuses an unknown key, a condition with no value, a call with no condition, and one that matches more than 1,000 records; `deleteWhere({ all: true })` deletes every record; `batch` takes at most 100 writes (`action` is `create`, `update` or `delete`) in one transaction: one failure and none land. |
| `hint.api(method, path, params)` | installation | A `/api/provider/*` request run inside Hint as the installation (and as the user, when a page called the function). Resolves with the parsed body; a non-2xx rejects with `HintApiError` (`status`, `body`, `requestId`). `params` is the query for GET/DELETE and the JSON body otherwise; never put a query string in `path`. Needs a `hintApi.scopes` entry for the path's resource: "hint.api: the app does not declare the patients:read scope". |
| `hint.api.response(method, path, params)` | both | Resolves with `{ status, headers, data }` whatever the status. |
| `hint.api.list(path, params, { maxRows })` | both | Every row of a list endpoint, 100 per page, 1,000 rows unless asked, at most 10,000. Each page counts as one call. |
| `hint.api.download(path)` | installation | The bytes of a chart file, read by Hint: a function's `egress` cannot reach the file's storage. `path` is one file's `/api/provider/interactions/<id>/files/<file_id>/download_url` (no other path, `download_urls` included). Resolves with `{ data, contentType, filename }`: `data` a `Uint8Array`, `contentType` the file's type, `filename` its name or null. Needs `interactions:read`; counts as one `hint.api` call; 5 MB at most. The API's own refusal rejects with `HintApiError`, Hint's with a plain `Error`. Not in partner-scope functions. See [Reading chart files](#reading-chart-files). |
| `hint.api(method, path, params, { installation: 'inst-…' })` | partner | Runs the call as that installation of this app. Required in partner scope (without it the call throws); refused in installation scope. Another app's installation answers 404, one not installed (removed, deactivated, pending, onboarding) 409. |
| `hint.partnerApi(method, path, params)` + `.response` / `.list` | partner | Any public Partner API endpoint (`/api/partner/*`), as the user who opened the admin page; anything the public Partner API does not list is refused. |
| `hint.fetch(url, { method, headers, body, bodyBase64, responseType, retry })` | both | HTTPS to a host in `egress`, port 443 only. Resolves with `{ status, headers, body }` **or** `{ status, headers, bodyBase64 }` — exactly one of the two (see [Bodies that are not text](#bodies-that-are-not-text)). An object `body` is sent as JSON text, so set `content-type`. `{{secret:NAME}}` in a header or in `body` is replaced with that config value, so a secret never needs to enter the code. `retry: true` (or `{ attempts: 2 }`) retries 429/502/503/504 and failed connections, honoring `Retry-After`, up to 3 tries. Redirects are returned, not followed. Request body 256 KB, response 1 MB, both counted in raw bytes. Connecting waits up to 5 s; reading waits up to 5 s in a request run and up to the rest of the run in a background run; neither goes past the run's time limit. A host that misses either bound throws `hint.fetch: <host> timed out`; a call still going when the run's time runs out throws `hint.fetch: no time left in this invocation`. An undeclared host or a private address throws, and a run that ends on it is recorded as `egress_denied`. |
| `fetch`, `Headers`, `Response` | both | A standard `fetch` over `hint.fetch`, so fetch-based libraries work under the same rules. No streaming. Bytes survive both ways: a `Uint8Array` or `ArrayBuffer` request body is sent as those exact bytes, and `response.bytes()` / `response.arrayBuffer()` hand back the bytes that arrived, byte for byte (`text()` decodes them as UTF-8). |
| `hint.withCredentialFetch(productSlug, url, options)` | installation | As `hint.fetch`, to another partner the practice is connected to (listed in `connections`): Hint adds the practice's credential as `Authorization: Bearer …` and allows only URLs under that connection's base URL; the function's code never reads the credential. Throws when the practice has no usable connection. A `bodyBase64` request body is sent as those exact bytes whatever the connection, but one whose `call_path` is `proxy` answers text only — hint-api, not the runner, makes that call — so `responseType` is refused on it. Full contract: [`partner-credentials.md`](./partner-credentials.md). |
| `hint.crypto.hmac({ algorithm, key, keyEncoding, message, messageEncoding, outputEncoding })` | both | The HMAC of `message` under `key`, as a string. **Answers at once, not with a promise**, as `hint.now()` does. `algorithm`: `sha1`, `sha256` (default), `sha384`, `sha512`. `keyEncoding` and `messageEncoding` are separate and each default to `utf8`; the other values are `hex` and `base64`. `outputEncoding` is `hex` (default) or `base64`. Each input is at most 5 MB of decoded bytes. See [Verify a webhook signature](#verify-a-webhook-signature). |
| `hint.crypto.timingSafeEqual(left, right)` | both | Whether two strings are equal, in a time that does not depend on where they first differ or on how long either one is. **Answers at once, not with a promise.** Use it, not `===`, to compare a digest with a header value. Both arguments must be strings (a number throws `hint.crypto.timingSafeEqual: the second value must be a string`); lengths may differ. |
| `hint.config.get(name)` · `hint.config.names()` | both | **Returns a promise**: `await hint.config.get('VENDOR_API_KEY')` resolves with a declared config value (null when unset); an undeclared name rejects. `names()` resolves with the declared names. |
| `hint.functions.enqueue(name, payload, { key, delaySeconds })` | installation | Starts an `enqueue` function in the same installation, with no user. Resolves `{ id, deduplicated }`. `key` dedupes while a run with that key is still queued; `delaySeconds` up to 7 days; payload up to 64 KB; at most 5 enqueues deep. A refusal rejects with an `Error` whose `code` is `'not_found'` (the app has no `enqueue` function by that name) or `'invalid'` (`delaySeconds` not a whole number or over 7 days, payload over 64 KB, or over 5 enqueues deep), the same names as `HintDataError`'s. |
| `hint.webhooks.url(name)` | installation | Resolves with this installation's inbound URL for a `webhook` function (`https://api.hint.com/api/apps/webhooks/<token>`), to register with the vendor. |
| `hint.log(level, message, data)` · `console.log/info/debug/warn/error` | both | The run's log: levels `debug`, `info`, `warn`, `error`; 200 lines or 32 KB, then truncated. Answers at once. Secret config values are scrubbed everywhere, and values in `data` under many key names are stored as `[FILTERED]`: see [What the log filters](#what-the-log-filters). |
| `hint.now()` | both | The current time as a `Date`. |
| `crypto.randomUUID()`, `TextEncoder`, `TextDecoder`, `atob`, `btoa` | both | Standard. `crypto.randomUUID()` is the spelling to write; the same call is reachable as `hint.crypto.randomUUID()` too. |
| `Intl`, `Date`, `JSON`, `Math` and the rest of the JavaScript language | both | Standard. `Intl` knows time zones: format a practice's local time with `timeZone`. |

**Not available:** `setTimeout`/`setInterval`/`queueMicrotask` (use `retry` on `hint.fetch`, or `hint.functions.enqueue` with `delaySeconds`), `URL` and `URLSearchParams` (build URLs as strings with `encodeURIComponent`), `structuredClone`, `XMLHttpRequest`, Node built-ins, `require`, `process.env`, `Buffer`, `WebAssembly`, `crypto.subtle` (signing and a safe comparison are on `hint.crypto` instead; there is no encryption, key import or hashing beyond HMAC). Calling a `hint.*` method the run's scope lacks throws ("hint.data is not available here").

**A library that waits on a timer fails** with `ReferenceError: setTimeout is not defined`. pdf-lib does in `save()` once a document has more than 50 objects: call `pdfDoc.save({ objectsPerTick: Infinity })`, which never waits.

**Host calls run concurrently.** `Promise.all` over several `hint.*` calls overlaps them, and each still counts against the run's caps. Everything they return is held in the run's memory at once, so page through large reads instead of fanning out.

`hint.data` rejects with `HintDataError` (`code`, `status`, `index`): `'conflict'` (409, the create repeats the model's key in this practice), `'not_found'` (404), `'invalid'` (400/422), `'forbidden'` (403), `'rate_limited'` (429, the run is over its calls a minute), `'error'` (500). `index` is the 0-based position of the failing write in a `batch` or `createMany`, else null. `hint.functions.enqueue` counts against the same calls a minute, and past it rejects with an `Error` whose `code` is `'rate_limited'`. Hint does not retry a `rate_limited` call.

Records reach a function as JSON: `created_at`, `updated_at`, `deleted_at` and `date`/`datetime` field values are ISO 8601 strings, not `Date`s. Wrap one in `new Date(…)` to compute with it.

### What `hint.data` returns

A record is `{ id, model, data, links, created_at, updated_at, deleted_at }`, with function-only fields included in `data`.

| Call | Resolves with |
|---|---|
| `list(query)` | An array of records, possibly empty. |
| `get(id)` | The record, or `null` when there is none with that id. |
| `create(data, { links })` | The new record. |
| `update(id, data, { links })` | The record after the change. Only the fields in `data` change; `links` replaces the links when sent. |
| `delete(id)` | `true`. The record is soft-deleted. |
| `createMany(rows)` | An array of the new records, in the order of `rows`. It takes data only, no links. |
| `deleteWhere(conditions)` | The number of records it deleted. |
| `batch(writes)` | An array with one record per write, in order; a deleted one carries its `deleted_at`. |

`list` takes one object, the same query the page's records API reads from its query string:

```ts
const open = await hint.data.visit_note.list({
  filter: {
    status: 'open',                         // a bare value means eq
    taken_on: { gte: '2026-01-01' },        // eq, in, gt, gte, lt, lte
    external_id: { in: ['a-1', 'a-2'] },    // up to 100 values
  },
  sort: '-taken_on',                        // a declared field, created_at or updated_at; - for descending
  limit: 100,                               // default 10, at most 1,000
  offset: 0,
  patient: 'pat-…',                         // only records linked to this patient
  updated_at: { gt: '2026-12-01T00:00:00Z' },
  include_deleted: true,                    // also soft-deleted records
});
```

A filter names declared fields only. `gt`, `gte`, `lt` and `lte` compare numbers, decimals, currencies, dates and datetimes by value and strings as text; a `boolean` field takes `eq` or `in`, never a range. A sort on a field puts records without it last. `list` returns one page: to read everything, raise `offset` by `limit` until a page comes back shorter than `limit`.

### Enqueue chains and resumable work

`ctx.chainDepth` is 0 for every run that starts on its own: a `request` from a page, a `schedule` tick, a `webhook` delivery and an `event`. A run that `hint.functions.enqueue` started is one deeper than the run that enqueued it, and a retry keeps its run's depth. A run at depth 5 can't enqueue: the call rejects with `code: 'invalid'` ("is over 5 enqueues deep"). If the function doesn't catch that, the run ends `error` and is retried, and each retry hits the same refusal. So a chain of enqueues does at most six runs' work.

For work longer than that, such as a backfill, keep the cursor in a record and let a `schedule` function restart the chain, since every tick starts again at depth 0:

```ts
// functions/backfill_tick.ts — trigger: { "type": "schedule", "scope": "installation", "cron": "*/15 * * * *" }
export default async function handler() {
  await hint.functions.enqueue('backfill_step', {}, { key: 'backfill:patients' });
}
```

```ts
// functions/backfill_step.ts — trigger: { "type": "enqueue", "scope": "installation" }
// Model "backfill_state": fields name (string), cursor (number), done (boolean); key ["name"]
export default async function handler(request, ctx) {
  const [state] = await hint.data.backfill_state.list({ filter: { name: 'patients' } });
  if (state?.data.done) return;

  const cursor = state?.data.cursor ?? 0;
  const page = await hint.api('get', '/api/provider/patients', { limit: 100, offset: cursor });
  // … process the page …

  const next = { name: 'patients', cursor: cursor + page.length, done: page.length < 100 };
  if (state) await hint.data.backfill_state.update(state.id, next);
  else await hint.data.backfill_state.create(next);

  if (next.done || ctx.chainDepth >= 5) return; // the next schedule tick carries on
  await hint.functions.enqueue('backfill_step', {}, { key: 'backfill:patients' });
}
```

Write the cursor before enqueueing, so a retried or repeated step starts where the last one stopped. The `key` keeps a tick from queueing a second step while one is still queued. Once `done` is set, the tick's steps return at once; remove the schedule in the next revision.

### What the log filters

Hint stores `hint.log`'s third argument, `data`, with its sensitive-parameter filter applied, at every depth of the object. A key is masked when, snake_cased (`patientEmail` and `patient-email` both read as `patient_email`), it **is** one of Hint's filtered parameter names or **ends in `_` and one**. Its value is stored as `[FILTERED]` whatever its type: a string, a number, a boolean, an object or a list. A few dotted paths Hint filters on its own records, such as `app_config.value`, are masked as well, and secret config values are scrubbed from every string.

Common filtered names: `name`, `first_name`, `last_name`, `email`, `phone_number`, `number`, `dob`, `age`, `gender`, `password`, `content`, `street`, `city`, `state`, `zip`, `country`, `member_id`, `group_id`, `ssn`, `account_number`, `recipient`.

So `email`, `patient_email`, `patientEmail`, `has_dob`, `practice_name`, `firstName` and `state` are masked. A key that only contains a name somewhere else stays visible: `message`, `page`, `usage`, `stage`, `filename`, `username`, `content_type`, `zip_code` and `has_dob_check` are all logged as written. A field's `sensitive` flag plays no part in it.

When a key you need collides, rename it so it neither is a filtered name nor ends in `_` and one (`step` rather than `state`, `email_count` rather than `has_email`), or write the value into the message text, the second argument. The message, and the text `console.log` writes, are only scrubbed of secret config values. Never log patient data either way.

### Verify a webhook signature

Hint checks no signature on an inbound webhook: it stores the delivery, answers the sender an empty `200`, and then runs the function. Check the signature yourself, over the body exactly as it arrived. `hint.crypto.hmac` and `hint.crypto.timingSafeEqual` answer **at once rather than with a promise**, as `hint.now()` does and unlike every `hint.*` call that reaches Hint or the network — so don't `await` them.

```ts
// functions/stripe_events.ts  —  trigger: { "type": "webhook", "scope": "installation" }
// Manifest: "config": ["STRIPE_WEBHOOK_SECRET"], "models": ["stripe_event"]
export default async function handler(request, ctx) {
  // Stripe signs `<timestamp>.<raw body>` and sends `stripe-signature: t=<timestamp>,v1=<hex digest>`.
  const header = request.headers['stripe-signature'] ?? '';
  const parts = Object.fromEntries(header.split(',').map((pair) => pair.split('=')));
  const expected = hint.crypto.hmac({
    key: await hint.config.get('STRIPE_WEBHOOK_SECRET'),
    message: `${parts.t}.${request.rawBody}`,
  });

  if (!hint.crypto.timingSafeEqual(expected, parts.v1 ?? '')) {
    hint.log('warn', 'stripe: the signature did not match', { invocationId: ctx.invocationId });
    return;
  }
  if (Math.abs(hint.now().getTime() / 1000 - Number(parts.t)) > 300) {
    hint.log('warn', 'stripe: the signature is too old to accept', { invocationId: ctx.invocationId });
    return;
  }

  await hint.data.stripe_event.create({ external_id: request.body.id, type: request.body.type });
}
```

Compare with `hint.crypto.timingSafeEqual`, never `===`: `===` returns as soon as two strings differ, which leaks where they first differed. A webhook run's return value goes nowhere, so a delivery you reject stops at a log line, not at a status.

**Name every encoding.** Each input is read as the encoding it names, and nothing is guessed. A vendor whose secret is hex or base64 must say so — `{ key: secret, keyEncoding: 'hex' }` signs the bytes those digits spell, while leaving `keyEncoding` out signs the digits' own text, and the two digests differ.

- The input encodings are `utf8` (the default for both `keyEncoding` and `messageEncoding`), `hex` and `base64`. **`base64url` is not one of them**: convert it yourself (`-` → `+`, `_` → `/`, then pad to a multiple of 4) and pass it as `base64`. An unknown name throws `hint.crypto.hmac: keyEncoding must be one of utf8, hex, base64`.
- An input that is not valid for the encoding it names is **refused, not truncated**: `hint.crypto.hmac: key is not valid hex`. That refusal matters. `Buffer.from('zz', 'hex')` returns an *empty* buffer, so a key that is not really hex would quietly be signed under no key at all, and the signature check would still look like it was working while accepting anything an attacker signed the same way. Hint throws instead of handing back that digest.
- `algorithm` and `outputEncoding` are allow-lists too, not passthrough to the crypto library: `hint.crypto.hmac: algorithm must be one of sha1, sha256, sha384, sha512` and `hint.crypto.hmac: outputEncoding must be one of hex, base64`. `md5` is not available.
- Each input is at most 5 MB of decoded bytes: `hint.crypto.hmac: message is over 5242880 bytes`.
- When the delivery's body is not UTF-8, `request.rawBody` is absent and `request.rawBodyBase64` holds the same bytes. A vendor that signs the body's exact bytes takes it straight, with no decoding step of your own:

  ```ts
  const body = request.rawBody !== undefined
    ? { message: request.rawBody }
    : { message: request.rawBodyBase64, messageEncoding: 'base64' };
  const expected = hint.crypto.hmac({ key: secret, ...body, outputEncoding: 'base64' });
  ```

### Bodies that are not text

`hint.fetch` carries bytes in both directions, spelled as base64.

- **The response carries `body` or `bodyBase64`, never both.** `body` is the text when the bytes that arrived are valid UTF-8; `bodyBase64` is there instead when they are not, or whenever the call passed `responseType: 'base64'`. `responseType` defaults to `'text'` and takes only `'text'` or `'base64'` — anything else throws `hint.fetch: responseType must be one of text, base64`. So either check which key is present, or ask for `'base64'` and always read `bodyBase64`.
- **`bodyBase64` on the request sends exactly the bytes it spells.** A request carries `body` or `bodyBase64`, not both (`hint.fetch: a request carries body or bodyBase64, not both`), and a string that is not valid base64 throws `hint.fetch: bodyBase64 is not valid base64`. **`{{secret:NAME}}` is not substituted inside `bodyBase64`** — only in headers and in a text `body` — so a byte body cannot carry a secret; send it in a header.
- **The caps count raw bytes**: 256 KB for the request body, 1 MB for the response, both measured on the bytes themselves, so base64 cannot carry more past them. The base64 string is about a third larger than those bytes, though, and it sits in the run's memory against the 128 MB budget alongside anything decoded from it — so a 1 MB download is well over 1 MB of memory by the time it is a `Uint8Array`.

The standard `fetch` wrapper does the base64 itself: give it a `Uint8Array` or `ArrayBuffer` body and read the answer with `bytes()` or `arrayBuffer()`. `hint.withCredentialFetch` sends a byte body on any connection, and hands back the same bytes on a `direct` one; a `proxy` connection answers text only, because hint-api makes that call rather than the runner.

### Limits per run

| | Request runs | Background runs |
|---|---|---|
| Time | 10 s | 60 s |
| Memory (heap and byte arrays together) | 128 MB | 128 MB |
| `hint.fetch` + `hint.withCredentialFetch` | 10 calls | 10 calls |
| `hint.fetch` response | 1 MB | 1 MB |
| `hint.api` (all installations together) | 100 calls | 100 calls |
| `hint.partnerApi` | 100 calls | n/a |
| `hint.data` + `hint.functions.enqueue` | 2,000 calls a minute | 2,000 calls a minute |
| `hint.api` / `hint.partnerApi` / `hint.data` response | 5 MB | 5 MB |
| `hint.crypto.hmac` `key` and `message`, decoded | 5 MB each | 5 MB each |
| One record's `data`, as JSON, all fields together | 64 KB | 64 KB |
| Request body from the page or a webhook | 256 KB | 64 KB payload (enqueue) |
| Response | 1 MB | (ignored) |
| Log | 200 lines / 32 KB | 200 lines / 32 KB |

Outside rate limits do not apply to `hint.api` inside a function; the per-run caps do.

**The 5 MB cap is on each answer Hint hands back**, counted as the bytes of its JSON: one `hint.api`, `hint.api.response` or `hint.partnerApi` call, each page that `hint.api.list` or `hint.partnerApi.list` fetches, and every `hint.data` call, `list` included. Each record staying under 64 KB does not keep a list under it: a `hint.data` list of 1,000 large records can pass 5 MB. Past the cap, the call rejects with a plain `Error` that has no `code` (not a `HintApiError` or `HintDataError`): `hint.data: the response is over 5 MB`, and the same with `hint.api:` or `hint.partnerApi:`. Uncaught, it ends the run `error` with that message. Ask for fewer rows at a time (a lower `limit`, then the next `offset`) when records or rows are large.

### Retries

A background run that ends `error`, `timeout` or `oom` is retried as a new run with `ctx.attempt` one higher, after 30 s, 2 min, 10 min and 30 min (5 attempts in all). `egress_denied` and `rejected` runs are not retried, nor is a run whose `hint.api` found the installation's key deactivated (the practice uninstalled). Request runs are never retried. Write background functions so a retry is harmless: create with the model's `key` and treat `'conflict'` as done.

A background run waits in a queue, and a retry can wait up to 30 minutes, so it runs the revision that is live when it starts, not the one that was live when it was queued. Code that a new revision changes reaches already-queued runs and retries too.

## The page

The page is plain static files from `web/dist/`, served at the app's `<ident>.hintapps.com` site and embedded by Hint in a frame. Hint sets its Content-Security-Policy from the manifest on every deploy:

- Scripts only from the site itself, `https://api.hint.com` and `browserSources.script`. **No inline `<script>`** and no inline event handlers: put the code in a `.js` file.
- `fetch`/XHR only to the site itself and `https://api.hint.com` (plus Hint's file storage, which serves the app's own record files). The page cannot call third parties: do that in a function. A chart file's signed URL is on other storage the page cannot reach: read it with `HintSDK.api.download` ([Reading chart files](#reading-chart-files)).
- Styles from the site, `browserSources.style`, and inline styles. Fonts from the site and `browserSources.font`. Images from the site, `data:`, `blob:` and Hint's file storage. Frames only from `browserSources.frame`.

**What the frame allows.** The page sits two frames deep: the Hint portal frames an embed page on `api.hint.com`, which frames the app's page. Neither frame has a `sandbox` attribute, and Hint sends no `Permissions-Policy` header for either page. Each frame's `allow` attribute lists only what the app's `browser_allow_list` names (`camera`, `microphone`, `geolocation`), and nothing when it is empty. So:

- `window.print()` works. Called from the page, it prints the app's page.
- Downloads work: a link with a `download` attribute to a `blob:` URL the page built saves the file.
- Clipboard writes through `navigator.clipboard` are not delegated: `clipboard-write` is never in the frame's `allow`, and Chromium-based browsers refuse the Clipboard API in a cross-origin frame without it. Let the user copy instead, for example from a read-only field with its text selected.

Load the SDK from the Hint API:

```html
<script src="https://api.hint.com/hint-sdk.js?v=2"></script>
<script src="app.js"></script>
```

Keep the `?v=2`. A browser can hold an older cached copy of `hint-sdk.js` that has no `HintSDK.functions`; the query string makes the SDK a different address, so that copy is never used.

`HintSDK.init`, `HintSDK.user`, `HintSDK.currentPatient`, `HintSDK.interaction`, resizing and the fragment helpers work as on any app ([`provider-api.md`](./provider-api.md#hint-js-sdk)). A Hint App also gets:

| Call | What it does |
|---|---|
| `HintSDK.functions.call(name, { method, query, body, headers, signal })` | Calls a `request` function and resolves with a fetch `Response`: the function's own response, or Hint's `{ status, message }` when the run failed (500), timed out (504), never started (503) or could not be run (502, "The function could not be run": try again). `method` defaults to GET, or POST with a `body`; an object `body` is sent as JSON. Rejects with `HintSDK.FunctionError` (`status`, `code`) when Hint refused the call (404: no such function for this page; 410: the result expired) or after 60 s. A 429 is retried for you. |
| `HintSDK.api(method, path, params)` · `.response` · `.list` | `/api/provider/*` from a practice page, as the pane's session, within `hintApi.pageScopes`. Same contract as `hint.api`; rejects with `HintSDK.ApiError`. |
| `HintSDK.api.download(path)` | The bytes of a chart file, read by Hint, as a `Blob` typed as the file. Same `path`, scope and 5 MB cap as `hint.api.download`, within `hintApi.pageScopes`. Rejects with `HintSDK.ApiError` (`status`, `code`, `body`) on any refusal. |
| `HintSDK.partnerApi(method, path, params)` · `.response` · `.list` | The public Partner API from the `partner_admin` page, as the user who opened it. |

Each of these rejects at once with `code: 'not_hosted_by_hint'` on a page Hint does not host (local files, another server).

A practice page calls only `"scope": "installation"` request functions and the admin page only `"scope": "partner"` ones; the other kind is a 404.

**These calls don't wait for `HintSDK.init`.** `HintSDK.functions`, `HintSDK.api`, `HintSDK.partnerApi` and your own calls to `/api/apps/*` need only the session token in the URL fragment, so start them as the page loads. `HintSDK.init` is what fills `HintSDK.user`, `currentPatient` and `interaction`; on a Hint App, `GET /api/apps/session` also answers the user, the patient id and the interaction id, without it.

**Show a failure on the page.** When a call rejects or answers an error status, replace the loading skeleton with a short message and a way to try again. A skeleton left up forever tells the user nothing and hides the error from whoever is debugging.

**Surface blocked loads while developing.** The page's security policy refuses a script, style, font, frame or request it doesn't allow, and only the browser console says so. Listen for the refusals and show them on the page while you build:

```js
document.addEventListener('securitypolicyviolation', (event) => {
  const blocked = String(event.blockedURI).split('?')[0];
  showDevNotice( // your own function that writes into the page
    `Blocked by the page's security policy (${event.effectiveDirective}): ${blocked}`);
});
```

Drop the query string, as above: it can carry tokens or patient data. Take the notice out, or hide it, before practices use the app.

### Reading chart files

An interaction's files (see [`provider-api.md`](./provider-api.md#downloading-interaction-files)) sign to storage that neither the page's security policy nor a function's `egress` allows, so do not fetch the `url` a `download_url` answers. Ask Hint for the bytes instead:

```js
// page
const blob = await HintSDK.api.download(`/api/provider/interactions/${id}/files/${fileId}/download_url`);
// installation-scope function
const { data, contentType, filename } = await hint.api.download(`/api/provider/interactions/${id}/files/${fileId}/download_url`);
```

- On the page a refusal is a `HintSDK.ApiError` with the `status` and `code` below. In a function, the Provider API's own refusal is a `HintApiError` (`status`, `body`) and Hint's is a plain `Error` with the message.
- Only a single file's `download_url` path is accepted; any other path is a `400` `invalid_path`. Take each `file_id` from the interaction's `files` array.
- The call needs the scope a `GET` of that path needs: `interactions:read` in `hintApi.scopes` for a function, in `hintApi.pageScopes` for the page. Without it: `403` `scope_not_declared`.
- A file over 5 MB is a `422` `limit_exceeded` ("hint.api.download: the file is over 5 MB"). Storage Hint could not read is a `502` `unreachable`. The Provider API's own answers (`404` no such file, `422` a type that cannot be downloaded) pass through.
- It counts as a `hint.api` call: one of a function's 100 per run, and one of the page's `HintSDK.api` 50 per 10 s.
- Interaction ids can contain dots; `hint.api` and `download` accept them in a path.

### The session token

Hint opens the page with an app session token in the URL fragment: `#session=<token>`. The SDK reads it itself. For direct calls to `/api/apps/*`, send it as a bearer token:

```js
const token = new URLSearchParams(location.hash.slice(1)).get('session');
const session = await fetch('https://api.hint.com/api/apps/session', {
  headers: { Authorization: `Bearer ${token}` },
}).then((r) => r.json());
```

`GET /api/apps/session` answers `{ id, surface, scope, app, user, practice, integration, installation, product, access_context, browser_allow_list }`, plus `patient` on clinical surfaces and `interaction` on a clinical interaction. Several surfaces can share one page; branch on `surface`. On `partner_admin` it answers `partner` instead of `practice`, `integration` and `installation` (see below). The token works while the portal session that opened the pane is active and the pane was used in the last 8 hours; reloading the pane issues a new one. Never store or log it.

### The page's records API

On a practice page, the token reads and writes this practice's records (not function-only models or fields):

| Call | What it does |
|---|---|
| `GET /api/apps/models/<model>` | List. `filter[field]=v` or `filter[field][op]=v` (`eq`, `in` comma-separated up to 100, `gt`, `gte`, `lt`, `lte`; declared fields only), `sort=field` or `-field` (default `created_at`), `updated_at[gt]=<iso>` with `include_deleted=true` to poll for changes, `patient=pat-…`, `limit` (default 10, at most 100), `offset`. The `X-Count` header is the number of records on this page, not the total. |
| `GET /api/apps/models/<model>/<id>` | One record. |
| `POST /api/apps/models/<model>` | `{ "data": {…}, "links": [{ "linkable": { "id": "pat-…" } }] }` → 201. |
| `PATCH /api/apps/models/<model>/<id>` | `{ "data": {…} }` changes only the named fields; `links` replaces the links when sent. |
| `DELETE /api/apps/models/<model>/<id>` | Soft delete → 204. |
| `POST /api/apps/models/<model>/uploads` | `{ field, filename, content_type, byte_size, checksum }` (`checksum` is the base64 MD5 of the bytes) → `{ file: { id }, upload: { url, headers } }`. PUT the bytes to `url` with exactly those `headers`, then write `file.id` into the record's file field. |

A record renders as `{ id, model, data, links, created_at, updated_at, deleted_at }`. A file field renders as `{ id, filename, content_type, byte_size, url, expires_at }`; the `url` lasts 5 minutes, so read the record again for a fresh one. There is no batch on the page. Live updates are polling with `updated_at[gt]`.

### Throttles per page token

All `/api/apps/*`: 100 per 10 s and 3,000 per 10 min. On top of that: function calls 20 per 10 s, polls for their results 60 per 10 s, `HintSDK.api` (downloads included) 50 per 10 s, `HintSDK.partnerApi` 50 per 10 s. At most 10 request runs queued or running per installation (from all its practice pages together); past that, a call is a 429 that the SDK retries. Webhook URLs take 300 deliveries a minute each.

## Partner admin page and partner-scope functions

A Hint App can give the partner's own staff a page that works across every installing practice, for example to review, approve or charge. Declare it as the `partner_admin` surface and place it like any other surface. It opens as an **Admin** tab on the product in the partner portal, for the partner's users and for Hint support. Practices never see it.

- **Session:** `GET /api/apps/session` on this page answers `{ id, surface: "partner_admin", scope: "partner", app, partner: { id, name }, product, user, access_context, browser_allow_list }`. There is no practice, installation or patient. `access_context` is `standard` for the partner's users and `platform_support` for Hint support, so the page can hide writes from support if it wants to.
- **`HintSDK.partnerApi(method, path, params)`**, with `.response` and `.list`, calls the public Partner API (`/api/partner/*`) from the page, with the same contract as `HintSDK.api`. Hint runs each call as a key that belongs to the page's session and the user who opened it, so no API key reaches the browser and every call is audited to that user. Endpoints the public Partner API does not list are refused with 403.
- **Partner-scope functions:** a `request` function whose trigger says `"scope": "partner"` runs for the admin page, with no practice. It has `hint.partnerApi`, `hint.api(…, { installation })`, `hint.config` (secrets included), `hint.fetch` to declared egress and `hint.log`. It has no `hint.data`, `hint.functions`, `hint.webhooks` or `hint.withCredentialFetch`: read and write app records with `hint.partnerApi` on `/api/partner/products/:product_id/app/records` ([`api-conventions.md`](./api-conventions.md#custom-app-records-hint-apps)), and list the app's installations, with each one's practice, with `GET /api/partner/installations?partner_product=:product_id`.
- **Limits:** at most 10 partner-scope runs queued or running per admin page, and 20 per app across all its pages; past either, the call is a 429.

## Deploy

Uploading requires custom apps to be enabled on the partner: Hint support turns on Hint Apps per partner. This is a server-side check — don't try to confirm it first, since `GET /api/partner/partner` may not report it. Upload, and if it's off the response says "Custom apps are not enabled for this partner".

```bash
zip -r /tmp/hint-app.zip . -x 'web/node_modules/*' 'web/dist/*'
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/revisions" \
  -H "Authorization: Bearer $API_KEY" \
  -F "code_archive=@/tmp/hint-app.zip;type=application/zip"
```

Poll `GET .../app/revisions` (a bare array) for the revision's `status`. Each revision also carries `service_url`, `commit_sha`, `created_at` and `build_log` — the build's own output, `null` until a build has produced any.

| `status` | Meaning |
|---|---|
| `pending` → `pushed` | The source was accepted and stored. |
| `building` | Hint is checking the manifest and bundling the functions. |
| `built` | The functions are ready, and Hint is deploying the page (usually under a minute). The revision goes live for **every installation** as soon as that deploy finishes. |
| `build_failed` | The manifest, a model, `package.json` or a function bundle was refused. |
| `failed` | The upload itself was refused (for example a server app, or no `hint.app.json` at the root). |

The newest `built` revision whose page has deployed is live; there is no promote step. `service_url` on the revision is the site; open `<service_url>/<page path after web/dist/>` to see the new build.

When a revision ends `build_failed`, **read `build_log` on the revision first** — it carries the actual manifest-validation or bundler error and usually names the key, model, import or file at fault. It is `null` until a build has produced output, so a `pending` or `pushed` revision has none yet. Only when the log doesn't explain the failure, fall back to the usual causes (an invalid or unknown manifest key, a model the manifest names that is missing in that environment, `dependencies` in the root `package.json`, an import of a Node built-in or of a file outside the app, a function bundle over 5 MB, a `cron` more frequent than 5 minutes), and contact [devsupport@hint.com](mailto:devsupport@hint.com) with the revision id if none of those applies either.

### Place the surfaces

After the first upload, place each surface with `POST .../app/surfaces` (`{"surface": {"type": "core_page", "core_page_icon": …, "core_page_icon_label": …}}`, the same fields as a server app's surfaces, **without `source_url`**: Hint serves the page the live manifest declares for that type). Place `partner_admin` the same way. A build warns when the manifest declares a surface no placed surface shows. Placing before the first upload fails, because the app is not yet a Hint App and a server surface needs a `source_url`. Once the app is a Hint App, `source_url` and `localhost_source_url` are ignored if sent.

The fields each surface type takes, on `POST .../app/surfaces` and on `PATCH .../app/surfaces/:id`:

| Surface | Fields |
|---|---|
| `core_page` | `core_page_icon` (a `data:` URI, at most 5 MB; read back as `core_page_icon_url`), `core_page_icon_label` (the sidebar label; keep it to 14 characters), `core_page_auto_adjust_height` |
| `clinical_chart` | `clinical_chart_icon` (a `data:` URI, at most 5 MB; read back as `clinical_chart_icon_url`), `clinical_chart_icon_label` (the label beside the chart icon; keep it to 14 characters) |
| `clinical_interaction` | `interaction_type` (`lab` or `erx`; always send it, since the default, `general`, starts a deprecated partner interaction), `interaction_title`, `interaction_description` |
| `settings` | `settings_label` |
| `partner_admin` | none beyond `type` |

Sending an `..._icon_url` field instead of `..._icon` does nothing: the request field is the `data:` URI.

### Install

A practice installs the app from the marketplace as usual. Hint connects the installation itself: there is no handshake, redirect, `/hint/connect/:code` or practice API key. The product's backend still needs `auth_type: "automatic_headless"`, with no `redirect_url`, so the install completes as a headless activation and Hint follows the product's `post_activation_action` to the app's core page ([how](../create-app/SKILL.md#step-h6-place-the-surfaces)). The app is ready in that practice as soon as the install finishes. In a sandbox, install it in two practices: a Hint App must work unchanged for any practice.

## Debugging

`GET /api/partner/products/$PRODUCT_ID/app/invocations` lists runs, newest first (`function_name`, `status`, `trigger`, `limit` ≤ 100, `offset` filters). Each run has `function_name`, `trigger`, `scope`, `status` (`queued`, `running`, `ok`, `error`, `timeout`, `oom`, `egress_denied`, `rejected`), `attempt`, `started_at`, `duration_ms`, `memory_peak_bytes`, `outbound_calls`, `api_calls`, `partner_api_calls`, `error_message` (the thrown message and its JavaScript stack), `log` and `installation` (null for partner-scope runs). `GET .../app/invocations/:id` shows one. The function's `ctx.invocationId` is the run's id, so log it with anything you report.

There is no local mode: the page only works inside Hint, and functions run only on Hint. Develop against a sandbox partner and practice, and keep pure logic in plain modules you can unit test with any JavaScript test runner.
