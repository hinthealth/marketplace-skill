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
- **Practice access token** — practice-scoped, returned by `POST /api/partner/installations/connect` (in `api_keys[0].token`) during the `/hint/connect/:code` exchange. Used to call `/api/provider/*` on behalf of a specific practice. Persist this server-side keyed by `(HINT_PRODUCT_ID, practice_id)` to record which products a practice installed (the token is the same across a practice's products on one backend, since they share one integration). **Overwrite it on every connect:** a reinstall issues a new token and the old one returns `401` for good (see `marketplace-contract.md` > "Save the token on every connect").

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

A server app reads these names from its environment. The partner sets them on their deployment; keep the names exact.

| Var | Purpose |
|---|---|
| `HINT_API_URL` | Base URL of the Hint API. Use `https://api.hint.com` for both sandbox and live. |
| `HINT_API_KEY` | Partner-wide API key for `/api/partner/*` calls. NOT used for `/api/provider/*` (those need the practice-scoped access token from `/hint/connect/:code`). |
| `HINT_PARTNER_ID` | Stable partner ident (e.g. `ptr-...` / `sbx-ptr-...`). Useful for log scoping. |
| `HINT_PRODUCT_ID` | Stable ident (e.g. `ppro-...`) of **this app's own product**. If several of your apps share one database, key per-product data (e.g. the practice access-token store) by this value to record which products a practice installed. (The token itself is the same across a practice's products on one backend — they share one integration — so this is for tracking, not credential isolation.) |
| `HINT_WEBHOOK_SECRET` | Used to verify the `X-Hint-Signature` header on `POST /hint/handshake`. The partner finds this in the Partner Portal under **Webhook Settings → Webhooks Signature Key** (the key belongs to the selected backend; most partners have one). |
| `DATABASE_URL` | Postgres connection string for the app's session + practice-token store. Any Postgres works; follow its provider's TLS guidance. |

## Webhook event subscriptions

Marketplace apps that want push-based updates (instead of polling `/api/provider/*`) register a webhook URL that Hint POSTs events to.

**Register a webhook endpoint:**

```bash
curl -X POST "$HINT_API_URL/api/partner/webhook_endpoints" \
  -H "Authorization: Bearer $HINT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"webhook_url": "https://yourapp.example.com/hint/events"}'
```

**Configure subscriptions on the backend.** In sandbox, select all available event types to see what Hint sends. Before going live, subscribe only to the event types your app uses. If unwanted events arrive, remove them from your backend's subscriptions. The selection applies to all of that backend's webhook endpoints.

- **Partner Portal:** Open **Webhooks → Settings**, select your backend if you have more than one, and open **Listened Events**. Select **All** in sandbox. In production, select **None** to clear listed events, select the events your app uses, and click **Save**.
- **API:** With your partner API key, call [Update Partner Backend](https://developers.hint.com/reference/backendupdatebackend) (`PATCH /api/partner/backends/{id}`) with the complete `listened_events` list to keep, for example `{"listened_events":["patient.created","membership.updated"]}`. This replaces the current list. Replace `*` or a resource wildcard such as `patient.*` with individual event types to stop receiving an event covered by the wildcard.

See [Configure webhook subscriptions](https://developers.hint.com/reference/webhooks#configure-webhook-subscriptions).

**Discover which event types fire:**

```bash
curl "$HINT_API_URL/api/partner/webhook_events" \
  -H "Authorization: Bearer $HINT_API_KEY"
```

Returns a flat array of `resource.action` strings available for the partner's pinned API version. The backend's subscriptions determine which event types its endpoints receive. New event types can be added without a new API version. The registry also includes `practice.destroyed`, which is never sent (see below).

Starting with `2026-07-01`, use `installation.activated` and `installation.deactivated` for each practice install. Earlier versions use `integration.activated` and `integration.deactivated` for the shared integration.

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

For these types, `object` matches the response named here:

| Types | `object` matches | Sent when |
|---|---|---|
| `user.created` / `.updated` / `.destroyed` | One row of `GET /api/provider/users`. `product_users` has one entry for each product your partner account owns that the user belongs to, with the user's roles in it, and on `destroyed` no longer includes the practice the user left, so it is usually empty. | `created`: a user joins the practice. `updated`: the user's email, name or phones change, or the user is added to your app, removed from it, given access when the practice installs it, or has their roles in it changed. A role change in another partner's product sends `updated` too, so an `updated` can carry no visible change. `destroyed`: the user leaves the practice. |
| `plan.created` / `.updated` / `.destroyed` | One row of `GET /api/provider/plans`: `id`, `name`, `plan_type`. | Sent for the plan types that list returns (`retail`, `company`, `sponsor_fixed_fee`). Creating a plan of one of these types, or moving a plan's type into them, sends `created`; moving it out sends `destroyed`. `updated` is sent when `name` or `plan_type` changes. Deleting a plan sends `destroyed`. |
| `lead_source.created` / `.updated` / `.destroyed` | One row of `GET /api/provider/lead_sources`. | `updated` is sent when the name changes. Deleting a lead source sends `destroyed`. |
| `membership_member.created` / `.updated` / `.destroyed` | `GET /api/provider/memberships/:id/members/:id`. The object carries no membership id. | A member is added to a membership, changed, ended (`updated`, with its `end_date`) or removed. Deleting a membership sends `destroyed` for each member. A patient removed before being billed and added back is a new member with a new `id`; a billed member is ended rather than removed, so its `id` gets `updated`. |
| `sponsorship.created` / `.updated` / `.destroyed` | `GET /api/provider/companies/:id/sponsorships/:id`. The object carries `family` and no company id. | `created`: a sponsorship is added through `POST /api/provider/companies/:id/sponsorships`. `updated`: its type, external id or eligibility changes (an employer eligibility file upload sends it only when a row changes the type or external id, or makes the sponsorship ineligible or eligible); its family changes, for example approved, denied, or made ineligible or eligible; or its employer is deactivated or reactivated. A family or employer change sends one event per sponsorship, a few minutes after the change. `destroyed`: one per deleted sponsorship. Deleting a family, or deleting its subscriber through `DELETE /api/provider/companies/:id/sponsorships/:id`, deletes every sponsorship in the family, and each sends one. |

Some member changes arrive only as `membership.*`: enrollment through online signup or an employer, a member added through the patient portal's add-member form, members of a membership synced through a network, and any change to a member's status, rate or end date that comes only from its membership changing, such as cancelling or restarting the whole membership, a plan change that remaps special rates, or a scheduled plan change taking effect. Re-read the members on a `membership.*` event when the app needs every change. A membership bought at patient portal checkout does send `membership_member.created`.

A sponsorship's `eligible_to_enroll` can flip at midnight Pacific with no event, when a stored eligibility end date arrives ([`provider-api-fields.md` § Sponsorship](./provider-api-fields.md#sponsorship--get-providercompaniescompany_idsponsorships)).

**More changes that send an existing type:**

- `location.updated` when the practice address changes (the practice's business location shares it), and for each location in a group when the group is renamed.
- `practitioner.updated` when the practitioner's locations change: a location linked, unlinked or deleted. The object's `locations` lists the current set.
- `practice.updated` when the practice's Clinical fax changes. The fax is in `phones` with `type: "fax"`.
- `practice.deactivated` when the practice is deactivated, including to the integrations that deactivation switches off. `practice.destroyed` is in the event list and is never sent: deleting a practice deactivates it first, so handle `practice.deactivated`.

**Deleted records.** Delivery order is not guaranteed. An `*.updated` whose record is deleted before Hint sends it is still delivered, and it can arrive after the record's `*.destroyed`, so ignore an `*.updated` for a record the app has already removed. Not every deletion sends a `*.destroyed`: a practice sends `practice.deactivated` instead (above), and merging two patients who are both sponsored by the same employer, or Hint support ending memberships in bulk and removing their employer details, can delete sponsorships without a `sponsorship.destroyed`. A `sponsorship.destroyed` sent because its family was deleted, or a `sponsorship.updated` delivered after that delete, carries `family` as `null`, so decode it as nullable, and `is_subscriber` and `eligible_to_enroll` as `false`. Its eligibility dates are the sponsorship's own, without the family's.

**Signature verification.** Each request carries an `X-Hint-Signature: sha256=<hmac>` header — HMAC-SHA256 of the raw request body, keyed by the backend's webhook signature key (Partner Portal → Webhook Settings → Webhooks Signature Key, the value the app reads as `HINT_WEBHOOK_SECRET`). Compute the expected signature on receipt and reject mismatches. [`node-template.md`](./node-template.md) ships a Node implementation that wires this up correctly.

**Timeouts and retries.** Hint allows 5s to connect and 20s to respond; anything slower is cut and counted as a failure, as is any non-2xx. Failures retry hourly for up to 72 attempts, and 100 accumulated failures mute the integration — then at most one delivery per hour until one succeeds, everything else dropped. Acknowledge with a 2xx immediately and work in the background: a synchronous handler gets cut at 20s and sees the event again even though its work succeeded. Deliveries are visible via `GET /partner/webhook_requests`.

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
- **Not on this API:** batch writes, bulk creates and delete-by-filter are for the app's functions only. File uploads go through the app's page; records return each file with a short-lived link.
- **Sandbox and live never mix:** a sandbox key sees only sandbox installations and records, and a live key only live ones.
- **Attribution:** a write by the key records the key as the record's author and in its history.

## Hint App runtime

Everything a Hint App's code sees (the manifest, functions and their `hint.*` calls, the page's `HintSDK.functions` / `HintSDK.api` / `HintSDK.partnerApi`, the `partner_admin` page and partner-scope functions, limits, deploys and the run log on `GET /api/partner/products/:product_id/app/invocations`) is in [`hint-app-runtime.md`](./hint-app-runtime.md).
