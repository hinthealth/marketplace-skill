# Partner credentials (shared fragment)

A practice usually has several partners installed. When one of them has issued the practice an API credential, a **Hint App** function can call that partner's API on the practice's behalf with `hint.withCredentialFetch`. Hint looks up the practice's credential, attaches it outside your function's code, and sends the request only to that partner's base URL. Your code never reads the credential.

This page covers that one call. The rest of the runtime (manifest, `hint.fetch`, run limits, the run log) is in [`hint-app-runtime.md`](./hint-app-runtime.md).

A self-hosted app cannot borrow a practice's credential for another partner.

## When to use it

- A function needs data from, or must act in, another partner's system that the practice already uses, with the access that partner gave the practice.
- **Not** for a service your own app holds the key to. Store that key as secret config and send it with `hint.fetch` and `{{secret:NAME}}` ([`hint-app-runtime.md`](./hint-app-runtime.md#the-hint-global-and-other-globals)).

A practice has a usable connection to a product when both hold:

1. The practice has an **active installation** of that product.
2. That partner has pushed a credential for the installation, with a **payload** and optionally its own **base URL**, and has not revoked it. The partner does this through the Partner API (Push Practice Credential, `POST /api/partner/installations/:installation_id/credential` with `{ "credential": { "base_url": "…", "payload": "…" } }`). Your app cannot create, read or change it.

## Find partners to connect to

Before you design the app, check which other marketplace products give practices a credential for their API. Connecting to one of them can replace data entry, a manual export, or a vendor key the practice would otherwise have to paste in.

```bash
curl "$HINT_API_URL/api/partner/marketplace/products" \
  -H "Authorization: Bearer $HINT_API_KEY"
```

Every partner reads the same catalog: every publicly listed product, whoever built it. One call returns all of them, with no `limit` or `offset`. `?q=` searches the product name and the name it is built by, `?status=live` narrows it to a listing status, and `GET /api/partner/marketplace/products/<slug>` returns one product.

| Answer | What it means | What to do |
|---|---|---|
| `200` with products | The catalog | Choose from it as below |
| `200` with `[]` | Nothing publicly listed in that environment fits | Read the live catalog too, then build the app without a connection if nothing fits there either |
| `404` | The partner account is pinned to an API version before `2026-04-08`, which has no catalog endpoint | Build the app without a connection, and write to devsupport@hint.com if connections matter to it |
| `401` or `403` | Not a partner API key, or the key is revoked | Fix the key before reading anything into the answer |

**Sandbox and live are separate catalogs.** A sandbox key lists sandbox products; it does not mirror the live marketplace, and a partner with a live product has not necessarily published its sandbox counterpart. Read the catalog with the live partner key to know what a practice can actually connect to, then build and test against the sandbox.

**When the catalog is empty or unreachable, do not ask the user for another vendor's API key.** Pasted keys are what practice credentials exist to remove: a key the user hands you is not a connection, it earns no `connections` entry, and `hint.withCredentialFetch` cannot use it. Say the catalog gave you nothing, build the app without the connection, and add one later when that partner starts pushing credentials. (A key to *your own* service is different - it belongs in secret config, as above.)

Each product in the list carries:

| Field | Meaning |
|---|---|
| `slug` | The product slug: what goes in `connections` and in `hint.withCredentialFetch` |
| `name`, `summary`, `categories`, `built_by_name`, `partner.name` | What the product is, to judge whether it fits the app |
| `api_credentials_configuration` | How the product's partner shares its API, or `null` when it has set nothing up |
| `id`, `icon_url`, `built_by_url` | Listing metadata, not needed to choose a connection |

`api_credentials_configuration`, when present:

| Field | Meaning |
|---|---|
| `issuance_mode` | `push` when the partner pushes each installing practice a credential for its API. Only these products can be connections. `null` otherwise |
| `spec_url` | The partner's OpenAPI spec, or `null` |
| `docs_url` | The partner's API documentation, or `null` |
| `base_url` | The base endpoint of the partner's API, or `null` when the partner hasn't declared one. This is the address your app will call unless the partner set a different one for that practice |
| `id` | Not needed to choose a connection |

```json
{
  "id": "ppro-…",
  "built_by_name": "Acme",
  "built_by_url": "https://acmelabs.example",
  "icon_url": null,
  "name": "Acme Labs",
  "slug": "acme-results-sync",
  "summary": "Results and orders for independent labs.",
  "api_credentials_configuration": {
    "id": "pbndacc-…",
    "spec_url": "https://api.acmelabs.example/openapi.json",
    "docs_url": "https://docs.acmelabs.example",
    "issuance_mode": "push",
    "base_url": "https://api.acmelabs.example/v1"
  },
  "categories": [
    { "id": "pproc-…", "name": "Labs" }
  ],
  "partner": { "id": "ptr-…", "name": "Acme Labs" }
}
```

To recommend connections:

1. Keep the products whose `api_credentials_configuration.issuance_mode` is `push`, leaving out your own partner's products.
2. Keep the ones whose `name`, `summary` and `categories` relate to what the app does. A lab viewer could pull results from a lab product, and a billing dashboard could pull payments from a payments product.
3. For each one left, read `spec_url` (or `docs_url` when there is no spec). Find the operations the app would call and the paths they sit at — those paths are what the function passes to `hint.withCredentialFetch`. Check that the API takes a bearer token, because `hint.withCredentialFetch` can't send any other scheme (see [What Hint restricts](#what-hint-restricts-and-why)). `base_url` is how you tell which API you are reading while you design: take it when the partner has declared one and the spec's `servers` entry otherwise. It is not a value the app carries, because each practice's credential may name its own base URL and Hint resolves the function's paths against that one.
4. Suggest the connections to the user: name the product and the data or action it adds, and point out that the app only gets it in practices that have installed that product. Add a connection only when the user agrees.

When no product pushes credentials, or none fits, say so and move on: the app works without connections. A product whose configuration is not `push` may still publish `spec_url` or `docs_url`, but practices get no credential for it, so it cannot be a connection.

## Declare the connection

List the other product's slug under `connections` in `hint.app.json`. Get the slug from the marketplace list above, and the API paths you will call from the partner's spec or docs.

```json
{
  "schemaVersion": 1,
  "functions": {
    "lab_results": { "entry": "functions/lab_results.ts", "trigger": { "type": "request", "scope": "installation" } }
  },
  "connections": ["acme-results-sync"]
}
```

- Each entry is a product slug (`[a-z0-9][a-z0-9_-]{0,62}`), listed once. Anything else fails the build.
- The connection's host needs no `egress` entry. `hint.withCredentialFetch` reaches only the connection's own host, and `hint.fetch` never reaches it unless you also list it in `egress` (without the credential).
- A slug the manifest does not list is refused at call time, even when the practice has that connection.

## Call it

```
hint.withCredentialFetch(productSlug, pathOrUrl, options) → { status, headers, body }
hint.withCredentialFetch.baseUrl(productSlug) → Promise<string>
```

The second argument is a **path**, taken as relative to that connection's base URL in the practice the run is in, or a complete URL. Prefer a path. The base URL is the practice's own — the partner may push a different one to each practice — so a path is what makes one function body work in every practice that has the connection. The path is joined onto the base URL literally rather than resolved as a URL reference, so a leading `/` cannot replace the base URL's own path: with a base URL of `https://api.acmelabs.example/v1`, both `results?patient=1` and `/results?patient=1` call `https://api.acmelabs.example/v1/results?patient=1`. A complete URL is checked against the base URL as described in [What Hint restricts](#what-hint-restricts-and-why).

`hint.withCredentialFetch.baseUrl(productSlug)` answers where this practice's calls on that connection go. Reach for it when the function builds URLs itself, or reports back where it called; a function that only calls paths never needs it. It answers from what the run already holds, so it sends no request of its own and does not count toward the run's outbound calls.

`options` and the result are those of `hint.fetch`: `method` (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`), `headers`, `body` (an object is sent as JSON text, so set `content-type`) and `retry`. `body` in the result is text; parse JSON yourself.

A connection the partner has Hint broker (`call_path: proxy`) is called by hint-api rather than by the function runner. A `bodyBase64` request body reaches the partner as those exact bytes either way, but a brokered connection **answers text only**: response bytes that are not UTF-8 come back with the invalid ones replaced, and `responseType: 'base64'` is refused rather than quietly answered in text. A function cannot read which kind of connection it has ([No discovery](#what-hint-restricts-and-why)), so do not ask a connection for its response in bytes at all: read the answer as text, and reach for response bytes only with `hint.fetch` ([`hint-app-runtime.md`](./hint-app-runtime.md#bodies-that-are-not-text)).

It works in every **installation-scope** function, whatever the trigger (`request`, `schedule`, `webhook`, `event`, `enqueue`). A **partner-scope** function has no practice, so it cannot use it.

```ts
// functions/lab_results.ts
const SLUG = 'acme-results-sync';

export default async function handler(request, ctx) {
  let answer;
  try {
    answer = await hint.withCredentialFetch(SLUG, `/results?patient=${encodeURIComponent(request.query.external_id)}`, {
      headers: { accept: 'application/json' },
      retry: true,
    });
  } catch (e) {
    if (!/has no usable/.test(e.message)) throw e;
    return { status: 409, body: { error: 'Connect Acme Labs in this practice to see lab results.' } };
  }

  if (answer.status === 401 || answer.status === 403) {
    return { status: 409, body: { error: 'Acme Labs refused this practice\'s connection. Reconnect it with Acme Labs.' } };
  }
  if (answer.status !== 200) return { status: 502, body: { error: `Acme Labs answered ${answer.status}` } };

  const results = JSON.parse(answer.body);
  return { results: results.map(({ id, name, value, unit }) => ({ id, name, value, unit })) };
}
```

Return only what the page needs, as above, rather than the other partner's raw response.

## What Hint restricts, and why

The credential belongs to the practice and the other partner, not to your app. Hint attaches it outside your code, so your function never handles it and cannot send it anywhere but that partner's API.

- **The function never holds the credential.** Hint adds it as `Authorization: Bearer <credential>` after the function hands over the request, replacing any `Authorization` header the function set. No `hint.*` call returns it. Hint scrubs it from the run's log and error message (`[FILTERED]`). The partner's response comes back as the partner sent it, so don't return or log a partner response that echoes request headers.
- **Not through `hint.api` either.** The Provider API endpoints that hand a practice's partner credentials to an app are only for partner apps Hint hosts. A function's `hint.api` call to one rejects with a `HintApiError` whose `status` is `403` and whose `body.code` is `not_available_to_functions` ("A Hint App function cannot call this endpoint: it is only for partner apps Hint hosts"). Use `hint.withCredentialFetch`.
- **Bearer only.** Hint sends the credential as a bearer token and nothing else. A partner API that expects another scheme (an API-key header, basic auth, a signed request) cannot be called this way.
- **Only the connection's base URL.** A path is joined onto the base URL the partner pushed for this practice, so it lands under the connection by construction and can never leave it. A complete URL must equal that base URL, or start with it followed by `/`. The comparison is on the text, so a complete URL has to carry the base URL's scheme, host and path exactly as the partner gives them: against a base URL of `https://api.acmelabs.example/v1`, `https://api.acmelabs.example/v1/results` is allowed and `https://api.acmelabs.example/v2/results` is refused. Neither form may carry a `.` or `..` segment, written plainly or as `%2e`: a server resolves those away, and the call would land outside the connection.
- **`hint.fetch`'s rules still apply.** HTTPS on port 443 only, the host must resolve to a public address, and redirects are returned to the function rather than followed. A redirect to another host cannot be followed with the credential.
- **Looked up for every run.** Hint reads the practice's connections when a run starts. A credential the partner rotates is used from the next run. One the partner revokes, or an uninstall of the partner's product, stops the calls of every run that starts afterwards.
- **No discovery.** There is nothing to list or enumerate. A function names a slug its own manifest declares, and a slug it did not declare is refused before the practice's connections are consulted, so the refusal says only that the manifest does not name it. Call the connection, or read its base URL, and handle the "no usable connection" error.

## Errors

A refused call throws an `Error` whose message is all the function gets. A response from the other partner, whatever its status, does not throw: check `status`.

| Message | Cause | What to do |
|---|---|---|
| `hint.withCredentialFetch: the practice has no usable <slug> connection` | From a call or from `.baseUrl`: the practice has no active installation of that product, or the partner never pushed a credential (or one without a base URL), or revoked it | An expected state, not a bug: catch it and tell the user to connect that partner. Uncaught, the run ends `error`, and a background run is retried (5 attempts in all), each failing the same way until the practice connects |
| `hint.withCredentialFetch: the app does not declare the <slug> connection` | From a call or from `.baseUrl`: the slug is not in the live revision's `connections` | Add it and upload a new revision |
| `hint.withCredentialFetch: <url> is not under the <slug> connection's URL` | A complete URL outside the base URL this practice's credential carries | Pass the path instead and let Hint resolve it against that practice's base URL |
| `hint.withCredentialFetch: <path> carries a . or .. segment` | The path or URL names a `.` or `..` segment, which a server would resolve away | Write the path without dot segments |
| `hint.withCredentialFetch: Hint makes the <slug> connection's calls and answers with text, so responseType is not available on it` | `responseType` was passed on a connection the partner has Hint broker | Read the answer as text; a function cannot tell the two kinds of connection apart, so pass no `responseType` at all |
| `hint.withCredentialFetch is not available here` | Called from a partner-scope function | Call it from an installation-scope function |
| `hint.withCredentialFetch: over 10 calls in one invocation` · `… no time left in this invocation` · `hint.fetch: no time left in this invocation` | The run's outbound cap ran out, or its time ran out before or during the call | See [Limits](#limits) |
| `hint.fetch only calls https URLs on the default port` · `hint.fetch: <host> resolves to a private address` · `hint.fetch: <host> timed out` · `hint.fetch: could not connect to <host>` · `hint.fetch: response body is over … bytes` | The request itself, under `hint.fetch`'s rules | Same as for `hint.fetch` |
| `status` 401 or 403 in the result | The other partner refused the credential it issued | Tell the user to reconnect with that partner; retrying does not help |

An undeclared slug, a URL outside the base URL, a path carrying a dot segment, or a URL `hint.fetch` refuses ends a run that does not catch it as `egress_denied`, which is never retried. The thrown message is in the run's `error_message` on `GET /api/partner/products/:product_id/app/invocations`; the page never gets it, so return your own status (as in the example) when the page should say why.

## Limits

| | |
|---|---|
| Calls per run | 10, shared with `hint.fetch` |
| Request body | 256 KB |
| Response body | 1 MB |
| Connect / read | Connect up to 5 s. Read up to 5 s in a request run, and up to the rest of the run in a background run. Neither goes past the run's own limit (10 s for a request run, 60 s for a background run); a call that misses a bound throws `hint.fetch: <host> timed out` |
| `retry` | `true` or `{ attempts: n }`: up to 3 tries on 429, 502, 503, 504 and failed connections, honoring `Retry-After` up to 5 s |

Host calls run concurrently: `Promise.all` over several calls overlaps them, and each one still counts toward the 10.

## Testing in a sandbox

Use a sandbox practice that has your app installed and an installation of the other product with a pushed credential. When you own both products (for example to test against your own second app), push the credential to the other product's installation yourself with Push Practice Credential; otherwise ask that partner to set one up in their sandbox. Then call the function and read its run: `outbound_calls` counts each `hint.withCredentialFetch`, and `error_message` holds any refusal.
