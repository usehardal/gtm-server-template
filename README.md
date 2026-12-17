<p align="center">
  <a href="https://hardal.ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://imge.usehardal.com/cdn/logo/new/svg/hnav0hronsb1fttdnmph.svg?raw=1">
      <source media="(prefers-color-scheme: light)" srcset="https://imge.usehardal.com/cdn/logo/new/svg/ptlior6hfvknmblekenh.svg?raw=1">
      <img src="https://imge.usehardal.com/cdn/logo/new/svg/ptlior6hfvknmblekenh.svg?raw=1" alt="Hardal" width="180">
    </picture>
  </a>
</p>

# Hardal — server-side GTM (sGTM) tag

Use one server tag to send your server-side GA4 events to [Hardal](https://hardal.ai), so you can query and analyze your first-party data across web and mobile. The tag posts JSON to `<Tracking URL>/collect/` without a token.

> Until the template is listed in the Community Template Gallery, import `template.tpl` in your server container under **Templates → Tag Templates → New → ⋮ → Import**.

## Setup

1. Point your web GA4 tag at your server container and keep the built-in GA4 client enabled.
2. Create one **Hardal** tag. Enter your **Source ID** and **Tenant ID** from the [Hardal Setup page](https://app.hardal.ai/setup); both are UUIDs. **Tracking URL** defaults to `https://analytics.usehardal.com`; enter your custom tracking URL from Hardal Setup if you have one. An empty field uses the default.
3. Add the trigger **Custom → Client Name equals GA4**. This fires the tag on every event claimed by the GA4 client.
4. Choose **Consent** and test in Server Preview before publishing.

**Send each event from web or server GTM, not both. Hardal counts it twice.**

If upgrading, consolidate separate event and identify tags. Saved event name overrides, user overrides and exclusions no longer apply. For Tracking URL, use an HTTPS URL with an optional path and no credentials, query or fragment. The tag removes trailing slashes and appends `/collect/`. Review your event names, parameters and consent settings before publishing.

## Consent

**Consent** sets whether the visitor allowed analytics. Only this setting determines consent.

- **From Google Consent Mode** (the default for new tags) reads the analytics choice that GA4 sends with the event: `consent_state.analytics_storage` first, then the analytics digit of `x-ga-gcs`. Make sure Consent Mode is set up correctly on your site; before the visitor chooses, GA4 sends your site's default choice.
- **Granted** treats every event as granted. Use it only if you don't need a consent banner.
- **Not granted** sends events without user or visitor IDs. Tags saved earlier with *Not set (unknown)* show this option and behave the same. Tags saved earlier with *denied* keep sending denied, but the option is no longer listed: open them and choose **Not granted** or another option before saving.
- **From a variable** reads the choice from a GTM variable.

For **From a variable**, set **Consent variable** to the visitor’s choice. The tag accepts `granted` or `true` and `denied` or `false`, including booleans. It ignores case and surrounding whitespace in strings. Empty, missing and unrecognised values count as unknown.

Under **Advanced → Send events**, **Always** is the default. **Only after consent** skips events that are not granted, successfully.

- **Granted** sends `x-hrd-consent: granted`, the event’s `user_id` as `payload.userId` and the client IP as `X-Forwarded-For` (`ip_override` first, then the request IP). When both `client_id` and `ga_session_id` exist, they seed a deterministic `x-hrd-session-id`.
- **Denied** (from Consent Mode or a variable) sends `x-hrd-consent: denied`. **Unknown** (Not granted, or no choice found) omits the consent header. Hardal treats both as not granted. Both omit `payload.userId`, `X-Forwarded-For` and `x-hrd-session-id` and skip the extra identify request.

If the collector receives an identity cookie, it may apply a previous grant when the consent header is absent.

The tag forwards mapped event fields, event parameters you add, items, leads and page details regardless of consent, including any identifiers you supply. Only send data you intend to share.

## Events and parameters

The tag keeps the incoming name unless **Advanced → Rename events** renames it (for example, `form_submit` → `generate_lead`). **If either the incoming or mapped name is `refund`, the tag succeeds without sending a request.** It sends `page_view` as type `page_view` and other events as type `event`.

Ecommerce mapping is automatic. The tag copies standard fields such as value, currency, tax, shipping, coupon, `transaction_id`, `lead_id` and `event_id` into `payload.data`. The event's own parameters, such as `button_name` on a custom event, go into `payload.data` too, without setup. The tag forwards only text, number and true/false values. It never forwards GA4 internals (`x-ga-*`, `client_id`, session fields, `user_id`, `user_data`, user properties, IP, user agent and page fields) or keys whose names suggest personal data or an identifier, such as `email`, `phone`, `customer_name`, `user`, `uid`, `device_id`, `account_id`, `address`, `zip_code`, `ip`, card, IBAN, passport, national and tax IDs, Turkish names such as `telefon`, `eposta`, `adres`, `ad_soyad`, `tc_kimlik` or `dogum_tarihi`, or click IDs like `gclid`. A key named just `name` is not sent. Use **Advanced → Event parameters** to add or override values by key.

- Send GA4-shaped `items` or `leads`. The tag uses `ecommerce.items` or `ecommerce.leads` when the corresponding top-level array is absent. When it uses either nested array, sibling ecommerce fields fill in missing event fields. Top-level values take precedence, including `0`. Two nonempty arrays on one event cause failure before sending. Unknown item fields are kept. Missing or invalid item quantity defaults to 1. Legacy `x-ga-mp1-*` fields do not populate items.
- `generate_lead` works with or without `lead_id`.
- `scroll_depth` requires `percent` or `percent_scrolled` of 25, 50, 75, 90 or 100.
- `outbound_click` requires absolute URLs for `page_location` and `linkUrl` (or `link_url`). The tag derives `linkDomain` from the destination. Map only outbound clicks.

## Identify users on login and sign-up

This option is off by default. When enabled, `login` and `sign_up` send an extra `identify` request alongside the event if consent is granted and the event has a nonblank `user_id`. Traits come from GA4 `user_data`, including email, phone and the first address.

Email and phone travel raw over HTTPS by default. **Advanced → Hash email and phone before sending** trims, lowercases and hashes these identify traits. Existing 64-character hex hashes are preserved. You can also supply `sha256_email_address` and `sha256_phone_number`. Supply one value per field. Usually leave it off: Hardal hashes email and phone for each ad platform, and pre-hashing may reduce match rates.

## Delivery and permissions

The tag waits for every request. Each must return HTTP 2xx without `data.skipped: true`. A skipped response (such as a bot request), HTTP error, timeout or network error fails the tag. There are no retries. **Timeout** defaults to 3000 ms per request. **Debug Mode** is off by default and limited to Server Preview.

The tag reads event data, the request User-Agent and remote address, and the container ID for debug logs. It forwards the User-Agent from the event or request. HTTP permission allows any destination because you can supply your own tracking URL. The tag reads and writes no cookies.

## Development

- `template.tpl` is the template and `metadata.yaml` is the Gallery metadata. Its `versions` list names the released commits, newest first; the Gallery publishes the commit in the top entry.
- The unit tests live in the template's `___TESTS___` section, so they also run in GTM's template editor (**Tests** tab).
- CI (`validate / checks`) runs `.github/scripts/validate.mjs` on every pull request and on pushes to `main`. It checks the template sections, JSON, YAML, JavaScript syntax, sandbox restrictions, permissions and `metadata.yaml`, then runs every S-1..S-10 test case. Run these commands locally.

```sh
npm install --no-save --no-package-lock --prefix .github/scripts js-yaml@4.1.0 acorn@8.14.1
node .github/scripts/validate.mjs
```

- Changes reach `main` only through a reviewed pull request.

## License

Apache 2.0 — see [LICENSE](LICENSE).

## Links

- [Hardal documentation](https://docs.usehardal.com)
- [Hardal website](https://hardal.ai)
- [Report an issue](https://github.com/usehardal/gtm-server-template/issues)
