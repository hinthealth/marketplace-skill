# /hint-marketplace-create-app — Build and Deploy a Hint Marketplace App

Build and deploy a fully working partner app to the Hint marketplace. This skill guides you through building a Hint App that Hint runs for you, or registering a server you host yourself, and configures everything needed for practices to install and use it.

## Platform URLs

Set `$HINT_API_URL=https://api.hint.com` for both sandbox and live work (Partner Portal at `https://app.hint.com`). Full conventions: [`_common/api-conventions.md`](../_common/api-conventions.md).

**IMPORTANT**: Don't name underlying infrastructure providers, code hosts, or background-worker systems in any user-facing copy you generate (READMEs, install instructions, error messages, descriptions). Refer to the platform as "Hint" — the Hint API, Hint Partner Portal, Hint Apps. A Hint App's page is served at `<ident>.hintapps.com` — a Hint-owned domain — so the URL itself doesn't leak the underlying provider.

## Send Hint Feedback

If this skill, Hint's docs, the Hint API or the Hint MCP server gets in your way (a wrong or unclear step, a response that doesn't match the docs, something Hint can't do), offer to tell Hint. Note each problem as you hit it. Just before your final report, or when you stop because you are stuck, fetch https://raw.githubusercontent.com/hinthealth/marketplace-skill/main/_common/feedback.md and follow it. Send nothing until the user has agreed to share feedback with Hint: that file says how to ask, and they only need to agree once. If nothing got in your way, send nothing and don't ask. Never include patient information, credentials or the app's source code.

## Before You Write Code: What Needs a Person

Some steps need a person: someone signing in to Hint, or Hint support changing a setting. Settle them before you write any code, so the build doesn't stop halfway. Go through this list with the user once you know what the app does (below), and say which items apply:

- [ ] **A sandbox partner API key** (`sbx-…`), from the Partner Portal or, on a practice-initiated start, the practice's App tab. See [Setting Up a Sandbox Partner](#setting-up-a-sandbox-partner).
- [ ] **Hint Apps enabled for the partner** (Hint App only). Hint support turns it on; nobody else can. [Step 1](#step-1-verify-partner--gather-context) checks what it can.
- [ ] **Permission for another product**, when the partner already has one and this app needs its own ([Step 1](#step-1-verify-partner--gather-context) decides). Hint support allows a partner more than one product.
- [ ] **A sandbox practice the user can sign in to** as someone allowed to manage its integrations, such as a practice admin. Installing the app is done in the browser, by that person; the API can't do it for them.
- [ ] **Hint's clinical features on the sandbox practice**, when the app reads or writes clinical data (appointments, allergies, diagnoses and other clinical records). Without them those endpoints answer `403` `emr_not_enabled`. An admin of the partner, signed in to the live partner in the Partner Portal, creates a clinical account for the sandbox practice from the **Sandboxes** section. The practice also needs patients with the clinical data the app reads.
- [ ] **Credentials for each outside service** the app calls, and the agreements that cover sending it patient data (see [Where patient data goes](#where-patient-data-goes)).

Anything that needs Hint support goes to [devsupport@hint.com](mailto:devsupport@hint.com) with the partner's `ptr-…` id. Ask the user to send those requests now rather than after the app is built.

## Getting Started

> The Hint portal suggests the phrases "Use the marketplace skill in hosted mode" and "Use the marketplace skill in managed hosted mode". Either one means **Hint App**. The managed form also means a practice-initiated start (below).

### Practice-initiated start

If the user's phrase was the managed one, they came in from the **App** tab in the Hint practice Developers section. In that case:

- The sandbox partner + practice + API key are already provisioned for them; **skip the "Setting Up a Sandbox Partner" section below entirely**.
- They copy the sandbox API key from the practice App tab (not the Partner Portal). If they don't have one yet, point them at `/admin/developers/app` in their practice account.

Then ask what the app does, as below, and skip straight to Step 1. The app is a Hint App.

### Regular partner mode

Ask the user one question: **What does your app do?** Get a description of the app they want to build. Examples:

- "A patient messaging tool that lets practitioners send secure messages"
- "A lab results viewer that displays clinical data"
- "A billing dashboard showing charges and payments"

The user may not be a developer. Decide the hosting and the surfaces yourself from the description, then tell them what you chose in a line or two, so they can correct it before you build ("I'll build this as a Hint App with a page in the sidebar and a settings page."). Ask only when the description leaves a real choice open.

**Hosting.** Build a **Hint App** unless the user says they already have code or a server for this app, or asks to host it themselves; only then bring up Self-hosted.

- **Hint App** — Hint runs the whole app: a static front end, server-side functions in Hint's JavaScript runtime, and records stored in Hint. There is no server, database, handshake or API key in the app's code, and the app can add a `partner_admin` page for the partner's own staff that works across every practice. It fits any app whose server would only call the Hint API, call a few outside APIs, and store per-practice data. Hint has to enable custom apps (Hint Apps) for the partner first; Step 1 checks this before anything is built. The contract is [`_common/hint-app-runtime.md`](../_common/hint-app-runtime.md).
- **Self-hosted** — The partner already has (or will deploy) the app on their own infrastructure. The skill only registers their URLs with Hint and confirms the marketplace contract. Any stack works.

**Surfaces.** Pick the ones the description calls for; most apps need one or two:

- **Core Page** (`core_page`) — a full-page app accessible from the sidebar. Pick it for tools and anything that works across patients; a report or dashboard is a Report instead.
- **Report** (`report`) — a full page listed under **Reports** in the practice's left nav, next to Hint's own reports. Pick it instead of a Core Page when the user wants a report or a dashboard. An app may place several, one per report; each is labeled via `report_label` on the API (defaults to the app name).
- **Clinical Interaction** (`clinical_interaction`) — a tab inside one of Hint's own interactions, for a specific patient. Set `interaction_type` to choose which: `lab` appears as a tab inside the Lab Order interaction; `erx` appears as a tab inside a new Rx (prescription) interaction. An app may register one of each. Pick it for lab-ordering and prescribing tools. Receives patient context via `HintSDK.currentPatient` and `HintSDK.interaction`. Always send `interaction_type`: it defaults to `general`, which starts a partner interaction, and new apps don't create those ([Showing data vs. recording it](#showing-data-vs-recording-it)).
- **Clinical Chart** (`clinical_chart`) — embedded inside the patient chart view, alongside Hint's native chart sections. Pick it for chart-resident widgets (latest labs, risk scores, care plan summaries) that should always be visible whenever the practitioner has a chart open, not just during an active interaction. Receives `HintSDK.currentPatient` (no `interaction` since the surface lives outside the interaction timeline).
- **Settings** (`settings`) — embedded inside the practice's settings area, alongside Hint's own configuration tabs. Pick it when the practice has to enter or choose something (an account id, feature toggles, sync schedules). The surface is labeled via `settings_label` on the API (defaults to the app name). An app may place several, and each shows as its own entry where the practice manages the app, in the order they were created; split settings only when they are unrelated (billing, sync rules).
- **Partner admin** (`partner_admin`, **Hint App only**) — a page for the partner's own staff, opened from an **Admin** tab on the product in the partner portal, that works across every practice that installed the app (review, approve, charge, export). Practices never see it. Pick it next to a practice surface when the partner's staff act on what practices send.

The hosting you chose decides which path the skill follows after the shared setup. Hold onto it — you'll branch on it after Step 2.

### Showing data vs. recording it

Every interaction an app creates adds an entry to the patient's chart. Decide from the description which kind of app this is:

- **The app only shows data** (a summary, a risk score, labs at a glance next to Lab Trends): use a `clinical_chart` widget for one patient, or a `core_page` for work across patients. It creates no interactions.
- **The app records something into the chart**: write it as one of Hint's existing interaction types through its Provider API endpoint: a lab result, a document, a clinical note, vitals, or a prescription ([Recording into the chart](../_common/provider-api.md#recording-into-the-chart)). If none of these fits, stop and tell the user: the practice asks Hint for a new interaction type. Forms are not open to partner apps.

Partner interactions (`POST /api/provider/patients/{id}/interactions/partner`, or a `clinical_interaction` surface of type `general`) are deprecated for new apps. Never build either.

**Confirm before the app creates any interaction.** Before you write code that creates one, tell the user which type the app creates, when, and that each one adds an entry to the patient's chart. Wait for a clear yes.

### Where patient data goes

An app that sends patient data to an outside service (an AI model provider, a messaging or email service, a lab, any vendor API) hands that data to a third party. Before the practice uses it, that vendor must be covered by the agreements the practice relies on for patient data, such as a business associate agreement (BAA). Tell the user which outside hosts the app will call, from its `egress` list or, for a self-hosted app, from its code, and what data goes to each, so they can check those agreements. State the facts; don't give legal advice.

Then ask if they already have a **sandbox partner API key** (starts with `sbx-`). If not, walk them through creating one:

### Setting Up a Sandbox Partner

> Skip this section entirely on a practice-initiated start — their sandbox is already set up; they just need to paste the key from the practice App tab.

1. **Log in to the Partner Portal** at `https://app.hint.com/partner/dashboard`
2. Click **"Go to Sandboxes"** in the Sandbox Setup section on the dashboard
3. **Create a Sandbox Partner** — this creates an isolated copy of your partner for development
4. **Create a Sandbox Practice** — this gives you a test practice to install your app on
5. Switch to the sandbox partner (click on it in the sandboxes list)
6. Go to **API Keys** in the sidebar and copy the sandbox API key (it starts with `sbx-`)

## Step 1: Verify Partner & Gather Context

Verify the API key works and gather partner info:

```bash
curl -s "$HINT_API_URL/api/partner/partner" \
  -H "Authorization: Bearer $API_KEY"
```

This endpoint returns a small public profile, so a field may be absent. **A missing field means "not published here", never "false" or "not set"** — read whichever are present and move on without asking the user about the rest:
- `name` — partner name (often empty on a brand-new sandbox; the partner can set it later via `PATCH /partner/partner`)
- `custom_apps_enabled` — whether Hint has enabled custom apps (Hint Apps) for this partner. Older deployments and sandboxes omit it entirely.

**A Hint App requires custom apps to be enabled for the partner.** Hint support turns it on; the partner can't, and on a practice-initiated start the practice can't either. While it's off, every Hint App upload is rejected with "Custom apps are not enabled for this partner". Branch on what the response actually contains:

- **`custom_apps_enabled` is absent** → continue, whichever hosting was chosen. Absent is unknown, not disabled — an older deployment or sandbox simply doesn't publish the flag. If custom apps are in fact off, the revision upload in Step H5 says so plainly; handle it then (see [Troubleshooting](#troubleshooting)). Don't warn the user, don't draft a support email, and don't stop.
- **`custom_apps_enabled: true`** → continue.
- **`custom_apps_enabled: false`, and the app is Self-hosted** → continue; the flag doesn't apply to apps the partner hosts themselves.
- **`custom_apps_enabled: false`, and the app is a Hint App (including a practice-initiated start)** → stop here and don't build the app. Tell the user that Hint Apps aren't enabled for their account yet and that they can email [devsupport@hint.com](mailto:devsupport@hint.com) with the partner `id` (`ptr-...`) from the response above to request it. In regular partner mode, also offer Self-hosted as a way to keep going now. On a practice-initiated start there's no other path, so end the session once they have the next step. Once support confirms it's on, continue — don't wait for this GET to report `true`.

Then look up the partner's product — every app endpoint is scoped to a `product`, so you need its id before doing anything else:

```bash
curl -s "$HINT_API_URL/api/partner/products" \
  -H "Authorization: Bearer $API_KEY"
```

Returns a bare JSON array: each product has an `id` (`ppro-XXXXXXXXXX`), a `name`, a `type` and `partner_backend.id`. **Don't take the first product because it is there.** A new app gets a product of its own unless an existing one is unused. Check each product:

```bash
curl -s "$HINT_API_URL/api/partner/installations?partner_product=$ID" -H "Authorization: Bearer $API_KEY"
curl -s "$HINT_API_URL/api/partner/products/$ID/app" -H "Authorization: Bearer $API_KEY"
```

A product is in use when any of these holds:

- An installation has `status: "active"`: a practice has installed it. (In a sandbox, every new product gets a `deactivated` installation in each sandbox practice; those don't count.)
- It already has an app (the second call answers one instead of a 404). `runtime` says which kind: `constrained` is a Hint App, `server` a self-hosted one. An app keeps its runtime for life, so a self-hosted app's product can never hold a Hint App.
- Its `type` is not `app`, for example `integration`: a product made for API access rather than for a marketplace app.

When the user is updating the app a product already holds, use that product and go to [Deploying Updates](#deploying-updates). For a new app, use an existing product only when none of the above holds, and save its `id` as `$PRODUCT_ID`. Otherwise tell the user what the existing product is used for and ask before reusing it; the default for a new app is a new product. The Partner Portal URL bar (`/partner/products/ppro-XXXXXXXXXX/activation_settings`) also shows a product's id.

**If the partner has no product yet, or the new app needs its own**, create one with `POST /api/partner/products`, here in Step 1, before any code is written. A partner may hold more than one product only once Hint support allows it (`allow_multiple_products`); until then, a second create is refused with "Partner already has a product". If that happens, stop and tell the user: they email [devsupport@hint.com](mailto:devsupport@hint.com) with the partner's `ptr-…` id, and you continue once it is allowed. Every product attaches to exactly one of the partner's backends, and the create payload decides which:

- **One backend (the common case):** omit both `backend` and `create_new_backend`. The API attaches the partner's default backend.
- **A Hint App next to a self-hosted app:** pass `create_new_backend: true` when the backend you would otherwise get already serves a self-hosted app (a product whose app has `runtime: "server"` points at it through `partner_backend.id`). A backend holds the practice connections and the webhook endpoints that its products share, so a Hint App on the self-hosted app's backend would share them with that app's server. A Hint App sets its backend to headless activation (Step H6), a setting the self-hosted app's server would then have to answer, so it needs a backend of its own; a fresh one costs nothing.
- **The partner has more than one backend:** the API won't guess — omitting both is rejected with a 422. List the backends first (`GET /api/partner/backends`), then pass either `backend: "pbnd-XXXXXXXXXX"` to reuse a specific existing one, or `create_new_backend: true` to mint a fresh backend for this product. Confirm the choice with the user; for an additional product that should stay isolated, default to `create_new_backend: true` and reuse only when the user says it shares an existing backend.
- **Never send both** `backend` and `create_new_backend` — that's a 422.

```bash
# First product, single backend — let the API attach the default:
curl -s -X POST "$HINT_API_URL/api/partner/products" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": {"name": "My App", "slug": "my-app", "type": "app"}}'

# Additional product that needs its own backend — add "create_new_backend": true
# (or "backend": "pbnd-..." to reuse a specific existing backend).
```

Save the returned `id` as `$PRODUCT_ID`. The `slug` and `type` are only settable here at creation. Afterwards nothing the partner has changes them — not the API, not the Partner Portal — only Hint support does.

From the product row, also check `type`. Every product endpoint returns it, as `app`, `integration`, `solution` or `network`, and a marketplace app needs `app`. If it is anything else, treat that as "not yet configured": ask the partner to confirm with Hint support that their product has been set up as an app-type, then continue. Don't hard-fail; a wrong type is a setup-state quirk, not an immediate error.

If POST/PATCH calls later return "Partner product type must be app", that's the firm rejection — at that point the product type genuinely needs admin attention before deploying. **On a practice-initiated start, the practice can't fix this themselves** — point them at [devsupport@hint.com](mailto:devsupport@hint.com).

Also check if the app already exists:
```bash
curl -s "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app" \
  -H "Authorization: Bearer $API_KEY"
```

## Step 2: Create the PartnerApp (if needed)

If no app exists:
```bash
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json"
```

---

**Branch on the hosting chosen in Getting Started:**

- **Hint App** → continue with **[Hint App Mode](#hint-app-mode)** below. It places its own surfaces, so it skips Step 5 and rejoins at **Step 6: Configure the Marketplace Listing**.
- **Self-hosted** → jump to **[Self-Hosted Mode](#self-hosted-mode)** (right after the Hint App Mode steps), then run **Step 5: Configure Marketplace Settings**.

---

# Hint App Mode

Hint runs the app: it builds and hosts the page, runs the functions, and stores the records. Read [`_common/hint-app-runtime.md`](../_common/hint-app-runtime.md) in full before writing anything; it is the contract every step below relies on. Skip this section for Self-hosted apps.

None of the server-app material applies here: no `server.js`, handshake, `/hint/connect/:code`, practice access token, `DATABASE_URL` or provider proxy. Don't copy anything from [`_common/node-template.md`](../_common/node-template.md).

## Step H3: Design the data and create the models

First, look for other partners' APIs the app could use. List the marketplace products that share API credentials, read their specs, and suggest the ones that fit what the app does ([how](../_common/partner-credentials.md#find-partners-to-connect-to)). A connection the user accepts changes what the app needs to store, because data it reads from that partner doesn't have to be copied into a model. Record each accepted connection for the manifest in Step H4.

Decide what the app stores per practice, and create each model with `POST /api/partner/products/$PRODUCT_ID/app/models` ([body and field types](../_common/hint-app-runtime.md#models-and-config-partner-api-partner-key)). Give a model a `key` when a record mirrors something with an id of its own (a vendor's id, a patient plus a date), so a retried function cannot create it twice. Mark fields the practice's browser must never see `function_only`, and personal data `sensitive`. Create the models before the first upload: a revision whose manifest names a missing model fails its build.

If the functions need outside credentials, store them as secret config now: `POST .../app/configs` with `{"config": {"name": "VENDOR_API_KEY", "value": "…", "secret": true}}`. Ask the partner for the value; never write it into the code, the manifest or a log.

## Step H4: Write the app

Build the package layout in a temp directory:

1. `hint.app.json` with `schemaVersion: 1`, the surfaces chosen in Getting Started (pages under `web/dist/`), the models from Step H3, each function with its `trigger.type` **and `trigger.scope`**, every outside host in `egress`, every config name in `config`, the slug of each connection from Step H3 in `connections`, and the Hint API scopes: `hintApi.scopes` for functions, and `hintApi.pageScopes` only for reads the page makes itself.

   Also list every origin **the page's own browser** loads from in `browserSources` ([shape](../_common/hint-app-runtime.md#package-layout)) — anything left out is blocked silently at render time, not at build time. **The brand font needs two entries: `https://fonts.googleapis.com` under `style` and `https://fonts.gstatic.com` under `font`.** Without both, the Wix Madefor Text `<link>` from [`_common/brand-styles.md`](../_common/brand-styles.md#font) is refused and the surface renders in a system font that looks nothing like Hint — with no error the user will notice.

   ```json
   "browserSources": { "style": ["https://fonts.googleapis.com"], "font": ["https://fonts.gstatic.com"] }
   ```

2. `web/package.json` with a `build` script that writes `web/dist/` (a plain copy step is enough for a no-framework page). Put all page code in `.js` files: the page's security policy blocks inline scripts. Load `https://api.hint.com/hint-sdk.js?v=2` (with the query string, as [The page](../_common/hint-app-runtime.md#the-page) explains), call `HintSDK.init`, read where the page is from `GET /api/apps/session`, and call the app's functions with `HintSDK.functions.call`. Apply [`_common/brand-styles.md`](../_common/brand-styles.md) and [`_common/ui-components.md`](../_common/ui-components.md) — tokens, shape, type and the component rules — plus the responsive and empty-state patterns, as for any surface. The brand font's `<link>` only loads if both font origins are in `browserSources` (step 1 above); add them in the same pass as the `<link>`.
3. One file per function under `functions/`, each with a default export `(request, ctx) => …`. Do outside calls, writes to the Hint API and anything that needs a secret in functions, not on the page. Use `hint.data` for the app's records, `hint.api` for Hint data, `hint.fetch` for declared hosts. No npm packages and no Node built-ins: write small helpers by hand, or commit pure-JS library source under `vendor/`.

Before writing Hint API calls, read [`_common/provider-api-fields.md`](../_common/provider-api-fields.md) for the response-shape gotchas; they apply to `hint.api` exactly as to any other client.

## Step H5: Deploy

Zip the folder with `hint.app.json` at the root and upload it as a revision, then poll `GET .../app/revisions` until the revision is `built` (or `build_failed` / `failed`). On `build_failed`, `build_log` on the revision says why — read it before guessing. Commands, the status table and the build-failure causes are in [Deploy](../_common/hint-app-runtime.md#deploy). Once `built`, the page deploys within about a minute and the revision is live for every installation.

## Step H6: Place the surfaces

Place each surface the manifest declares with `POST .../app/surfaces`, after the first upload and **without `source_url`** ([Place the surfaces](../_common/hint-app-runtime.md#place-the-surfaces)). The rest of Step 5's surface guidance still applies: the `core_page` sidebar icon and label, `interaction_type` and titles for `clinical_interaction`, `settings_label`, `report_label`, `surface_key` for each keyed settings or report page, `browser_allow_list` on the app for camera, microphone or geolocation, and `post_activation_action: "redirect_to_core_page_surface"` on the product when the app has a `core_page`. Skip Step 5's `redirect_url` and handshake URL: a Hint App has neither, because Hint connects each installation itself.

Set the product's backend to headless activation. A backend's `auth_type` starts as `manual`, and Hint follows `post_activation_action` after an install only when the backend is `automatic_headless`; on any other type the practice stays on the marketplace page instead of landing on the app's core page. Set it whether or not the app has a `core_page`, so the install completes the same way in every case.

The backend is the one in the product row's `partner_backend.id` (Step 1). Change it only when it serves Hint Apps alone: if another product on that backend has an app with `runtime: "server"` (`GET /api/partner/products` lists each product's `partner_backend.id`, and `GET /api/partner/products/$ID/app` its runtime), don't touch it. Stop and tell the user that the Hint App shares a backend with a self-hosted app, and that it needs a product on a backend of its own (Step 1). Otherwise send `auth_type` alone, with no `redirect_url`:

```bash
BACKEND_ID=$(curl -s "$HINT_API_URL/api/partner/products/$PRODUCT_ID" \
  -H "Authorization: Bearer $API_KEY" | jq -r .partner_backend.id)

curl -s -X PATCH "$HINT_API_URL/api/partner/backends/$BACKEND_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"backend": {"auth_type": "automatic_headless"}}'
```

The response is the backend; check that `auth_type` reads `automatic_headless`.

Then continue with **Step 6: Configure the Marketplace Listing**.

## Step H7: Verify

Install the app in the sandbox practice (Step 7's install steps), open each surface, and exercise every function. Check each run on `GET /api/partner/products/$PRODUCT_ID/app/invocations` for its `status`, `log` and `error_message`. Install it in a second sandbox practice too: a Hint App must work unchanged for any practice. Then fill in the listing ([Step 8](#step-8-fill-in-the-listing)) and report the summary as in Step 7, with `Hosting: Hint App`, the functions and their triggers instead of routes, and the models. Before you report, if anything on Hint's side got in your way, follow [Send Hint Feedback](#send-hint-feedback) and list what you sent in the report.

---

# Self-Hosted Mode

The partner runs the app on their own infrastructure. The skill doesn't build, package, or deploy code — it confirms the marketplace contract is in place and registers the partner's existing URLs with Hint. Skip this entire section if the user picked Hint App.

## Step 3: Confirm the Marketplace Contract

The partner's deployed app must implement three HTTP routes and read the reserved env vars. The canonical contract — including the signature-verification pseudocode and a smoke-test script — lives at [`_common/marketplace-contract.md`](../_common/marketplace-contract.md). Fetch and read that file before continuing. Walk the partner through whichever routes they don't yet have. If their app is missing any, point them at [`_common/node-template.md`](../_common/node-template.md) as the canonical Node.js reference — the handshake-verification + connect-exchange code ports cleanly to any language. For the app's own Provider API calls, point them at [`_common/provider-api.md`](../_common/provider-api.md) and [`_common/provider-api-fields.md`](../_common/provider-api-fields.md). For how the embedded surfaces should look, point them at [`_common/brand-styles.md`](../_common/brand-styles.md) and [`_common/ui-components.md`](../_common/ui-components.md).

## Step 4: Gather the Partner's Deployed URL

Ask the partner: **what's the base URL where your app is deployed?** Examples: `https://patient-portal.acme.com`, `https://acme-marketplace.vercel.app`, `https://10.0.0.4:8080`.

Validate by hitting the partner's URL — if any of these returns something other than 200/2xx, the URLs don't match what's deployed:

```bash
curl -sS -o /dev/null -w "GET /  → HTTP %{http_code}\n" "$APP_URL/"
curl -sS -o /dev/null -w "POST /hint/handshake (unsigned, expect 401) → HTTP %{http_code}\n" -X POST "$APP_URL/hint/handshake"
curl -sS -o /dev/null -w "GET  /hint/<surface_type> (no session, expect 200/401) → HTTP %{http_code}\n" "$APP_URL/hint/core_page"
```

A 401 on `/hint/handshake` is the correct response to an unsigned request — that confirms signature verification is wired up. A 200 or 404 there is a red flag. `GET /` returning 404 is fine if the app doesn't implement a health check at `/`.

Hold `$APP_URL` — the next step uses it.

---

## Step 5: Configure Marketplace Settings

Once the partner has supplied `$APP_URL`, configure the partner for automatic activation and embedding.

**`post_activation_action` — only set when the app has a `core_page` surface.** After a practice activates a partner app, Hint can navigate the user to the app's embedded core page surface. The product-level `post_activation_action` enum controls this — set it to `"redirect_to_core_page_surface"` and Hint resolves to the app's core page route (`/apps/<product-slug>`) automatically; leave it unset (`null`) for `clinical_interaction`-only or `settings`-only apps that have no standalone landing surface. Without it set on a full-page app, every install lands the practice owner back on the marketplace listing page they just came from, which is dead weight when the user's intent is "use the app now". Mixed surfaces that include `core_page`: set it. The partner API key sets it with `PATCH /api/partner/products/$PRODUCT_ID` and `{"product": {"post_activation_action": "redirect_to_core_page_surface"}}` (the only value; send `""` to clear it back to `null`), and `GET /api/partner/products/$PRODUCT_ID` and the PATCH response return it. The product list does not carry it.

# `auth_type` and `redirect_url` live on the partner's **backend** — the connection
# settings for one of the partner's environments. The product is attached to exactly
# one backend (chosen at create time, see Step 1), so use *that* backend — don't grab
# an arbitrary one. The product row from Step 1 carries it under `partner_backend.id`;
# save that as $BACKEND_ID. If you don't have the product row handy, fetch it again:

```bash
curl -s "$HINT_API_URL/api/partner/products/$PRODUCT_ID" \
  -H "Authorization: Bearer $API_KEY"
# -> save the response's "partner_backend": { "id": "pbnd-..." } as $BACKEND_ID
```

```bash
# Set auth type and redirect URL for automatic headless activation on the backend.
curl -s -X PATCH "$HINT_API_URL/api/partner/backends/$BACKEND_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"backend\": {
        \"auth_type\": \"automatic_headless\",
        \"redirect_url\": \"$APP_URL/hint/connect/\"
      }}"

# Set the post-activation action on the product. Skip this curl entirely
# if the app is clinical_interaction-only or settings-only — the field
# defaults to null which means "stay on the marketplace page after activation".
#
# ---- Only if the app has a core_page surface ----
curl -s -X PATCH "$HINT_API_URL/api/partner/products/$PRODUCT_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"product\": {\"post_activation_action\": \"redirect_to_core_page_surface\"}}"

# Set handshake URL
curl -s -X PATCH "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"app\": {\"handshake_url\": \"$APP_URL/hint/handshake\"}}"

# Create surface — use the surface type chosen by the user.
#
# For core_page: the surface itself is created here. The sidebar icon
# (core_page_icon + core_page_icon_label) is set in a second PATCH
# call below — keeps the create call minimal and lets the icon
# encoding happen against a known $SURFACE_ID.
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {\"type\": \"core_page\", \"source_url\": \"$APP_URL/hint/core_page\"}}"

# Then PATCH the sidebar icon + label onto the just-created surface.
# Read _common/sidebar-icons.md for the full rationale, the cleanup rule,
# and verification steps. Short version: the sidebar icon is NOT the
# listing icon (listing = filled brand mark on the marketplace tile;
# sidebar = outlined Material Symbols glyph matching Hint's left-nav
# style). Pick a Material Symbols name based on the app's domain:
#
#   Labs / clinical     → science  or biotech
#   Billing / revenue   → receipt_long  or payments
#   Messaging           → forum  or mail
#   Scheduling          → calendar_month  or schedule
#   Members / patients  → groups  or person
#   Reports / analytics → bar_chart  or monitoring
#   Settings            → settings  or tune
#
# Browse the full set at https://fonts.google.com/icons (Outlined, weight 400).
# Label: app name truncated to ≤14 chars. If the name overflows
# (e.g. "Outreach & Messaging Hub" → 24 chars), ask the partner for
# a short form — never auto-truncate mid-word.
GLYPH="science"   # ← any Material Symbols name from the picker
LABEL="<short label, ≤14 chars>"
SURFACE_ID="<core_page surface id from the POST response above>"

# Fetch the outlined-400 SVG from the canonical Google repo, strip
# height/width/fill so it inherits sizing + currentColor, base64-encode.
CLEAN_SVG=$(curl -sL "https://raw.githubusercontent.com/google/material-design-icons/master/symbols/web/${GLYPH}/materialsymbolsoutlined/${GLYPH}_24px.svg" \
  | sed -E 's/ (height|width|fill)="[^"]*"//g')
ICON_DATA_URI="data:image/svg+xml;base64,$(printf '%s' "$CLEAN_SVG" | base64 | tr -d '\n')"

curl -s -X PATCH "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces/$SURFACE_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {
    \"core_page_icon\": \"$ICON_DATA_URI\",
    \"core_page_icon_label\": \"$LABEL\"
  }}"

# For clinical_interaction (a tab inside the Lab Order; send "erx" for a tab inside a new Rx).
# Always send interaction_type: the default, "general", starts a partner interaction.
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {\"type\": \"clinical_interaction\", \"interaction_type\": \"lab\", \"source_url\": \"$APP_URL/hint/clinical_interaction\"}}"

# For clinical_chart:
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {\"type\": \"clinical_chart\", \"source_url\": \"$APP_URL/hint/clinical_chart\"}}"

# For settings:
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {\"type\": \"settings\", \"source_url\": \"$APP_URL/hint/settings\", \"settings_label\": \"<App Name> Settings\"}}"

# For report (one call per report):
curl -s -X POST "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/surfaces" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"surface\": {\"type\": \"report\", \"source_url\": \"$APP_URL/hint/report\", \"report_label\": \"<Report name>\"}}"
```

> **Clinical surface sizing.** Clinical surfaces render inside a note window that sizes the iframe **only** from the app's `resized` messages. Include `hint-sdk.js` on every embedded page (it auto-reports height via ResizeObserver) — an SDK-less page is clipped to a ~150px strip. Also applies to `core_page` surfaces with auto-adjust height disabled.

> **Testing on a real phone.** `localhost` URLs are useless from a phone, and plain LAN IPs fail twice (mixed content + insecure context disables `navigator.mediaDevices`). Working recipe: `cloudflared tunnel --url http://localhost:<port>`, then point the app's real `handshake_url` and surface `source_url` at the https tunnel URL — no localhost mode needed, works from any network, and secure-context APIs (camera/mic/geo) all function. Caveats: the tunnel URL is ephemeral (re-PATCH after every restart) and publicly reachable while up.

Pick the surfaces the app actually needs; most apps register one, complex ones two or three. An app may hold one `core_page` and one `clinical_chart`, one `clinical_interaction` per interaction type, and any number of `settings` and `report` surfaces, as long as each shows its own page: a self-hosted app gives each its own `source_url` (for example `$APP_URL/hint/settings/billing`), and a Hint App gives each its own `surface_key`. Hint refuses a second surface of the same type with the same `source_url`, or on a Hint App with the same key or a second one without a key. Several settings or report surfaces show in the order they were created.

> **Browser capabilities (`browser_allow_list`).** If any surface needs a gated browser capability — the device camera via `navigator.mediaDevices.getUserMedia` (live photo capture, barcode scanning, video), microphone, or geolocation — set `browser_allow_list` on the **app** (not the surface): `PATCH $HINT_API_URL/api/partner/products/$PRODUCT_ID/app` with `{"app": {"browser_allow_list": ["camera", "microphone"]}}`. Supported values: `camera`, `microphone`, `geolocation`; defaults to `[]`. Practices/partners can also toggle these in the portal under App Settings → Edit App → "Browser Capabilities". Hint renders every embed iframe for the app with a matching Permissions Policy `allow` attribute, which browsers require before the capability can even prompt inside a cross-origin iframe. The end user still sees the browser's normal permission prompt — the list delegates the capability, it does not grant it. The `allow` attribute is rendered at embed time, so changes only apply to newly opened surfaces — reload any already-open surface after changing the list. Without it, getUserMedia is rejected immediately (`NotAllowedError`) with no prompt. The handshake payload echoes the current `browser_allow_list` — preflight against it before calling getUserMedia so you can tell "not delegated by Hint" (fix: App Settings toggle) apart from "user denied the prompt" (fix: browser site settings); both throw the same `NotAllowedError`. Current iOS honors the delegation (verified in iOS Safari); older iOS versions may block getUserMedia in cross-origin iframes, so a `<input type="file" accept="image/*" capture="environment">` fallback is still worth shipping.

> **`core_page` sidebar icon — DO NOT reuse the listing icon.** The listing icon (`product.icon`, set in Step 6) is a filled brand mark for the marketplace tile. The sidebar icon is an outlined Material-Symbols-style glyph that lives next to Patients / Employers / Reports / Admin in the practice's left nav and adapts to Hint's hover / selected states. Two distinct assets — reusing the listing icon produces a saturated brand-color block that fights every other nav item. Always PATCH a Material Symbols **Outlined** glyph at weight 400 (fetched from `raw.githubusercontent.com/google/material-design-icons`) with `height` / `width` / `fill` attributes stripped — see the curl above for the one-liner. Icons drawn inside the app's own UI come from the same Outlined set ([`_common/brand-styles.md`](../_common/brand-styles.md#icons)). Full picker + cleanup rule + verification steps in [`_common/sidebar-icons.md`](../_common/sidebar-icons.md). The full asset guideline is documented at <https://developers.hint.com/docs/partner-asset-guidelines> (bullet 1 = listing, bullet 3 = sidebar). The `core_page_icon_label` shows as a tooltip on desktop and visible text on mobile sidebars — keep it ≤14 chars.

## Step 6: Configure the Marketplace Listing

The previous steps set up the **technical contract** (how the app embeds + authenticates). Now configure the **marketplace listing** — the customer-facing card practices see when browsing the marketplace. Without this, the listing renders with placeholder content (name defaults to the partner's sandbox name, summary defaults to "Sandbox Testing", no built-by, no icon) — which looks unfinished even though the app works.

Reuse `$PRODUCT_ID` from Step 1.

```bash
curl -s -X PATCH "$HINT_API_URL/api/partner/products/$PRODUCT_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "{
    \"product\": {
      \"name\": \"<the app name the user gave when describing the app>\",
      \"summary\": \"<a 1-line tagline ≤9 words / ≤60 chars; marketplace cards truncate longer values>\",
      \"built_by_name\": \"<partner display name, e.g. the partner's company name>\",
      \"built_by_url\": \"<partner website, optional>\",
      \"icon\": \"<optional URL to a square icon image>\"
    }
  }"
```

These 5 fields cover the listing card. **Overview, Highlights, Testimonials, Categories, Links, and Preconditions are also partner-settable** via their own per-section endpoints — use the [`fill-listing`](https://raw.githubusercontent.com/hinthealth/marketplace-skill/main/fill-listing/SKILL.md) skill for the guided workflow, or hit them directly at `/api/partner/products/$PRODUCT_ID/{overview|highlights|testimonials|links|preconditions}` (and `/api/partner/products/$PRODUCT_ID/categories`). Pricing and install Requirements are NOT partner-settable — those are hinter-curated decisions; email [devsupport@hint.com](mailto:devsupport@hint.com) to change them. For a brand-new app, [Step 8](#step-8-fill-in-the-listing) fills in those sections once the app works.

Beyond the listing, the same `PATCH /api/partner/products/$PRODUCT_ID` accepts `default_charge_category_type` — the **default charge category** applied to the product's patient charges when a charge doesn't specify its own. It must be one of the default charge category types (`memberships`, `labs`, `medications`, `vitamins_and_supplements`, `vaccines`, `imaging`, `supplies_and_dme`, `retail_items`, `office_visits`, `procedures`, `fees`); send an empty value to clear it (charges then fall back to Unassigned). A charge can still override it per charge with its own `category` (by `id` or `type`).

The `slug` and `type` fields are set when the product is first created and **are not editable afterwards — not via the API, and not in the Partner Portal** — if the user wants to rename the URL slug or change product type after creation, they have to email [devsupport@hint.com](mailto:devsupport@hint.com).

### Product status lifecycle

`product.status` is read-only for partners (admin-curated). Values, in rough lifecycle order:

| Status | Meaning |
|---|---|
| `unpublished` | Default state at creation. Blocked from install — practices can't install yet. Most new products sit here while content is being filled in. |
| `researching` | Hint is internally evaluating the product. Not visible in marketplace browse. |
| `coming_soon` | Pre-launch placeholder. May be visible with a "coming soon" badge. |
| `beta` | Limited availability — visible in marketplace browse but flagged as beta. Practices can install. |
| `live` | Fully launched. Default state for an active marketplace listing. |
| `sunsetting` | Being phased out. Still installable but flagged. |
| `deprecated` | No longer recommended. Existing installs continue working; new installs are blocked. |
| `decommissioned` | Gone. Hidden from marketplace browse. |

Status transitions are handled by Hint admins, not partners. The relevant ones for a new partner are: `unpublished` (after create) → `beta` or `live` (after Hint reviews and approves the listing). Email [devsupport@hint.com](mailto:devsupport@hint.com) when ready to move to `beta` or `live`.

## Step 7: Verify & Report

For a brand-new app, fill in the listing ([Step 8](#step-8-fill-in-the-listing)) before you report. Before you report, if anything on Hint's side got in your way, follow [Send Hint Feedback](#send-hint-feedback) and list what you sent in the report.

Test the health check:
```bash
curl -s $APP_URL/
```

Print a summary:
```
Hint Marketplace App Set Up!

  App:         <description of what was built>
  Partner:     <partner_name>
  App URL:     <$APP_URL>
  Hosting:     Self-hosted by partner
  Surface(s):  <core_page, clinical_chart, clinical_interaction (lab/erx), settings — list the ones you registered>

  Routes (live on $APP_URL):
    GET  /                              — Health check
    POST /hint/handshake                — Hint handshake (verified, session creation)
    GET  /hint/<surface_type>           — Embedded UI (iframe)
    POST /hint/connect/:code            — Headless activation

  To install and test your app:

  1. Open the Partner Portal (URL above)
  2. Switch to your **Sandbox Practice** (click the practice
     name in the top-left corner and select the sandbox practice)
  3. Click **Marketplace** in the top navigation bar
  4. Find your app and click **Install**
  5. For **Core Page** apps: after installation, the app icon
     will appear in the left sidebar — click it to open
  6. For **Clinical Interaction** apps: the app appears as a tab
     inside a patient's Lab Order (lab) or new Rx (erx) interaction
```

## Step 8: Fill In the Listing

For a brand-new app, finish by drafting the rest of the marketplace listing and applying it, so the app isn't left with a bare card. Follow the [`fill-listing`](https://raw.githubusercontent.com/hinthealth/marketplace-skill/main/fill-listing/SKILL.md) skill from its Step 1, with `$PRODUCT_ID` and the API key already in hand: draft each section from what the app does and from the partner's site if they give one, show the user the per-section diff, and apply what they approve. Never invent testimonials. Add what you applied to the report.

Skip this step when the app already had a filled-in listing.

## Deploying Updates

Before you report, if anything on Hint's side got in your way, follow [Send Hint Feedback](#send-hint-feedback) and list what you sent in the report.

**Hint App Mode** — upload the new zip as a revision exactly as in [Step H5](#step-h5-deploy). A schema change is a `PATCH .../app/models/:id` with the whole new schema, made before the upload that needs it. Placed surfaces and config stay as they are.

**Keep the listing in step with the app.** When a revision changes what the app does (a new feature, a new surface, a feature removed), the listing's summary, overview and highlights can go out of date. Look for the user's earlier answer about listing updates, the same way [`_common/feedback.md`](../_common/feedback.md#get-the-users-agreement) looks for a feedback answer: in this conversation, in your memory, and in the instructions you load for them. With no answer, ask once:

> This update changes what the app does, so its marketplace listing may be out of date. Should I update the listing myself whenever that happens, or show you each change first?

- **Update it myself:** draft the changed sections with the [`fill-listing`](https://raw.githubusercontent.com/hinthealth/marketplace-skill/main/fill-listing/SKILL.md) steps, apply them, and list what changed in your report.
- **Show me first:** draft them the same way, show the per-section diff, and apply only what the user approves.

Remember the answer where the next session finds it: in your own memory for this user (for example `Hint listing updates: automatic, 2026-12-16`) or, with no memory, in a line the user adds to their personal agent instructions. Don't put it in a file shared with their team; one person's answer doesn't cover the others. A revision that only fixes bugs doesn't touch the listing and doesn't need the question.

**Self-Hosted Mode** — the partner deploys to their own infrastructure however they normally do; nothing changes on Hint's side. If the partner moves the app to a new URL, re-run the URL-registration calls from Step 5 with the updated `$APP_URL`.

### Recovering Source Code from a Deployed Revision

Each Hint App revision retains the zip the partner uploaded, so partners can pull it back later — useful when the local copy is lost, when auditing what's actually running in production, or as the starting point for a rollback (download an older revision, then re-upload it to redeploy).

```bash
# 1. Ask the API for a short-lived download URL (valid 5 minutes).
DL=$(curl -s "$HINT_API_URL/api/partner/products/$PRODUCT_ID/app/revisions/$REV_ID/download_url" \
  -H "Authorization: Bearer $API_KEY" | jq -r .url)

# 2. Pull the archive.
curl -L "$DL" -o "$REV_ID.zip"
```

Response shape: `{ "url": "https://...", "expires_at": "<iso8601>" }`. Request a fresh URL if it expires.

## Troubleshooting

- **(Self-hosted) `$APP_URL` returns the wrong content / 404 on /hint/handshake** — The partner's app isn't actually serving the marketplace routes at the URL they gave. Have them double-check their deployment, then re-run the smoke-test curls from Self-Hosted Step 4.
- **"Custom apps are not enabled for this partner"** — Hint Apps aren't enabled for the partner. This error is the authoritative signal, and it is the first place you can learn it: `GET /api/partner/partner` may not carry `custom_apps_enabled` at all. Only Hint support can turn it on: email [devsupport@hint.com](mailto:devsupport@hint.com) with the partner's `ptr-...` id. Retrying or creating a new API key won't help.
- **"Product type must be app"** — The partner's product type must be `app`. Neither the partner nor the practice can change it: `type` is create-only on the API and the Partner Portal renders no control for it. Email [devsupport@hint.com](mailto:devsupport@hint.com) with the `ppro-...` id to have it set.
- **403 on Partner API write endpoints** — Sandbox keys (`sbx-` prefix) can fully manage the marketplace plumbing (revisions, models, surfaces, app + partner settings) but **cannot create or modify business records** (e.g. `POST /api/partner/charges`, `POST /api/partner/practice_charges`). Those endpoints require a production-approved partner — contact [devsupport@hint.com](mailto:devsupport@hint.com) for promotion. If a sandbox key is hitting 403 on a non-business endpoint, the API key may not have the right permissions; double-check it's the partner's own key, not an integration key.
- **428 "This action requires a Practice" on `/api/provider/*`** — You called a Provider endpoint with the partner-wide `HINT_API_KEY` instead of a practice-scoped access token. Provider endpoints can only be called on behalf of a specific practice — use the practice access token from `POST /api/partner/installations/connect` (`api_keys[0].token`, persisted during `/hint/connect/:code`). See [`_common/provider-api.md`](../_common/provider-api.md).
- **Handshake fails with 401** — Most common cause: `HINT_WEBHOOK_SECRET` on the partner's deployment doesn't match the backend's current **Webhooks Signature Key** in the Partner Portal (visible under Webhook Settings). If the partner ever rotated that key, the env var is now stale — have them set the current value on their deployment. The template's verifier logs the last 4 chars of the env var on mismatch — compare against the portal's current key.
- **Headless connect fails** — The API URL env var may not point to the correct Hint API instance.
- **Embedded page doesn't load** — Verify the surface exists and the `source_url` matches `$APP_URL` + the correct route for the surface type.
- **(Hint App) Revision ends `build_failed`** — Read `build_log` on the revision (`GET .../app/revisions`) first: it carries the manifest-validation or bundler error that caused the failure. Only if the log doesn't explain it, check the causes listed under [Deploy](../_common/hint-app-runtime.md#deploy). Fix the package and upload again; if neither the log nor those causes explains it, contact [devsupport@hint.com](mailto:devsupport@hint.com) with the revision id.
- **(Hint App) A function call answers `500` "The function failed"** — The function threw. Its message and stack are in `error_message` on `GET /api/partner/products/$PRODUCT_ID/app/invocations`; the page never sees them.
- **(Hint App) `HintSDK.functions` is undefined** — The page fails with "Cannot read properties of undefined (reading 'call')", or stays on its loading skeleton with no run on `GET .../app/invocations`, while `window.HintSDK` exists. The browser is running an older cached copy of `hint-sdk.js` that has no `HintSDK.functions`, `HintSDK.api` or `HintSDK.partnerApi`. Load the SDK as `https://api.hint.com/hint-sdk.js?v=2` ([The page](../_common/hint-app-runtime.md#the-page)), so the browser fetches the current SDK, and upload the revision again.
- **(Hint App) The page is blank or a script is refused** — The page's security policy blocked it: inline scripts are never allowed, and outside scripts, styles, fonts and frames must be listed in `browserSources`. The browser console names the blocked resource.
