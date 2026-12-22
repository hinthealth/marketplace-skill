# Hint Provider API (shared fragment)

The Provider API is what marketplace apps use to read + write practice data on behalf of the practice that installed them.

## Reading the docs

- **MCP server (recommended for agents)**: `https://developers.hint.com/mcp` — install this and the agent can query endpoint definitions, parameters, response schemas, and example payloads natively. Set it up before exploring the API; it'll save hours, and it's the authoritative way to discover field names and object schemas.
- **Inline field reference**: [`provider-api-fields.md`](./provider-api-fields.md) — schema sketch + gotchas for the five most-used resources (patients, memberships, customer_invoices, payments, practitioners). Use this when the MCP server isn't available — it's enough to write client code that returns correct numbers instead of guessing field names. Critical for revenue/membership-count metrics: read it before any chart or KPI work.
- **llms.txt index + per-endpoint `.md`**: when MCP isn't an option, [`https://developers.hint.com/llms.txt`](https://developers.hint.com/llms.txt) lists every guide and reference endpoint with its `.md` URL. Fetch the index once to discover slugs, then `curl https://developers.hint.com/reference/<slug>.md` for any one endpoint's full OpenAPI definition. Example: `couponlistallcoupons-1.md`, `patientlistallpatients-1.md`. Slugs are not perfectly guessable (lowercased tag + operationId, no separator) — start from `llms.txt`, don't hand-derive them.
- **Browsable reference**: https://developers.hint.com/reference — useful as a human-readable view of a specific endpoint. The index page itself is JS-rendered so scraping it is unreliable; use `llms.txt` for programmatic discovery.

## Authentication

All `/api/provider/*` calls use the **practice-scoped access token** returned by `POST /api/partner/installations/connect` (as `api_keys[0].token`) during the `/hint/connect/:code` exchange — NOT the partner-wide `HINT_API_KEY`. Persist the access token server-side, keyed by `(HINT_PRODUCT_ID, practice_id)` (records which products a practice installed on a shared-backend Postgres; the token is the same across a practice's products), and look it up on every Provider API call.

```
Authorization: Bearer <practice_access_token>
```

**428 means you used the wrong key.** If a `/api/provider/*` call returns `428 Precondition Required` ("This action requires a Practice"), you sent the partner-wide `HINT_API_KEY` instead of a practice-scoped access token. The partner API key cannot call `/api/provider/*` directly — every provider call has to be on behalf of a specific practice, scoped via the access token. The 428 is the platform refusing to act without that scope.

**401 on every call after a reinstall means you kept the old token.** Uninstalling the last product ends the practice's token for good, and the next `/hint/connect/:code` returns a new one. Save the token on every connect (see `marketplace-contract.md` > "Save the token on every connect").

### Calling `/api/provider/*` from the embedded UI — use the local proxy

When the embedded surface (Core Page, Clinical Interaction, etc.) needs to call a Provider endpoint **from the browser**, do NOT call `https://api.hint.com/api/provider/...` directly — the browser has no access token (and shouldn't; exposing it would let any page on the embed origin act as the practice). Every such direct call returns `401`.

Instead, route through the template's `/hint/api/provider/*` proxy:

```js
// ✅ RIGHT — local proxy, server attaches the practice's access_token
fetch('/hint/api/provider/patients?limit=10', {
  headers: { 'x-hint-session-key': SESSION_KEY },
}).then(r => r.json());
```

The proxy looks up `session.access_token`, the practice access token from `/hint/connect/:code` that the template joins onto the session (never the handshake's `access_token`), forwards the call to Hint with `Authorization: Bearer <access_token>`, and pipes the response back. Query strings, request bodies, and HTTP methods all pass through unchanged.

A `503 "Practice has not completed headless connect yet"` means the session exists but the access_token hasn't landed yet — the connect callback is still in flight. Retry once after a couple of seconds.

For server-to-server calls (background jobs, webhook handlers) that already have a stored access token but no live session, call `https://api.hint.com/api/provider/...` directly with that token. The proxy is for in-browser code acting on behalf of the currently-loaded practice.

Full template-side code is documented in [`node-template.md` § "Calling Hint's Provider API from the embedded UI"](./node-template.md#calling-hints-provider-api-from-the-embedded-ui).

## Calling another installed partner's API

A practice usually has several partners installed. A Hint App function can call one
of their APIs on the practice's behalf with `hint.withCredentialFetch`: Hint attaches
the credential that partner issued the practice, and the function never holds it. Full
contract in [`partner-credentials.md`](./partner-credentials.md). A self-hosted app
cannot borrow a practice's credential for another partner.

## Endpoint discovery

Use the MCP server (above) for the canonical list of available endpoints, parameters, and response schemas. A few gotchas worth knowing up-front:

- **There is no `GET /api/provider/charges`** as a top-level resource. Read charges inline via `GET /api/provider/customer_invoices?expand=charges`; `/customer_invoices/:id/charges` only takes writes. A bare `/charges` returns 404.
- **There is no `GET /api/provider/invoices`** — partners usually want `customer_invoices` (patient-facing invoices), or `practice_invoices` (what the practice owes Hint).
- **`/api/provider/users` and `/api/provider/practitioners` are NOT the same list.** They overlap but model different concepts and carry different fields, so picking the wrong one means the app silently has the wrong data even when the endpoint returns rows. Pick by what the app actually needs:
  - **`/users`** — staff accounts that can log into the Hint dashboard for the practice (admins, billing staff, schedulers, clinicians who happen to log in). Useful when the app needs "who has portal access" or "list users for an in-app permission picker". `/users` often returns `[]` in fresh sandboxes simply because no one has signed up yet — that's not the only reason to prefer `/practitioners`.
  - **`/practitioners`** — clinicians at the practice with credentialing identity: NPI, specialty, billing identity, signature-on-file, schedule-able. This is what shows up on encounters, what gets attributed in billing, what patients book with. Use this for "list doctors at this practice", "attribute revenue to a clinician", "render the visit-notes author dropdown".
  - The two overlap when a credentialed clinician also has a portal login — but a practitioner without a login is still a practitioner, and a staff user without credentials is not a practitioner. Don't conflate them.
  - **They do join, on an id.** A `/users` row carries `practitioner: { id, name }` — the practitioner linked to that user in the installed practice, or `null` — plus `dob`. Reconcile on that id.

## Prospects and conversion

Use the practice-scoped access token for prospect CRUD at `/api/provider/prospects`
and `/api/provider/prospects/:id`. At least one email or phone must remain present.
Create is not an upsert: prospects in a practice can share a normalized email, so
a repeated email creates another prospect. Hint does not stop a duplicate lead:
search with `q` first and confirm the person on each result (`q` matches part of
an email, and converted prospects need `status=converted`).
`lead_source: { id: "..." }` and
`lead_source_other` are writable; optional attribution can be cleared with `null`.
Unknown or other-practice lead sources return 404.

The seven statuses are `new`, `contacted`, `waitlisted`, `meet_and_greet`,
`qualified`, `disqualified`, and `converted`. All but `converted` are writable;
practices see `waitlisted` as "Waitlist" and `meet_and_greet` as "Meet & Greet".
**Use `status === 'converted'` as the conversion signal**, not a non-null
`patient` link: a prospect can be linked to an account-only billing customer
before conversion.

- **New patient:** `POST /api/provider/patients` with
  `{ ...requiredPatientFields, source_prospect_id: 'pros-...' }`.
  `source_prospect_id` is top-level. Conversion is atomic with patient creation;
  an existing account-only customer belonging to the prospect is promoted in place.
  Unknown/foreign prospects return 404; converted prospects and invalid patient
  data return 422 without creating a patient or converting the prospect.
- **Existing patient:** prospect-to-existing-patient merge is internal to Hint's
  staff workflow. Do not call or recommend an internal merge route. Follow the
  retained prospect's status and patient link when staff merge it in Hint.

Conversion retains the prospect with the same ID, sets `converted`, and emits
`prospect.updated`. Use the returned `patient.id` to read the chosen patient
values. Converted prospects are read-only and cannot
be deleted through CRUD; do not try to close a lead by PATCHing `converted`.

**Polling must query conversions explicitly.** The default prospect list hides
converted records even with `updated_at` or `q`. Page both the default query and
`?status=converted` using the same updated-at window. Lists are flat arrays.
Handle `prospect.created`, `prospect.updated`, and `prospect.destroyed`; there is
no `prospect.converted` event or polling deletion feed. De-duplicate events,
refresh current records, and reconcile periodically. Separately honor
`email_marketing_authorization`; shared email within a practice shares consent.
Independently creating a patient does not guarantee that a matching prospect
is linked or converted.

Prospects remains in beta. Verify endpoint availability through the API reference
or MCP before using API conversion and lead-source writeback, and do not fall
back to an internal route if a requested public operation is unavailable.

## Restarting a cancelled membership

Partners on public API version **2026-07-01 or later** can call
`POST /api/provider/memberships/:id/restart` with a writable practice-scoped key.
Older pinned versions receive 404; upgrade the partner's API version to use this action.
Unpinned partners retain the API's existing newest-behavior convention.

Restart restores the same membership; it does not create another enrollment or convert
sponsored coverage to retail. Check `is_restartable` first. Sponsor and family eligibility
rules still apply; a non-restartable membership returns 422 `Membership is not restartable`.
An already restarted membership also returns 422, so do not blindly retry after an unknown outcome.
Fetch the membership to reconcile its state first.

Call this on the network's original sponsored membership using its practice-scoped key.
An actual restart of an affiliate's synced copy returns 409 `Contact the network to change this membership`.
A `check_price: true` preview of a synced copy returns 200 with that membership unchanged,
matching the dashboard; it does not preview a restarted membership or change the copy.
Restart clears cancellation reasons and eligibility end dates and restores affected members.
It recalculates billing dates; do not assume cancellation/restart has no billing impact.

An empty JSON object uses the existing billing schedule. Optional `next_bill_date` (`YYYY-MM-DD`)
overrides the billing date. Optional `check_price: true` returns a public membership preview and
rolls back the changes; omit it for an actual restart. Both actual and preview requests return
the public membership object.

## Invoice charge categories

`POST /api/provider/customer_invoices/:id/charges` and
`PATCH /api/provider/customer_invoices/:id/charges/:id` accept
`"category": { "type": "medications" }` as well as a practice-specific
`"category": { "id": "cat-..." }`. Standard types match case-insensitively within
that practice. Custom categories require an ID; an ID takes precedence if both
are sent. An unknown ID returns 404 without falling back to type. The global
`POST /api/provider/charges` uses the same category selection rules. Unknown types or types absent from the practice return 422. Existing
invoice and reporting-period edit restrictions still apply. Use the API reference
for the complete list of standard types.

## Charges created without a price

`price_in_cents` is optional on `POST /api/provider/charges`. When omitted, Hint uses
the charge item's price, or 0 if it has none. If no charge item visible to the practice
matched, the charge comes back with `price_defaulted: true`: nobody chose that price.
Sending a price, including an explicit 0, always gives `false`, so send
`"price_in_cents": 0` for a free service. While issuing is blocked for the practice
(below), a charge whose patient's membership sets a flat rate for it (e.g. $5 for all
labs) takes that rate as its price and comes back with `false`.

To clear it, `PATCH /api/provider/customer_invoices/:id/charges/:id` with
`price_in_cents` (0 included) while the invoice is `draft`. It only clears when the
price is applied: a price ignored on an issued invoice, a discounted charge, or a
package or prepaid item leaves `price_defaulted` as it was. A charge on a sponsor
invoice can only be repriced by the practice in Hint. Clients cannot set `price_defaulted` directly.
While issuing is blocked for the practice (below), a defaulted charge with a coverage
discount is the exception: it takes the new price, and the patient's coverage is
applied to that price.

Clearing it one charge at a time does not stop the next order of the same test
arriving defaulted. Send `save_as_item_price: true` with `price_in_cents` on that same
PATCH to publish the charge's charge item at that price: it joins the practice's
catalog, so later charges for that code are priced from it. The catalog takes the unit
price you send, before any coverage discount. It needs permission to manage charge
items - 403 without it - and is ignored when the charge has no charge item, the item is
already published, or no price is applied.

Practices can have issuing blocked while an invoice holds a defaulted charge. Then
`POST /api/provider/customer_invoices/:id/issue` returns 400 with `code: "bad_request"`
and a `message` that does not name the charges, and the invoice stays `draft`. Find
them with `expand=charges` and `price_defaulted: true`, let the user set their price,
then issue again; do not retry the issue unchanged. Check the same field before
issuing if you want to catch it up front.

## Sending customer invoices

Issuing an invoice does not email the patient. Pick one:

- **Hint emails it:** `POST /api/provider/customer_invoices/:id/send_email` sends Hint's invoice email to the invoice owner. It returns 422 when the email can't be sent, for example when the owner has no email address or a previous message bounced.
- **Your app delivers it:** after your own email, text or other message goes out, `POST /api/provider/customer_invoices/:id/mark_as_sent` with `{ "sent_at": "2026-11-02T21:30:00Z" }` (ISO 8601 with a timezone offset, at most a minute ahead of Hint's clock). Omit `sent_at` to record now; `null` returns 422. Hint sends nothing. An `issued` invoice becomes `sent`. `last_sent_at` keeps the latest send, so an older or equal `sent_at` returns 200 and leaves `last_sent_at` unchanged. Reuse the same `sent_at` when retrying the same message. Any status other than `issued` or `sent` returns 422.

Don't call both for one delivery. After `send_email`, Hint marks the invoice sent asynchronously, so the 200 response can still show `issued`.

## Response conventions

Every Provider API client should follow the conventions in [`api-conventions.md`](./api-conventions.md): list endpoints return bare JSON arrays, pagination is `limit`/`offset`, date filters use bracketed operators (`?created_at[gte]=...`), and default scope differs per endpoint (patients hide archived; customer invoices include drafts and voided). Read that file first — getting the response shape wrong silently produces empty results.

## Rate-limited endpoints — keep detail-fetch concurrency low

Detail (`/{id}`) endpoints on `/api/provider/*` rate-limit aggressively — empirically, fanning out detail fetches across a panel of ~80 patients at concurrency 5+ triggers 429s within the first few seconds, and at concurrency 3 still produces multiple retries per fetch. Two relevant endpoints surfaced first:

- `GET /api/provider/patients/{id}/interactions/lab/{id}` — fanning out one fetch per active member of a panel routinely 429s under modest concurrency.
- `GET /api/provider/interactions/{id}` (any type) — same shape.

The list-form siblings (`GET /api/provider/interactions?type=lab&...`) have looser limits and should be the default fetch shape — paginate the list, then only detail-fetch individual records when the UI genuinely needs the full body.

For labs, the list already returns the full lab body: `vendor_order_id`, `order`, `results`, and `report`. A detail fetch of a lab is not necessary to show its results.

**Recommended concurrency caps for partner apps:**

| Workload | Cap |
|---|---|
| General detail fetches behind a user-visible action | ≤3 |
| Backstop / batch fill (24 h refresh, initial seed) | ≤1 |
| Bulk list fetch (paginated `GET /interactions?type=...`) | full speed, but page with `limit=100` and respect any `Retry-After` |

The template's `hintApi()` wrapper handles single-request retries on `429` with exponential backoff, but partners building dashboard-style apps will still need to **gate the fan-out itself**, not just per-request retries — a 100-request burst at concurrency 5 produces a 429 cascade that retries forever even if each individual retry "works". Use a simple semaphore in JS (`p-limit` or a hand-rolled `Promise.all` chunker) or equivalent in your stack.

## Reading interactions

`GET /api/provider/interactions` lists every type, filtered by `type`, `status`, `patient_id`, `created_at` and `updated_at`. Each row has `id`, `type`, `status`, `title`, `body`, `patient_id`, `event_timestamp`, `patient_access`, `created_at`, `updated_at` and `files`. Labs add `vendor_order_id`, `order`, `results` and `report`; `rx` and `erx` add the prescription snapshot.

**Clinical notes: the list says `note`, the detail path says `clinical_note`.** Filter the list with `type=note`, and read one note at `GET /api/provider/patients/{patient_id}/interactions/clinical_note/{id}`. A note's list row carries its `title` but none of its text: `body` is `null`. The text is only on the detail response, as `text` (plain) and `formatted_text` (Markdown), next to `signed` and `author`. Reading every note's text is one detail call per note, so a Hint App function that reads a long chart spreads the work over several runs.

**Vitals: the readings are in `title` only.** A `vitals` row has no measurement fields. Its `title` holds the readings as text, for example:

```json
{
  "id": "inter-v1t4L5678aBc9",
  "type": "vitals",
  "status": "signed",
  "title": "Systolic: 118, Diastolic: 76, Pulse: 72, Temp: 98.6 °F, Height: 68 in, Weight: 165 lbs",
  "body": null,
  "patient_id": "pat-ab12C345DeF6",
  "event_timestamp": "2017-02-05T14:23:00Z"
}
```

There is no detail endpoint for vitals. Treat the `title` text as a display string, not a schema: a reading that is not in it is unknown.

Vitals are written with `POST /api/provider/patients/{patient_id}/interactions/vitals`, which takes these names and units under `vitals` (at least one reading; each unit is required with its reading and refused without it):

| Field | Unit |
|---|---|
| `systolic`, `diastolic` | mmHg; each requires the other |
| `heart_rate` | beats per minute |
| `respiratory_rate` | breaths per minute |
| `spo2` | percent, at most 100 |
| `temp` + `temp_unit` | `C` or `F` |
| `height` + `height_unit` | `INCHES` or `CM` |
| `weight` + `weight_unit` | `POUNDS` or `KILOS` |
| `head_circumference` + `head_circumference_unit` | `INCHES` or `CM` |
| `bmi` | kg/m2, as sent (Hint does not compute it) |
| `growth_percentile` | 0 to 100 |

```json
{ "interaction": { "event_timestamp": "2026-12-01T15:30:00Z",
    "vitals": { "systolic": 118, "diastolic": 76, "weight": 165, "weight_unit": "POUNDS" } } }
```

**Scopes on a Hint App.** The list, `/api/provider/interactions`, needs `interactions:read`. Every path under `/api/provider/patients/...`, the note detail and every interaction create included, falls under the `patients` scope: reading needs `patients:read`, and creating a partner interaction or vitals needs `patients:write`, which allows every write to patients.

## Creating an interaction when the partner has several installed products

`POST /api/provider/patients/{id}/interactions/partner` (and the `/interactions/lab` sibling) attributes
the interaction to one of your installed products, so Hint can reopen the right app later. It works out
which one in this order:

1. `partner_product_id` in the request body, if you send one;
2. the product whose app session minted the API key, when the call comes from an embedded surface;
3. the practice's only installed product of yours, when there is exactly one.

If the practice has installed **more than one** of your products and neither of the first two applies, the
create fails with `400` and a message beginning `Multiple products are installed for this practice`. This
is the common trap for a partner with several marketplace listings: the same code that works at every
single-product practice starts failing at a two-product one, with nothing about the request having changed.

Send `partner_product_id` explicitly whenever your backend knows which product it is acting for — it is
accepted at every practice, single-product ones included, so there is no reason to make it conditional.
The value is the product's `ppro-…` id, and it is validated against that practice's installed products, so
naming a product the practice has not installed is also a `400`.

Calls made from inside an embedded surface do not need it: the session already names the product.

## Partner interactions in the chart

**Create a partner interaction only when the app records something new in the patient's chart.** When a native type fits, write that instead: a clinical note (`/interactions/clinical_note`), a lab (`/interactions/lab`) or a document (`/interactions/document`). Those show in the chart under their own types. Never create placeholder entries to fill the app's tab. An app that only shows data in the chart needs only a `clinical_chart` surface and no interactions.

**What staff see.** The chart's Interactions box gives each installed app with a `clinical_chart` or `general` `clinical_interaction` surface a filter tab, which lists only that app's partner interactions, and an entry under **New** that opens the app (a chart-only app opens its `clinical_chart` page). The tab is there even when it is empty, and no setting hides it.

**Finding your own interaction.** There is no list of a patient's partner interactions: `GET /api/provider/patients/{patient_id}/interactions/partner` answers 404, and `GET /api/provider/interactions` does not return partner interactions or accept `type=partner`. Keep the `id` the create returns, or read it back by the `integration_record_id` you sent: `GET /api/provider/patients/{patient_id}/interactions/partner/{id}` takes either.

**Removing it.** `PATCH /api/provider/patients/{patient_id}/interactions/partner/{id}` with `{ "interaction": { "status": "deleted" } }` takes it out of the chart's Interactions list. The interaction keeps its `integration_record_id`: a create with the same one answers 409 (`There is already a interaction with this integration record id`), with the existing interaction's path in `errors.location`. A later PATCH with another status puts it back in the list.

## Listing appointments

`GET /api/provider/appointments` needs a date range on every call:

```
GET /api/provider/appointments?start_date=2026-12-01&end_date=2026-12-31&limit=100&offset=0
```

- `start_date` and `end_date` are both required, as ISO 8601 dates or datetimes, and both ends are included. `end_date` must not be before `start_date`, and the range may not exceed 31 days. Page through longer periods one window at a time.
- Send the parameters in snake_case. The error for a missing one names it in camelCase ("endDate is required"), but `endDate` in the query is ignored.
- Optional: `patient` (a `pat-…` id), `status` (`unconfirmed`, `confirmed`, `cancelled`; repeat it or comma-separate it), `limit` (default 10, at most 100) and `offset`. `X-Total-Count` carries the total for the range.
- A recurring appointment comes back once per occurrence inside the range. Declined appointments are left out.
- Appointments are a clinical feature. A practice without Hint's clinical features answers `403` with `code: "emr_not_enabled"` ("The EMR feature set is not enabled for this practice"); the same holds for the other clinical endpoints, such as allergies and diagnoses.

## Patient notes

Notes are the short staff notes on a patient's page in Hint, such as "Prefers to be called after 5pm". They are not clinical documentation: use a clinical note interaction (`/api/provider/patients/{id}/interactions/clinical_note`) for that.

```
GET    /api/provider/patients/{patient_id}/notes        → list, newest first
GET    /api/provider/patients/{patient_id}/notes/{id}
POST   /api/provider/patients/{patient_id}/notes        { "content": "..." }
PATCH  /api/provider/patients/{patient_id}/notes/{id}   { "content": "..." }
DELETE /api/provider/patients/{patient_id}/notes/{id}   → 204
```

```json
{
  "id": "not-ab12C345DeF6",
  "patient": { "id": "pat-ab12C345DeF6", "name": "Jordan Rivera" },
  "content": "Prefers to be called after 5pm",
  "flagged": false,
  "created_by": { "id": "ptr-ab12C345DeF6", "name": "Acme Scheduling", "type": "partner" },
  "created_at": "2026-12-01T10:00:00.000000-08:00",
  "updated_at": "2026-12-01T10:00:00.000000-08:00"
}
```

- **The list holds everyone's notes**, not only yours: users and other partners add them too (Hint staff appear as `System Admin`). `created_by.type` is `user` or `partner`. To find your own, keep the `id` of each note you create, or match `created_by.id` to your partner ID (`HINT_PARTNER_ID` on a self-hosted app).
- **You can change or delete only what you created.** Changing the `content` of another creator's note returns `400`, and deleting it returns `403`.
- **There is no `updated_at` filter.** The list pages with `limit` and `offset`, so page the whole list to sync.
- **Only patient notes are available.** The notes on companies and prospects are not on the Provider API.
- **Writes need a writable key.** A read-only key can list and show notes; creating, updating or deleting one returns `403`.
- **On a Hint App, notes fall under the `patients` scope.** Their path starts with `/api/provider/patients`, so reading them needs `patients:read` and writing them needs `patients:write`, which allows every write to patients.

Notes from any creator can also be flagged or unflagged with `PATCH` and `{ "flagged": true }`. `flagged` is ignored on create, so create the note and then flag it. Filter the list with `?flagged=true`; it is the only filter.

## `patient_access` — which interactions the patient can see

Clinical interactions carry a boolean `patient_access` field on both the list (`GET /api/provider/interactions`) and detail endpoints. It is `true` when the interaction has been shared with the patient and is viewable by them, `false` otherwise. Use it to decide what a patient-facing surface should display — do not assume every interaction returned by the Provider API is patient-viewable.

**Labs: show only the PDF report to patients.** For lab interactions, even when `patient_access` is `true`, display only the lab's PDF report (the file under the interaction's `report`/files) to patients — not the raw structured result values. This is a data-display restriction from the lab data source (Health Gorilla). Raw result fields can be used in provider-facing views, but patient-facing surfaces must render the PDF only.

## Downloading interaction files

Clinical interactions carry their attachments as a `files` array on the interaction response, each entry `{ id, filename, type }`. That payload names the files but is not itself downloadable — the raw storage keys are private. To get bytes you exchange a file for a short-lived signed URL through one of two endpoints:

```
GET /api/provider/interactions/{id}/files/download_urls          → every file on the interaction
GET /api/provider/interactions/{id}/files/{file_id}/download_url  → one file, by its `id` from the files array
```

Both return the same element shape (`download_urls` a bare array of them, `download_url` a single one):

```json
{
  "id": "Fah-3TWDJuQ1MSe-lBTiPh",
  "filename": "lab-results.pdf",
  "type": "lab_result",
  "url": "https://practice-bucket.s3.amazonaws.com/...?X-Amz-Signature=...",
  "expires_at": "2026-07-01T12:05:00.000Z"
}
```

**`type` is `null` for most files.** Send every attachment in `files`. Hint stores it and reports `type` as `null`. Lab interactions add two fields. A partner sends the lab's paperwork in `requisition_files` and its report in `result_files`. Those entries come back typed `lab_requisition` and `lab_result`. `type` changes nothing about downloads.

**Only some types get a URL.** A file gets a signed `url` when it is one of these types: images (`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`, `.tif`, `.tiff`, `.heic`, `.heif`) and documents (`.pdf`, `.docx`, `.xlsx`, `.pptx`, `.txt`, `.csv`, `.odt`, `.ods`, `.odp`). Everything else is not downloadable. On `download_urls` an ineligible file stays in the array with `url: null` and `expires_at: null` (so you can tell "not downloadable" from "not returned"). On `download_url` it is a `422`, and an `id` that isn't on that interaction is a `404`.

**URLs are short-lived — sign at download time.** The link expires shortly after it is issued; `expires_at` carries the exact time. Call the endpoint when the user actually clicks download, then redirect to (or fetch) the returned `url` — do not cache it, store it in your DB, or precompute it during a sync.

This is the mechanism behind the labs-PDF rule above: to show a patient a lab's PDF report, take that file's `id` from the interaction's `files` array and fetch its `download_url`.

**Available since API version `2026-07-01`.** Clients pinned to an earlier version get `404` on both routes.

## Deleting one interaction file

A typed file (`lab_requisition` or `lab_result`) is removed by its `id` from the `files` array, the same `id` the single-file download endpoint takes:

```
DELETE /api/provider/interactions/{id}/files/{file_id}
```

A `204` with no body confirms the removal and the file leaves the `files` array.

**It is the only removal for a typed file.** `files: []` on an update leaves `lab_requisition` and `lab_result` entries attached, so a partner that clears `files` and expects a lab's report to go with it keeps seeing it in the array.

**It refuses an untyped file.** An `id` whose `type` is `null` (a file sent through `files`, or one stored before typed files) is a `422` whose message names the path: `File predates typed files; clear it with PATCH files: []`. `files: []` remains the only removal for untyped files, and it removes every one of them on the interaction, including files a provider attached in the Hint UI, so send it only when that is what you mean.

An `id` that isn't on that interaction is a `404`, and so is a second delete of the same `id`. The key needs to manage interactions: a read-only key is refused.

**Available since API version `2026-07-01`**, like the download routes.

## Delta queries via `updated_at[gt]`

List endpoints with an `updated_at` filter (interactions, memberships, patients, etc.) accept the bracket-notation operators `[gte]`, `[gt]`, `[lte]`, `[lt]` — same shape as the `created_at` filter mentioned above. Useful when an app needs "what changed since the last sync" instead of the full list. Each interaction in the response has `created_at` and `updated_at`:

```
GET /api/provider/interactions?type=lab&updated_at[gt]=2026-05-22T18:00:00Z
GET /api/provider/memberships?updated_at[gt]=2026-05-22T18:00:00Z
GET /api/provider/patients?updated_at[gt]=2026-05-22T18:00:00Z
```

Most apps don't need this — fetching the full list on each render, with the template's built-in `429` retry, is the default. The delta operator is the primitive you'd build on for an explicit caching layer; the actual snapshot-and-merge recipe is in [`_common/caching-patterns.md`](./caching-patterns.md) and is only worth reaching for once the symptoms in the next section appear.

## Advanced: caching for fan-out dashboards

Skip this section unless the app is a Core Page dashboard summarizing data across the practice's whole patient panel **and** the partner has hit one of these symptoms in production:

- Cold loads >8 s on a ~80-member panel.
- `429` rate-limit cascades in the logs when multiple users open the surface concurrently.
- The partner explicitly asks for a caching pattern.

If any of those apply, [`_common/caching-patterns.md`](./caching-patterns.md) has the full recipe (snapshot table + snapshot-first render + delta refresh + 24 h backstop + per-practice and global advisory locks + HTML fragment swap on the client). It's ~150 lines of Postgres + JS and adds real complexity — don't bake it into v1 reflexively.

## Hint JS SDK

For surfaces that need real-time practice context (current patient, current interaction, current user), load the SDK in the embedded HTML:

```html
<script src="$HINT_API_URL/hint-sdk.js?v=2"></script>
<script>
  HintSDK.init(() => {
    // Ready — fields below are populated.
  });
</script>
```

The SDK runs inside the iframe Hint embeds, so the host it's served from must match the `$HINT_API_URL` the app is integrated with.

### API surface

| Member | Type | Notes |
|---|---|---|
| `HintSDK.init(callback)` | function | Pass a callback that fires once the SDK has connected to the host. All other members are unsafe to read before `init` resolves. |
| `HintSDK.user` | object | `{ id, name, email, first_name, last_name, phones }`. The currently signed-in staff user. Note: `partner_roles` and `access_context` are NOT on the SDK user object — they are delivered only in the server-to-server handshake payload (see [`marketplace-contract.md`](./marketplace-contract.md#handshake-payload-shape)). Read them on your server, not in the browser. |
| `HintSDK.currentPatient` | object \| null | `{ id, name }` if the user is viewing a patient (clinical_interaction / core_page surfaces); `null` otherwise. |
| `HintSDK.interaction` | object \| null | `{ id }` if the surface is a clinical interaction; `null` otherwise. Most `core_page` and `settings` surfaces will see `null` here. |

Every SDK field is fixed for the lifetime of the surface, `currentPatient` included. Read it once in the `init` callback. If the user switches to another patient on a surface that allows it, Hint tears the embed down and mounts it again with a fresh `init()` carrying the new patient — your page reloads from scratch rather than being notified in place. Keep anything that must survive that reload on your backend, keyed by practice and patient ID, and never build cross-patient state into one surface.

### `HintSDK.api` on Hint Apps

On a Hint App, `HintSDK.api(method, path, params)` calls the Provider API (`/api/provider/*` only) from the page, with the same contract as a function's `hint.api`. Hint runs the call as the pane's session, so no API key reaches the browser. It is not available on apps that run their own server; those call the API from their backend. The rest of a Hint App's page and function contract (`HintSDK.functions`, `hint.api` in functions, limits) is in [`hint-app-runtime.md`](./hint-app-runtime.md).

**The page reads what you grant it; writes belong in functions unless you opt in.** The page runs in the practice user's browser, so anyone signed in to that practice can make its calls from the console. `hint.app.json` therefore holds two lists:

```json
{
  "hintApi": {
    "scopes": ["patients:read", "partner_charges:write"],
    "pageScopes": ["patients:read"]
  }
}
```

- `hintApi.scopes` is what the app's functions may use, including a function the page calls.
- `hintApi.pageScopes` is what the page's own `HintSDK.api` may use. Leave it out, or leave it empty, and the page has no Hint API access: every call fails with `403` (`hint.api: the app does not grant the page the patients:read scope`).
- Each page scope must be declared in `hintApi.scopes`. A `:read` page scope is also allowed when `scopes` declares the same resource's `:write`. Anything else fails the build (`hintApi.pageScopes: "partner_charges:write" is not declared in hintApi.scopes`).
- A scope is `<resource>:read` (GET under `/api/provider/<resource>`) or `<resource>:write` (every method there). The page's calls run read-only unless `pageScopes` lists a `:write` scope.
- Do writes such as creating a partner charge in a function, which checks what it is asked to do before calling `hint.api`. Grant the page a `:write` scope only when any user of the practice may make that write directly.

## What partner apps cannot match exactly

There are a handful of UI-side numbers in Hint that partner apps cannot perfectly reproduce from the public API. Don't chase the gap — flag it to the partner upfront.

- **Active Members KPI**: Hint's UI count and the API count typically differ by 3–5% because Hint's KPI excludes a few edge cases (very-recent activations, in-flight cancellations) that the public API surfaces. See [`provider-api-fields.md`](./provider-api-fields.md) under memberships for the exact field/scope detail. Apps that want a "matches the UI exactly" number should defer to Hint's reporting, not reconstruct it client-side.
