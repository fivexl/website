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
   - Variables → User-Defined → New → **Data Layer Variable**: `form_type` (name `DLV - form_type`), `lead_type` (name `DLV - lead_type`) and `form_location` (name `DLV - form_location`).
   - Triggers → New → **Custom Event**, event name `generate_lead`, fires on All Custom Events. Name it `CE - generate_lead`.
   - Tags → New → **Google Analytics: GA4 Event**: Measurement ID `G-55723FLKQ9`, event name `generate_lead`, event parameters `form_type` = `{{DLV - form_type}}`, `lead_type` = `{{DLV - lead_type}}` and `form_location` = `{{DLV - form_location}}`. Trigger: `CE - generate_lead`. Consent settings: require additional consent `analytics_storage`, as for the Google tag.
5. **The other form events** (see [Conversions](#conversions)): add Data Layer Variables `DLV - webinar_id`, `DLV - webinar_name`, `DLV - resource_id` and `DLV - resource_name` the same way. Then, for each event name below, add a **Custom Event** trigger (`CE - <event>`) and a **GA4 Event** tag with the same event name, the parameters listed, the trigger, and the `analytics_storage` consent requirement:
   - `newsletter_signup`: `form_type`, `form_location`
   - `webinar_registration`: `form_type`, `form_location`, `webinar_id`, `webinar_name`
   - `webinar_recording_request`: `form_type`, `form_location`, `webinar_id`, `webinar_name`
   - `resource_download_request`: `form_type`, `form_location`, `resource_id`, `resource_name`

   Don't add `eventCallback` or `eventTimeout` as parameters: they are GTM's own keys for the webinar redirect. The quickest way to make each tag or trigger is to open an existing one → ⋮ (next to Save) → **Copy**, then change the name, the event name, the parameters and the trigger.
6. **CTA clicks** (`cta_click`, see [CTA clicks](#cta-clicks)): Data Layer Variables `DLV - cta_name` and `DLV - cta_location`, a Custom Event trigger `CE - cta_click`, and a GA4 Event tag `GA4 Event – cta_click` with parameters `cta_name` and `cta_location`, the trigger and the `analytics_storage` consent requirement.
7. Publish the container.

In GA4 (Admin → Data streams → the web stream for fivexl.io):

- **Enhanced measurement** → Page views → Show advanced settings → turn **off** "Page changes based on browser history events".
- **Enhanced measurement** → turn **off** "Form interactions" (it isn't needed, and it keeps form activity out of analytics).
- **Redact data**: turn on email redaction and query-parameter redaction (add parameters such as `email`, `name`).
- Admin → Data display → **Custom definitions** → Create custom dimension, scope **Event**, one for each parameter: `form_type`, `form_location`, `lead_type`, `webinar_id`, `webinar_name`, `resource_id`, `resource_name`, `cta_name` and `cta_location` (dimension name and event parameter the same). Without them the parameters are collected but don't show in standard reports. A dimension only collects data from the moment it is created. If a parameter isn't in the Event parameter dropdown yet, type its name.
- Admin → Events: once `generate_lead` has arrived (it can take up to a day to show), mark it as a **key event**. It is one of Google's recommended events, so it may already be listed. Mark the other form events as key events too if they count as conversions (for example `webinar_registration` and `resource_download_request`).
- Admin → Data collection and modification → **Data retention**: choose the retention period (for example 14 months). The Privacy Policy refers to "the retention period set in our Google Analytics account".

## Conversions

The contact form (`themes/example/layouts/partials/contact_form.html`, used on `/contact/` and `/retainer/`) pushes one event after a successful submission:

```js
window.dataLayer.push({ event: 'generate_lead', form_type: 'contact', form_location: 'contact_page', lead_type: 'consulting_inquiry' });
```

- It runs only after the Worker (`/api/contact`) answers with `ok: true`, that is after the person was saved in Attio. Button clicks, validation errors, captcha failures and failed requests never push it.
- It runs once per submission: after success, the form is replaced by the thank-you message, so it can't be sent again without reloading the page.
- It is pushed only when GTM is loaded (`window.__fivexlGtmLoaded`), so only on the production hostnames and only for visitors who accepted analytics. Without consent nothing is added to the `dataLayer`, so GTM can't send it later when the visitor accepts on the same page.
- `form_location` is `contact_page` on `/contact/` and `retainer_page` on `/retainer/`. It comes from `data-form-location` on the form: by default the page's folder name plus `_page`, or the shortcode's `location` value (`{{< contact_form location="..." >}}`).
- It carries only these fixed values: no name, email, project description or page content.

The other four forms push their own events the same way: once, after the same success check the form already uses to show its success message, and only when GTM is loaded.

| Event | Form | Pushed when | Parameters |
|---|---|---|---|
| `newsletter_signup` | Newsletter (`partials/newsletter_form.html`) | The Worker `/api/subscribe` answers `ok: true` | `form_type: newsletter`, `form_location` |
| `webinar_registration` | Webinar registration (`webinar-registration/registration.html`) | Brevo accepted the registration (Attio is saved after that, as before), before the redirect to the thank-you page | `form_type: webinar`, `form_location: webinar_page`, `webinar_id`, `webinar_name` |
| `webinar_recording_request` | Webinar recording (same file) | The Worker `/api/webinar` answers `ok: true` with the link | `form_type: webinar_recording`, `form_location: webinar_page`, `webinar_id`, `webinar_name` |
| `resource_download_request` | Guide download (`resources/single.html`) | Brevo accepted the form **and** the Worker returned the download link | `form_type: resource_download`, `form_location: resource_page`, `resource_id`, `resource_name` |

- `form_location` says where the form is: `subscribe_section` (the sign-up block at the bottom of most pages), `newsletter_page` (`/newsletter/`), `webinar_page`, `resource_page`, and for the contact form `contact_page` or `retainer_page`. For the newsletter it comes from `data-form-location` on the block around the form.
- `webinar_id` is the last part of the webinar page's address (for example `aws-agentcore`), and `webinar_name` is `webinar_name` from its front matter (or the title): the same name the Worker uses in Attio.
- `resource_id` is the guide's `download_id`, and `resource_name` is `guide_name` (or the title).
- **Webinar redirect:** the registration waits for GTM before going to the thank-you page. The event is pushed with `eventCallback`, which GTM calls once its tags have run. If GTM is slow or blocked, the page goes on after at most 1.5 seconds. Without consent there is no wait.
- After "Register someone else", a second registration is a new submission and sends its own event.

## CTA clicks

Every commercial call to action pushes one event when it is clicked:

```js
window.dataLayer.push({ event: 'cta_click', cta_name: 'book_consultation', cta_location: 'hero' });
```

- One listener in `partials/analytics/gtm_head.html` handles every link with a `data-cta-name` attribute. It runs in the capture phase, so it also sees clicks that the page's own script stops (the retainer quote popup), and it is added once per page, so each click is sent once.
- Like the form events, it pushes only when GTM is loaded: on the production hostnames and after the visitor accepted analytics.
- It sends only the two values below: no link text, URL or page content. GA4 already records the page.
- The form events (`generate_lead` and the others) are unchanged. Clicking "Get a Quote" sends `cta_click`; submitting the quote form still sends `generate_lead`.

`cta_name` (from `partials/fn/cta_name.html`): an explicit name wins; otherwise any link to the contact page is `book_consultation` and any link to `#retainer-popup` is `get_quote`. Links that resolve to no name are not tracked, so service navigation, recruitment buttons and educational links send nothing.

| `cta_name` | CTA | Where |
|---|---|---|
| `contact` | Contact (header menu, `cta_name` in `config.toml`) | Every page |
| `book_consultation` | Book a consultation, Start Your Success Story, contact links in blog posts | Home, service pages, About, case studies, blog posts |
| `get_quote` | Get a Quote (opens the quote form) | `/retainer/` |
| `aws_security_review` | AWS Security Review card (`cta_name` on the `service_item`) | Home |
| `infra_clinic_apply` | Book a Free Discovery Call, Apply Now (external Google Form; only the click can be tracked) | `/infra_clinic/` |

`cta_location` is set by the template that renders the CTA:

| `cta_location` | Template |
|---|---|
| `navigation` | Header menu (`partials/header.html`) |
| `hero` | Top panel (`partials/double_panel.html`) |
| `middle` | `our_team` shortcode, case study testimonial, `service_item` card; the default for `button_cta` |
| `bottom` | Closing call-out (`callout_cta` shortcode and the `callout_cta_*` section of the service, retainer and Infra Clinic layouts), About page, case study benefits |
| `inline` | Contact links in Markdown text (`_markup/render-link.html`) |

To track a new CTA: use `button_cta` (or `callout_cta`, `our_team`) with a link to the contact page or `#retainer-popup`, or give it `cta_name`. For a new kind of CTA, add a new standardized name here and pass it as `cta_name` (front matter `button_cta.cta_name`, `callout_cta_name`, or the shortcode's `cta_name`).

## Personal data

Nothing on the site sends personal data to Google Analytics:

- The site pushes nothing to the `dataLayer` except the consent commands above and the form events, which have only fixed values and the webinar's or guide's ID and name (see [Conversions](#conversions)). There are no user IDs and no form data.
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
   - Submit a real test request: after the thank-you message, Tag Assistant shows one `generate_lead` event with `form_type: contact`, `form_location: contact_page` (or `retainer_page` on `/retainer/`) and `lead_type: consulting_inquiry`, and the GA4 Event tag fires once. The person appears in Attio as before.
   - With analytics rejected: the form still works and the person is saved in Attio, but `window.dataLayer` has no `generate_lead`.
   - In GA4 → Reports → Realtime, `generate_lead` shows under Event count by Event name.
9. The other forms, the same way in GTM **Preview** with analytics accepted. Use test details and delete the test person in Attio and Brevo afterwards.
   - Newsletter: subscribe in the block at the bottom of a blog post (`form_location: subscribe_section`) and on `/newsletter/` (`newsletter_page`). One `newsletter_signup` each.
   - Webinar registration: on an upcoming webinar (or a past one with `?registration=open`), register. One `webinar_registration` appears in Tag Assistant before the thank-you page loads, and the GA4 tag fires.
   - Webinar recording: on a past webinar with a recording, ask for it. One `webinar_recording_request` when the Watch button appears.
   - Guide download: download a guide. One `resource_download_request` when the download starts.
   - A validation error or a failed request sends no event, and with analytics rejected every form still works but sends nothing.
10. CTA clicks, in GTM **Preview** with analytics accepted. Tag Assistant keeps the events from before a page change. For each click, one `cta_click` with the `GA4 Event – cta_click` tag fired once:
   - Header **Contact**: `contact`, `navigation`.
   - Home: hero **Book a consultation** (`book_consultation`, `hero`), **AWS Security Review** card (`aws_security_review`, `middle`), **Our Team** button (`book_consultation`, `middle`), closing button (`book_consultation`, `bottom`). The other service cards send nothing.
   - `/retainer/`: each **Get a Quote** (`get_quote`, `hero` / `middle` / `bottom`) opens the popup; submitting the form there still sends `generate_lead` (`retainer_page`).
   - `/infra_clinic/`: **Book a Free Discovery Call** and **Apply Now** (`infra_clinic_apply`).
   - A case study: testimonial **Book a consultation** (`middle`) and **Start Your Success Story** (`bottom`).
   - A blog post with a contact link, for example `/blog/just-in-time-access-aws/`: `book_consultation`, `inline`.
   - `/career/` buttons and other blog links send no `cta_click`. With analytics rejected, nothing is pushed.

## Files

| File | Change |
|---|---|
| `config.toml` | `[params.analytics]`: `gtm_id` and `hosts` |
| `themes/example/layouts/partials/analytics/gtm_head.html` | New: Consent Mode defaults, hostname check, GTM loader (official snippet), consent API |
| `themes/example/layouts/partials/analytics/consent_banner.html` | New: cookie banner and its script |
| `themes/example/layouts/partials/head.html` | Includes `gtm_head.html` at the top of `<head>` |
| `themes/example/layouts/_default/baseof.html` | Includes the banner at the end of `<body>` |
| `themes/example/layouts/partials/contact_form.html`, `themes/example/layouts/shortcodes/contact_form.html` | `generate_lead` event after a successful submission, with `form_location` from `data-form-location` on the form |
| `themes/example/layouts/partials/newsletter_form.html` | `newsletter_signup` event |
| `themes/example/layouts/webinar-registration/registration.html` | `webinar_registration` and `webinar_recording_request` events; `form_location` on the ended-webinar newsletter block |
| `themes/example/layouts/resources/single.html` | `resource_download_request` event |
| `themes/example/layouts/partials/analytics/gtm_head.html` | `cta_click` listener |
| `themes/example/layouts/partials/fn/cta_name.html` | New: standardized CTA name |
| `themes/example/layouts/partials/button_cta.html`, `partials/double_panel.html`, `partials/case_study_testimonial.html`, `partials/header.html`, `shortcodes/our_team.html`, `shortcodes/callout_cta.html`, `shortcodes/service_item.html`, `shortcodes/case_study/benefits.html`, the service `single.html` layouts, `layouts/retainer/single.html`, `layouts/infra_clinic/single.html`, `layouts/about/list.html`, `layouts/_default/_markup/render-link.html` | `data-cta-name` and `data-cta-location` on commercial CTAs |
| `config.toml`, `content/_index.md`, `content/infra_clinic/index.md` | Explicit `cta_name` for the Contact menu item, the AWS Security Review card and the Infra Clinic CTAs |
| `layouts/partials/email_subscription.html`, `themes/example/layouts/partials/email_subscription.html`, `layouts/newsletter/single.html` | `data-form-location` on the newsletter blocks |
| `layouts/partials/footer.html` | Cookie settings link (desktop and mobile) |
| `themes/example/assets/sass/consent.scss` | New: banner and footer link styles |
| `themes/example/assets/sass/main.scss` | Imports `consent.scss` |
| `content/privacy-policy/_index.md` | New "Analytics and cookies" section; Google added to service providers |
| `docs/analytics.md` | This document |
| `README.md` | Link to this document |
