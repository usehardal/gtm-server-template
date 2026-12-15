<p align="center">
  <a href="https://usehardal.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://imge.usehardal.com/cdn/logo/new/svg/hnav0hronsb1fttdnmph.svg?raw=1">
      <source media="(prefers-color-scheme: light)" srcset="https://imge.usehardal.com/cdn/logo/new/svg/ptlior6hfvknmblekenh.svg?raw=1">
      <img src="https://imge.usehardal.com/cdn/logo/new/svg/ptlior6hfvknmblekenh.svg?raw=1" alt="Hardal" width="180">
    </picture>
  </a>
</p>

# Hardal Analytics — server-side GTM (sGTM) tag

Official server-side Google Tag Manager tag for [Hardal](https://usehardal.com). It takes the events your sGTM client claims and sends them to your first-party Hardal endpoint: `POST https://<tracking domain>/collect/` (JSON, no token: `tenantId` in the body and `payload.sourceId` per event).

> **Status: pre-release.** This template is not in the Community Template Gallery yet. Until it is, import `template.tpl` by hand: in GTM, **Templates → Tag Templates → New → ⋮ → Import**.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Setup order

1. **GA4 client (recommended, built in).** Keep the default GA4 client in your server container and point your web GA4 tag at your sGTM URL.
2. **Stape Data Client (optional, second).** If you send events with the Stape Data Tag, import the Stape Data Client **manually from GitHub** (`stape-io/data-client`) — it is **not listed in the Community Template Gallery**. The Hardal tag reads GA4-shaped `items`; if only `x-ga-mp1-*` ecommerce keys exist, items are omitted with a debug warning.
3. **Add the Hardal tag** and fire it on the events you want in Hardal.
4. **Single-route rule:** send each event through **one route** only — either the browser tracker (`tracker.js` / web GTM template) or this sGTM tag, never both. Hardal does not deduplicate the two copies yet.

## Fields

| Field | Default | Notes |
| --- | --- | --- |
| Tracking domain | — | `https://`; request goes to `<domain>/collect/` |
| Tenant ID / Source ID | — | from Hardal Setup; both are UUIDs |
| Event name | Inherit | Override, or map incoming names (e.g. `form_submit` → `generate_lead`) |
| Map standard ecommerce data | On | items, value, currency, tax, shipping, coupon, search_term, method, shipping_tier, payment_type, promotion fields, lead_source … into `payload.data`; items normalised to the Hardal Item object |
| Custom / Exclude parameters | empty | add, override or remove keys |
| Send all event data | Off | only applies with granted consent. Review extra fields for personal data before enabling |
| Identify mode | Off | sends `type: identify` only when consent is granted |
| SHA-256 hash email and phone | Off | identify mode only; see Identify mode below |
| Consent status | Not set (unknown) | Choose `granted`, `denied` or **From variable** |
| Consent variable | empty | For **From variable**, map the visitor’s choice using a variable or Event Data field |
| Consent handling | **Send always** | send anonymously unless granted, or choose **Only when granted** to skip other events |
| Forward client IP | On | only applied when consent is granted |
| Optimistic | Off | call success without waiting for the response |
| Timeout | 3000 ms | shorter than the 15000 ms `sendHttpRequest` default |
| Debug logging | Off | Server Preview only |

`type` is `page_view` for `page_view`, `identify` in identify mode, otherwise `event`.

## Consent

Only **Consent status** grants or denies consent. Google can report unset consent as granted (for example, `G111` before a visitor chooses), so the tag ignores GA4’s `x-ga-gcs` and `consent_state` on their own.

Choose **From variable** to use the visitor’s actual choice. The tag treats `granted` or `true` as granted and `denied` or `false` as denied. It accepts booleans and ignores case and surrounding whitespace in strings. Missing, empty, `unknown` or unrecognised values count as **unknown**.

- **Granted:** `x-hrd-consent: granted`, `payload.userId` from `user_id`, and `X-Forwarded-For` from `ip_override` (or the request IP) when *Forward client IP* is on.
- **Denied** sends `x-hrd-consent: denied`. **Unknown** omits the header.
- **Send always** sends both denied and unknown events without user ID, client IP or session ID. It ignores *Send all event data* and drops custom parameters and item extras with identity-related names or object or array values.
- **Only when granted:** denied and unknown events are skipped. Identify mode always requires a grant.

Delayed or replayed events are recorded with the server time at which the tag runs.

## Headers and identity

- `User-Agent` is always forwarded (from `user_agent`, else the incoming request). Hardal skips requests without a real browser User-Agent as bots (`202 {"success":true,"data":{"skipped":true,"reason":"bot-request"}}`), which this tag reports as a failure.
- `x-hrd-session-id`: a deterministic UUID from `client_id` + `ga_session_id`, sent only when consent is granted. Hardal uses it as the session seed.
- Hardal computes the visitor ID itself (from the source, IP and User-Agent, only with consent). The tag does not send `client_id` as a visitor ID.
- The tag forwards `transaction_id`, `lead_id` and `event_id` in `payload.data` even with ecommerce mapping off. Custom overrides and exclusions still apply.

## Standard events

These rules apply after event name mapping, even with ecommerce mapping off. Missing or invalid required fields cause the tag to report failure without sending a request.

- `scroll_depth` takes `percent` or GA4 `percent_scrolled` and sends the number 25, 50, 75, 90 or 100.
- `outbound_click` requires absolute URLs for `page_location` and `linkUrl` (or GA4 `link_url`). The tag derives `linkDomain` from the destination hostname. Map only clicks you have classified as outbound.
- `generate_lead` requires a `lead_id`. Supply it in event data or as a custom parameter.

## Identify mode

Traits come from GA4 `user_data` (`email_address`, `phone_number`, `address.first_name/last_name/city/region/postal_code/country`) and the traits table. By default traits are sent **raw over HTTPS**, the same as `tracker.js`: Hardal automatically formats and SHA-256 hashes email and phone for each destination (Meta, TikTok, Google), which gives the best match rates.

Turn on **SHA-256 hash email and phone** if raw email and phone must not leave your server container. The tag then trims, lowercases and hashes them (values that are already 64-character hex are kept). Destinations receive these hashes unchanged, so ad platform match rates may drop (for example, phone numbers are not converted to the format each platform expects).

## Responses

2xx without `data.skipped: true` → success (for example, `202 {"success":true,"data":{"accepted":1}}`). Non-2xx, `data.skipped: true`, network errors and timeouts → failure (no retries). With *Optimistic* on, the tag reports success immediately.

## Permissions

| Permission | Scope |
| --- | --- |
| Sends HTTP requests | any URL (the tracking domain is entered by you) |
| Reads HTTP request | header `user-agent` and the remote address only |
| Reads event data | any key (needed for inherit and *Send all event data*) |
| Reads container data | container ID in debug logs |
| Logs to console | debug only |

No cookies are read or written.

## Known limitations

- v1 does not support `refund` because the tag only passes through what GA4 sends.
- When there is no consent decision, the tag sends no consent value. Hardal's collector may then apply consent the visitor previously granted, as recorded in their identity cookie.
- GTM checks UUIDs in the editor. The tag does not recheck variable values at runtime. Use a tracking domain without a query or fragment and a plain collect path. Query parameters can override headers.
- The anonymous filter checks common field names. It cannot detect unusual aliases or personal data inside ordinary values, URLs or titles. Keep those fields and dedup IDs free of personal data.
- Supply one email and phone number each. Identify mode accepts `sha256_email_address` and `sha256_phone_number` in `user_data`. Contact arrays and malformed hashes are unsupported.

## Development

- `template.tpl` is the template; `metadata.yaml` is the Gallery metadata. Its `sha` is a placeholder (`REPLACE_WITH_RELEASE_COMMIT_SHA`) until the first release commit on `main` exists.
- The unit tests live in the template's `___TESTS___` section, so they also run in GTM's template editor (**Tests** tab).
- CI (`validate / checks`) runs `.github/scripts/validate.mjs` on every pull request and on pushes to `main`: it checks the template sections, JSON, YAML, JavaScript syntax, sandbox restrictions, permissions and `metadata.yaml`, then runs every S-1..S-10 test case. Run it locally with:

```sh
npm install --no-save --no-package-lock --prefix .github/scripts js-yaml@4.1.0
node .github/scripts/validate.mjs
```

- Changes reach `main` only through a reviewed pull request.

## License

Apache 2.0 — see [LICENSE](LICENSE).

## Links

- [Hardal documentation](https://docs.usehardal.com)
- [Hardal website](https://usehardal.com)
- [Report an issue](https://github.com/usehardal/gtm-server-template/issues)
