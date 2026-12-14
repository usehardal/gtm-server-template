# Hardal Analytics — server-side GTM (sGTM) tag

Official server-side Google Tag Manager tag for [Hardal](https://usehardal.com). It takes the events your sGTM client claims and sends them to your first-party Hardal endpoint: `POST https://<tracking domain>/collect/` (JSON, no token: `tenantId` in the body and `payload.sourceId` per event).

> **Status: pre-release.** This template is not in the Community Template Gallery yet. Until it is, import `template.tpl` by hand: in GTM, **Templates → Tag Templates → New → ⋮ → Import**.

## Setup order

1. **GA4 client (recommended, built in).** Keep the default GA4 client in your server container and point your web GA4 tag at your sGTM URL.
2. **Stape Data Client (optional, second).** If you send events with the Stape Data Tag, import the Stape Data Client **manually from GitHub** (`stape-io/data-client`) — it is **not listed in the Community Template Gallery**. The Hardal tag reads GA4-shaped `items`; if only `x-ga-mp1-*` ecommerce keys exist, items are omitted with a debug warning.
3. **Add the Hardal tag** and fire it on the events you want in Hardal.
4. **Single-route rule:** send each event through **one route** only — either the browser tracker (`tracker.js` / web GTM template) or this sGTM tag, never both. Hardal does not deduplicate the two copies yet.

## Fields

| Field | Default | Notes |
| --- | --- | --- |
| Tracking domain | — | `https://`; request goes to `<domain>/collect/` |
| Tenant ID / Source ID | — | from Hardal Setup; Source ID is a UUID |
| Event name | Inherit | Override, or map incoming names (e.g. `form_submit` → `generate_lead`) |
| Map standard ecommerce data | On | items, value, currency, transaction_id, tax, shipping, coupon, search_term, method, shipping_tier, payment_type, promotion fields, lead_id, lead_source … into `payload.data`; items normalised to the Hardal Item object |
| Custom / Exclude parameters | empty | add, override or remove keys |
| Send all event data | Off | only mapped and listed keys by default; identity, network and `x-*` keys are never copied |
| Identify mode | Off | sends `type: identify` only when consent is granted |
| SHA-256 hash email and phone | Off | identify mode only; see Identify mode below |
| Consent handling | **Send always** | denied events are sent anonymously, as `tracker.js` does |
| Forward client IP | On | only applied when consent is granted |
| Optimistic | Off | call success without waiting for the response |
| Timeout | 3000 ms | shorter than the 15000 ms `sendHttpRequest` default |
| Debug logging | Off | Server Preview only |

`type` is `page_view` for `page_view`, `identify` in identify mode, otherwise `event`.

## Consent

Consent comes from `consent_state.analytics_storage` first, then from the GA4 `x-ga-gcs` value, else **denied**. `x-ga-gcs` is `G1` + ad_storage (0-based index 2) + analytics_storage (0-based index 3); only `1` at index 3 means granted.

- **Granted:** `x-hrd-consent: granted`, `payload.userId` from `user_id`, and `X-Forwarded-For` from `ip_override` (or the request IP) when *Forward client IP* is on.
- **Denied (Send always):** `x-hrd-consent: denied`; no user ID and no IP are sent. Hardal measures the event anonymously.
- **Only when granted:** denied events are not sent at all.

## Headers and identity

- `User-Agent` is always forwarded (from `user_agent`, else the incoming request). Hardal skips requests without a real browser User-Agent as bots (`202 { skipped: true, reason: "bot-request" }`), which this tag reports as a failure.
- `x-hrd-session-id`: a deterministic UUID from `client_id` + `ga_session_id`, sent with both consent states; Hardal uses it as the session seed.
- Hardal computes the visitor ID itself (from the source, IP and User-Agent, only with consent). The tag does not send `client_id` as a visitor ID.
- Dedup fields: `transaction_id` and `lead_id` are always forwarded; `event_id` is passed through in `payload.data` untouched when present.

## Identify mode

Traits come from GA4 `user_data` (`email_address`, `phone_number`, `address.first_name/last_name/city/region/postal_code/country`) and the traits table. By default traits are sent **raw over HTTPS**, the same as `tracker.js`: Hardal automatically formats and SHA-256 hashes email and phone for each destination (Meta, TikTok, Google), which gives the best match rates.

Turn on **SHA-256 hash email and phone** if raw email and phone must not leave your server container. The tag then trims, lowercases and hashes them (values that are already 64-character hex are kept). Destinations receive these hashes unchanged, so ad platform match rates may drop (for example, phone numbers are not converted to the format each platform expects).

## Responses

2xx without `skipped` → success. Non-2xx, `skipped: true`, network errors and timeouts → failure (no retries). With *Optimistic* on, the tag reports success immediately.

## Permissions

| Permission | Scope |
| --- | --- |
| Sends HTTP requests | any URL (the tracking domain is entered by you) |
| Reads HTTP request | header `user-agent` and the remote address only |
| Reads event data | any key (needed for inherit and *Send all event data*) |
| Reads container data | container ID in debug logs |
| Logs to console | debug only |

No cookies are read or written.

## Development

- `template.tpl` is the template; `metadata.yaml` is the Gallery metadata. Its `sha` is a placeholder (`REPLACE_WITH_RELEASE_COMMIT_SHA`) until the first release commit on `main` exists.
- The unit tests live in the template's `___TESTS___` section, so they also run in GTM's template editor (**Tests** tab).
- CI (`validate / checks`) runs `.github/scripts/validate.mjs` on every pull request and on pushes to `main`: it checks the template sections, JSON, YAML, JavaScript syntax, sandbox restrictions, permissions and `metadata.yaml`, then runs every S-1..S-10 test case. Run it locally with:

```sh
npm install --no-save --no-package-lock --prefix .github/scripts js-yaml@4.1.0
node .github/scripts/validate.mjs
```

- Changes reach `main` only through a reviewed pull request from a branch named after its Linear issue (`feature/dev-1234` or `bug/dev-1234`).

## License

Apache 2.0 — see [LICENSE](LICENSE).
