# Hint API Conventions (shared fragment)

The single source of truth for hosts, auth, response shapes, pagination, filtering, and reserved env vars. Other files in this repo link here instead of repeating these rules.

## Hosts

- **Hint API**: `https://api.hint.com` — works with both sandbox (`sbx-` prefix) and live API keys. The key determines the environment, not the host.
- **Hint API (sandbox alias)**: `https://api.sandbox.hint.com` — also exists and returns identical data for sandbox keys. No practical reason to switch; `api.hint.com` works for both so the partner doesn't have to swap hosts when promoting from sandbox to live.
- **Partner Portal**: `https://app.hint.com` — single portal for both sandbox and live; partners switch between workspaces inside it.

**Rule:** set `$HINT_API_URL=https://api.hint.com` for both sandbox and live work. The `sbx-` prefix on the API key picks the environment; the host stays the same.

## Authentication

All Partner + Provider API calls use a bearer token:

```
Authorization: Bearer <api_key_or_access_token>
```

Two distinct token types:

- **Partner API key** — partner-wide, set via `HINT_API_KEY` env var on the deployed service. Used to call `/api/partner/*`.
- **Practice access token** — practice-scoped, returned by `POST /api/partner/installations/connect` (in `api_keys[0].token`) during the `/hint/connect/:code` exchange. Used to call `/api/provider/*` on behalf of a specific practice. Persist this server-side keyed by `(HINT_PRODUCT_ID, practice_id)` to record which products a practice installed (the token is the same across a practice's products on one backend, since they share one integration).

Never use the partner API key for `/api/provider/*` calls — those need the practice-scoped token or they leak cross-practice data.

## User-Agent

An app built or retrofitted with this skill sends this `User-Agent` on every call it makes to the Hint API:

```
User-Agent: <app-slug>/<app-version> (hint-marketplace-skill/1.0.0)
```

`<app-slug>` is the product's `slug` (or the app name, lowercased and hyphenated, if the product has none) and `<app-version>` is the app's own version. Keep the `hint-marketplace-skill/1.0.0` token exactly as written: Hint uses it to tell integrations built with this skill apart from other API clients. Set the header once, in the app's Hint API client, so every call carries it. The Node template does this in `hintApiWith`. HTTP libraries send their own default `User-Agent` (`axios/1.7.2`, `node`, `python-requests/2.32`) unless you replace it.

## List-endpoint response shape

`GET /api/partner/*` and `GET /api/provider/*` list endpoints return **bare JSON arrays**, not `{patients: [...]}` or `{data: [...]}`. Parse with `Array.isArray(res) ? res : []` and iterate directly. Do NOT do `res.patients || res.records || []` — that silently produces an empty array.

## Pagination

Use `limit` + `offset` (not `page` / `page_size`):

```
GET /api/provider/patients?limit=50&offset=100
```

Max `limit` is 100, and a larger value is silently treated as 100. Always send `limit` of 100 or less, then keep incrementing `offset` until a page returns fewer rows than the `limit` you sent. `X-Total-Count` gives the total matching your filters (ignoring `limit`/`offset`); `X-Count` is the rows on this page.

Offset pages are not a snapshot: rows created, deleted or edited mid-run can shift between pages. De-duplicate by `id`.

## Date filters

Timestamp fields that an endpoint documents as filters accept bracketed operators:

```
GET /api/provider/customer_invoices?created_at[gte]=2026-01-01&created_at[lte]=2026-12-31
```

The operators are `[gte]`, `[gt]`, `[lte]`, `[lt]`. There is no `[eq]`; it returns a 500. For a single day use `[gte]` that day and `[lt]` the next day. This is the most common filter idiom after pagination.

Only filter on parameters the endpoint's reference page lists. Unknown filter names are silently ignored, so a typo, or a field that appears in the response but isn't a filter (for example `paid_at` on customer invoices), returns every row unfiltered.

## Sandbox `created_at` is the seed-run timestamp

In sandbox, every record's `created_at` (patient, membership, invoice, payment) is the timestamp of the seed run that loaded the data — they're all within seconds of each other. Any chart bucketed on `created_at` will be flat-flat-flat-spike-on-seed-day for every metric. Bucket by domain dates instead: `joined_practice_date` (patients), `start_date` / `end_date` (memberships), `paid_at` / `date` (invoices, payments), `bill_date` / `next_bill_date` (membership billing). This is the correct choice in live too — patients are sometimes backdated for compliance, memberships start mid-period, etc.

## Default scope differs per list endpoint

- **Patients** exclude archived patients by default. `?filter=archived` returns only archived patients. There is no option that returns both; make two calls.
- **Customer invoices** include every status, `draft` and `cancelled` (voided) included. Filter with `status[]=paid&status[]=issued` (repeated brackets; a comma list like `status=paid,issued` matches nothing).

If a partner app shows "no records" and the practice expects to see some, check the endpoint's default scope first.

## Reserved env vars

Hint sets these automatically on every Hosted-Mode deploy. Self-Hosted Mode apps set them themselves. Partner-supplied values for these keys are ignored on Hosted Mode.

| Var | Purpose |
|---|---|
| `HINT_API_URL` | Base URL of the Hint API. Use `https://api.hint.com` for both sandbox and live. |
| `HINT_API_KEY` | Partner-wide API key for `/api/partner/*` calls. NOT used for `/api/provider/*` (those need the practice-scoped access token from `/hint/connect/:code`). |
| `HINT_PARTNER_ID` | Stable partner ident (e.g. `ptr-...` / `sbx-ptr-...`). Useful for log scoping. |
| `HINT_PRODUCT_ID` | Stable ident (e.g. `ppro-...`) of **this app's own product**. A backend's Postgres is shared by every app whose product is on that backend; key per-product data (e.g. the practice access-token store) by this value to record which products a practice installed. (The token itself is the same across a practice's products on one backend — they share one integration — so this is for tracking, not credential isolation.) |
| `HINT_WEBHOOK_SECRET` | Used to verify the `X-Hint-Signature` header on `POST /hint/handshake`. The partner finds this in the Partner Portal under **Webhook Settings → Webhooks Signature Key** (the key belongs to the selected backend; most partners have one). |
| `DATABASE_URL` | Postgres connection string (only present when the auto-provisioned sibling database is connectable). See [`DATABASE_URL` and TLS](#database_url-and-tls). |

### `DATABASE_URL` and TLS

On Hosted Mode, `DATABASE_URL` points at the sibling database over a private network: an internal host, no port, no `sslmode`. The database has no public access, so only services in Hint's hosting environment can reach it.

- **Default:** use the URL as-is. The connection is unencrypted on the private network, which is acceptable.
- **To encrypt anyway:** pass `ssl: { rejectUnauthorized: false }` to the client, e.g. `new Pool({ connectionString: process.env.DATABASE_URL, ssl: { rejectUnauthorized: false } })`. The server's certificate is self-signed and cannot be verified, so this encrypts without authenticating the server; the private network is what protects the connection. This setting on the database client is expected, not a vulnerability.
- **Do not add `sslmode` to the URL.** node-postgres treats `sslmode=require` (and `verify-full`) as full verification, which fails on the self-signed certificate, and URL parameters override the client's `ssl` option. `sslmode=no-verify` works only in node-postgres and breaks libpq-based clients (psql, Ruby `pg`, psycopg).

Self-Hosted Mode apps bring their own database and follow their provider's TLS guidance.

## Webhook event subscriptions

Marketplace apps that want push-based updates (instead of polling `/api/provider/*`) register a webhook URL that Hint POSTs events to.

**Register a webhook endpoint:**

```bash
curl -X POST "$HINT_API_URL/api/partner/webhook_endpoints" \
  -H "Authorization: Bearer $HINT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"webhook_url": "https://yourapp.example.com/hint/events"}'
```

There is **no per-endpoint event filter today** — a registered endpoint receives every event the partner's integrations emit. The endpoint should ignore event types it doesn't care about.

**Discover which event types fire:**

```bash
curl "$HINT_API_URL/api/partner/webhook_events" \
  -H "Authorization: Bearer $HINT_API_KEY"
```

Returns a flat array of `resource.action` strings (e.g. `["company.created", "customer_invoice.paid", "patient.inactive", ...]`) scoped to the partner's pinned API version, and it matches what delivery will actually send. Use this list to know what event types your handler may see. New `resource.action` pairs may be added without an API version bump — implementations should `default:` ignore unknown types rather than reject. Retiring a pair does take a version bump: `integration.activated` and `integration.deactivated` were retired in `2026-07-01`, so handle `installation.activated` / `installation.deactivated` instead — one per practice install rather than one for the whole integration.

**Payload shape** delivered to `webhook_url`:

```jsonc
{
  "id":          "evt-...",                       // event ident
  "type":        "patient.created",               // <resource>.<action>
  "practice_id": "prc-...",                       // which practice triggered it
  "created_at":  "2026-05-26T14:23:00.000Z",
  "object":      { ...full resource snapshot... } // shape matches GET /api/provider/<resource>/:id
}
```

The `object` field carries the resource snapshot — its shape matches the corresponding `GET /api/provider/<resource>/:id` response, so client code that already parses that endpoint can reuse the same field accessors.

**Signature verification.** Each request carries an `X-Hint-Signature: sha256=<hmac>` header — HMAC-SHA256 of the raw request body, keyed by the backend's webhook signature key (Partner Portal → Webhook Settings → Webhooks Signature Key, mirrored to the `HINT_WEBHOOK_SECRET` env var on Hosted Mode deploys). Compute the expected signature on receipt and reject mismatches. [`node-template.md`](./node-template.md) ships a Node implementation that wires this up correctly.

**Timeouts and retries.** Hint allows 5s to connect and 20s to respond; anything slower is cut and counted as a failure, as is any non-2xx. Failures retry hourly for up to 72 attempts, and 100 accumulated failures mute the integration — then at most one delivery per hour until one succeeds, everything else dropped. Acknowledge with a 2xx immediately and work in the background: a synchronous handler gets cut at 20s and sees the event again even though its work succeeded. Deliveries are visible via `GET /partner/webhook_requests`.

## Services list contains only web services

`GET /api/partner/products/:product_id/app/services` returns the partner-managed web services (the ones running the partner's code). Pick the row with `status: 'active'` and read `service_url` for `$APP_URL`. Most apps have exactly one web service.

The auto-provisioned Postgres sibling that backs `DATABASE_URL` is managed entirely by Hint and is not exposed via the API. The connection string is delivered via the `DATABASE_URL` env var injected into the web service.

## Custom app records (Hint Apps)

A Hint App keeps its data in Hint: models the partner declares (`/api/partner/products/:product_id/app/models`), and records that each belong to one practice that installed the app. The partner reads and writes those records with its partner API key under `/api/partner/products/:product_id/app/records`. They are partner endpoints, so no practice access token is involved.

| Call | What it does |
|---|---|
| `GET records?model=<model id>` | One model's records across every installing practice. Add `installation=<installation id>` for one practice. |
| `GET records/:id` | One record, a deleted one too. |
| `POST records` | Body `{ "model", "installation", "data", "links"? }`. `installation` is required: it picks the practice. A model's declared key is unique per practice: a second record with the same key in that practice is a 409 (`"A record with this key already exists"`), and the same key in another practice is another record. |
| `PATCH records/:id` | Body `{ "data", "links"? }`. Changes only the fields `data` names. |
| `DELETE records/:id` | Soft-deletes. `include_deleted=true` lists it again. |

- **Listing** takes the app data API's query: `filter[<field>]=<value>` or `filter[<field>][<op>]=<value>` (`eq`, `in`, `gt`, `gte`, `lt`, `lte`; declared fields only, unknown ones are a 400), `sort=<field>` or `sort=-<field>`, `updated_at[gt]=<time>` with `include_deleted=true` to poll for changes, and `limit` (at most 100) / `offset` with `X-Count` / `X-Total-Count`.
- **Response:** `{ id, model: { id, name }, installation: { id, practice: { id, name } }, data, sandbox, created_at, updated_at, deleted_at }`, plus `links` on a single record. A record whose installation was removed still names that installation and its practice.
- **Nothing is masked.** Sensitive and function-only fields come back with their values. The model's schema marks `sensitive` fields, so mask them in any UI that shows records. Every read is in Hint's read audit under the partner.
- **Function-only fields are writable here.** `function_only` keeps a field from the app's page, not from the partner: create and update may set them, as the app's functions can.
- **Removed installations:** an installation that was deactivated (the practice uninstalled the app) or deleted counts as removed. Its records stay readable, and every write to them (and any create naming that installation) is a 409.
- **Practice ids:** get the installation ids, and which practice each belongs to, from `GET /api/partner/installations?partner_product=<product id>`.
- **Not on this API:** batch writes, bulk creates and delete-by-filter are for the app's functions only. File uploads go through the app's page or functions; records return each file with a short-lived link.
- **Sandbox and live never mix:** a sandbox key sees only sandbox installations and records, and a live key only live ones.
- **Attribution:** a write by the key records the key as the record's author and in its history.

## Partner admin page and partner-scope functions (Hint Apps)

A Hint App can give the partner's own staff a page that works across every installing practice, for example to review, approve or charge. Declare it as the `partner_admin` surface in `hint.app.json` (`"surfaces": { "partner_admin": "web/dist/admin.html" }`) and place it like any other surface. It opens as an **Admin** tab on the product in the partner portal, for the partner's users and for Hint support. Practices never see it.

- **Session:** `GET /api/apps/session` on this page answers `{ id, surface: "partner_admin", scope: "partner", app, partner: { id, name }, product, user, access_context, browser_allow_list }`. There is no practice, installation or patient. `access_context` is `standard` for the partner's users and `platform_support` for Hint support, so the page can hide writes from support if it wants to.
- **`HintSDK.partnerApi(method, path, params)`**, with `.response` and `.list`, calls the public Partner API (`/api/partner/*`) from the page, with the same contract as `HintSDK.api`. Hint runs each call as a key that belongs to the page's session and the user who opened it, so no API key reaches the browser and every call is audited to that user. Endpoints the public Partner API does not list are refused with 403. Calls are limited to 50 per 10 seconds per page.
- **Partner-scope functions:** a `request` function whose trigger says `"scope": "partner"` runs for the admin page, with no practice: `HintSDK.functions.call(name, …)` from the admin page reaches only these, and a practice page reaches only `"scope": "installation"` ones (the other kind is a 404). Every other trigger type is `installation` only. A partner-scope function has `hint.partnerApi` (as the page's session key), `hint.config` (secrets included), `hint.fetch` to declared egress and `hint.log`. It has no `hint.data`, `hint.functions`, `hint.webhooks` or `hint.withCredentialFetch`; read and write app records with `hint.partnerApi` on `/api/partner/products/:product_id/app/records`.
- **One practice's Hint data:** `hint.api(method, path, params, { installation: "inst-…" })` in a partner-scope function runs as that installation's integration key, within the manifest's `hintApi.scopes`, so no key enters the function. The installation must be one of this app's and installed: another app's is a 404, and one removed, deactivated or not yet active is a 409. Without `{ installation }` the call throws. An installation-scope function cannot name an installation.
- **Limits:** 100 `hint.api` calls per run across every installation it names, and a separate 100 `hint.partnerApi` calls. At most 10 partner-scope calls queued or running per admin page, and 20 per app across all its pages; past either, the call is a 429.
- **Runs** appear in `GET /api/partner/products/:product_id/app/invocations` with `scope: "partner"`, `installation: null` and `partner_api_calls` next to `api_calls`. Installation-scope runs carry `scope: "installation"` and their installation.
