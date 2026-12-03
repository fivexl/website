# Website analytics: Google Tag Manager with consent

The site loads **Google Tag Manager (GTM)** only after a visitor accepts analytics in the cookie banner, and only on the production hostnames. **Google Analytics 4** (`G-55723FLKQ9`) is configured inside the GTM container, not on the site: the site never loads `gtag.js` directly.

Cloudflare Web Analytics (added by Cloudflare at the edge, cookieless) runs separately and is not part of this setup.

## Turning it on

1. In `config.toml`, set the GTM container ID:

   ```toml
   [params.analytics]
     gtm_id = "GTM-MB95LRJZ"
     hosts = ["fivexl.io", "www.fivexl.io"]
   ```

2. Set up the GTM container as described under [GTM container setup](#gtm-container-setup).
3. Deploy. Until `gtm_id` is set, nothing analytics-related is added to any page: no GTM script, no banner, no Cookie settings link.

## How it works

Every page uses the global layout `themes/example/layouts/_default/baseof.html`, so every page gets this exactly once.

1. **In `<head>`** (`partials/analytics/gtm_head.html`, included at the top of `partials/head.html`):
   - Sets the Consent Mode v2 defaults before anything else: `ad_storage`, `ad_user_data`, `ad_personalization` and `analytics_storage` are all `denied`.
   - Checks the hostname against `hosts`. On any other host (local `hugo server`, `*.workers.dev` previews, staging) it never loads GTM, so those environments can't send data to the production GA4 property.
   - If the visitor accepted before (stored in `localStorage` under `fivexl-consent`, valid for 12 months), it sends a consent update (`analytics_storage: granted`) and loads GTM with the official GTM snippet.
   - A guard (`window.__fivexlGtmLoaded`) makes sure GTM is initialised only once per page, even if the visitor clicks Accept again.
   - The small `gtag()` helper only pushes consent commands to the `dataLayer`, as Google documents for Consent Mode with GTM. It does not load `gtag.js`.
2. **At the end of `<body>`** (`partials/analytics/consent_banner.html`), shown on the production hostnames only:
   - **First visit**: a small card in the bottom-right corner with **Accept all** and **Reject all** (they look the same) and **Show details**. It stays until the visitor chooses.
   - **Show details**: a centred window with the cookie categories the site uses, **Strictly necessary** (always on) and **Analytics** (a switch), each with a list of its cookies, and **Accept all**, **Reject all** and **Save and close**. Closing it without choosing brings the corner card back.
   - Only categories with real cookies are listed. Add a category (for example Marketing for LinkedIn Insight) only when a tool in it is added.
   - Accept: saves the choice, sends `analytics_storage: granted`, loads GTM.
   - Reject: saves the choice, sends `analytics_storage: denied`, does not load GTM.
3. **Footer** (`layouts/partials/footer.html`): a **Cookie settings** link opens the settings window. Withdrawing consent there deletes the `_ga` and `_ga_*` cookies, and GTM no longer loads on the next pages.

### Why there is no `<noscript>` GTM snippet

GTM's `<noscript>` iframe loads the container for visitors without JavaScript. It can't read the visitor's consent choice, so it would load GTM without consent. GA4 can't run without JavaScript anyway, so it would add nothing to analytics. It is left out on purpose so that tracking always respects consent.

### Page views

The site is a classic multi-page site: every navigation is a full page load, and GTM is loaded once per page. The GA4 tag sends one `page_view` per page load. To avoid duplicate page views, follow the container setup below: no History Change trigger, and GA4 enhanced measurement must not count browser-history changes as page views.

## GTM container setup

In the GTM container (Tag Manager → your container):

1. **Consent overview**: Admin → Container Settings → turn on **Enable consent overview**.
2. **Google tag** for GA4:
   - Tag type: Google tag. Tag ID: `G-55723FLKQ9`.
   - Trigger: **Initialization - All Pages** (one trigger only; no History Change trigger).
   - Consent settings: **Built-in consent checks** (`analytics_storage`). Under Additional consent checks, choose **Require additional consent for tag to fire** and add `analytics_storage`.
3. Don't add another GA4 or Google tag for the same ID, and don't add Universal Analytics or other `gtag.js` tags.
4. **Contact form conversion** (`generate_lead`, see [Conversions](#conversions)):
   - Variables → User-Defined → New → **Data Layer Variable**: `form_type` (name `DLV - form_type`) and `lead_type` (name `DLV - lead_type`).
   - Triggers → New → **Custom Event**, event name `generate_lead`, fires on All Custom Events. Name it `CE - generate_lead`.
   - Tags → New → **Google Analytics: GA4 Event**: Measurement ID `G-55723FLKQ9`, event name `generate_lead`, event parameters `form_type` = `{{DLV - form_type}}` and `lead_type` = `{{DLV - lead_type}}`. Trigger: `CE - generate_lead`. Consent settings: require additional consent `analytics_storage`, as for the Google tag.
5. Publish the container.

In GA4 (Admin → Data streams → the web stream for fivexl.io):

- **Enhanced measurement** → Page views → Show advanced settings → turn **off** "Page changes based on browser history events".
- **Enhanced measurement** → turn **off** "Form interactions" (it isn't needed, and it keeps form activity out of analytics).
- **Redact data**: turn on email redaction and query-parameter redaction (add parameters such as `email`, `name`).
- Admin → Events: once `generate_lead` has arrived (it can take up to a day to show), mark it as a **key event**. It is one of Google's recommended events, so it may already be listed.
- Admin → Data collection and modification → **Data retention**: choose the retention period (for example 14 months). The Privacy Policy refers to "the retention period set in our Google Analytics account".

## Conversions

The contact form (`themes/example/layouts/partials/contact_form.html`, used on `/contact/` and `/retainer/`) pushes one event after a successful submission:

```js
window.dataLayer.push({ event: 'generate_lead', form_type: 'contact', lead_type: 'consulting_inquiry' });
```

- It runs only after the Worker (`/api/contact`) answers with `ok: true`, that is after the person was saved in Attio. Button clicks, validation errors, captcha failures and failed requests never push it.
- It runs once per submission: after success, the form is replaced by the thank-you message, so it can't be sent again without reloading the page.
- It is pushed only when GTM is loaded (`window.__fivexlGtmLoaded`), so only on the production hostnames and only for visitors who accepted analytics. Without consent nothing is added to the `dataLayer`, so GTM can't send it later when the visitor accepts on the same page.
- It carries only the two fixed values above: no name, email, project description or page content.

## Personal data

Nothing on the site sends personal data to Google Analytics:

- The site pushes nothing to the `dataLayer` except the consent commands above and the contact form's `generate_lead` event, which has only fixed values (see [Conversions](#conversions)). There are no user IDs and no form data.
- All forms (contact, newsletter, webinar, recording, guide download) post to the Worker API or Brevo with `POST`. Names, email addresses and project descriptions never appear in page URLs, page titles or the `dataLayer`.
- After a webinar registration, the visitor is sent to a thank-you page whose address contains no personal data.
- Campaign tags (`utm_*`) in page addresses are the only query parameters GA4 sees, and they contain no personal data.

When adding tags in GTM, don't add form-submission triggers that read field values, and don't send click text or page content that may contain personal data.

## Existing implementations checked (2 December 2026)

- **Code**: no occurrence of `G-55723FLKQ9`, `gtag`, `googletagmanager.com` or Google Analytics in the repository or its git history.
- **Server side**: the Cloudflare Worker (`src/`) has no Google Analytics Measurement Protocol calls.
- **Cloudflare Zaraz** (configured in the Cloudflare dashboard, so not visible in the code): it had three tools firing on every page view without consent: **Google Analytics 4** (the source of the existing `G-55723FLKQ9` data, which showed only the `/webinars/` page from November 2026), **HubSpot** (no longer used; FivexL moved to Attio) and **LinkedIn Insight**. All three were switched off on 2 December 2026. Don't turn the Zaraz GA4 tool back on: GA4 now runs through GTM, and both together would count every page view twice and bypass consent.
- **Live site**: fivexl.io also loads Cloudflare Web Analytics (`cloudflareinsights.com/beacon.min.js`), which is cookieless and stays as it is.

If LinkedIn Insight is needed later (for LinkedIn ad conversions or retargeting), add it in GTM behind a separate **Marketing** consent choice in the banner, and list LinkedIn in the Privacy Policy.

## Deploying

Cloudflare Workers Builds deploys every push to `main`. If a merge doesn't show up as a new `main` build under Workers & Pages → website → Deployments, nothing was deployed: push a new commit to `main` (for example through a small PR) to trigger a fresh build.

## Testing

1. Set `gtm_id` and add your test host to `hosts` in a separate config file, for example `test.toml`, then build with `hugo --config config.toml,test.toml`.
2. Open a page: the banner shows, `dataLayer` has `consent default denied`, and no request goes to `googletagmanager.com`.
3. Reject: no GTM request. Reload: no banner, still no GTM.
4. Cookie settings → Accept: exactly one request to `gtm.js`. Reload: GTM loads once, no banner.
5. Cookie settings → Reject: `_ga` cookies are removed, and GTM no longer loads after a reload.
6. On a host not listed in `hosts`: no banner and no GTM.
7. In GTM **Preview** mode on fivexl.io: the GA4 tag fires once per page, only after Accept.
8. Contact form, in GTM **Preview** mode on fivexl.io with analytics accepted:
   - Submit with an empty field or a wrong email: the browser shows the validation message, and no `generate_lead` appears in Tag Assistant.
   - Submit a real test request: after the thank-you message, Tag Assistant shows one `generate_lead` event with `form_type: contact` and `lead_type: consulting_inquiry`, and the GA4 Event tag fires once. The person appears in Attio as before.
   - With analytics rejected: the form still works and the person is saved in Attio, but `window.dataLayer` has no `generate_lead`.
   - In GA4 → Reports → Realtime, `generate_lead` shows under Event count by Event name.

## Files

| File | Change |
|---|---|
| `config.toml` | `[params.analytics]`: `gtm_id` and `hosts` |
| `themes/example/layouts/partials/analytics/gtm_head.html` | New: Consent Mode defaults, hostname check, GTM loader (official snippet), consent API |
| `themes/example/layouts/partials/analytics/consent_banner.html` | New: cookie banner and its script |
| `themes/example/layouts/partials/head.html` | Includes `gtm_head.html` at the top of `<head>` |
| `themes/example/layouts/_default/baseof.html` | Includes the banner at the end of `<body>` |
| `themes/example/layouts/partials/contact_form.html` | `generate_lead` event after a successful submission |
| `layouts/partials/footer.html` | Cookie settings link (desktop and mobile) |
| `themes/example/assets/sass/consent.scss` | New: banner and footer link styles |
| `themes/example/assets/sass/main.scss` | Imports `consent.scss` |
| `content/privacy-policy/_index.md` | New "Analytics and cookies" section; Google added to service providers |
| `docs/analytics.md` | This document |
| `README.md` | Link to this document |
