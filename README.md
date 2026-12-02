# website
[![Better Stack Badge](https://uptime.betterstack.com/status-badges/v1/monitor/wb85.svg)](https://uptime.betterstack.com/?utm_source=status_badge)

Hugo static site for [fivexl.io](https://fivexl.io/), deployed to Cloudflare Workers Static Assets.

## Local development

```bash
hugo server --buildDrafts
```

## Build

```bash
hugo --minify
```

The generated site is written to `public/`.

## Deployment

Cloudflare builds this repository from Git and deploys it with Wrangler using [wrangler.toml](wrangler.toml).

Recommended Cloudflare build settings:

- Build command: `hugo --minify`
- Build output directory: `public`
- Build variable `HUGO_VERSION = 0.162.1`: the build image's default Hugo (0.147.x) fails to render this site.

Redirects and `410 Gone` responses are repo-owned in [src/worker.js](src/worker.js). The Worker also preserves the current `www.fivexl.io` to `fivexl.io` permanent redirect.

## Analytics

Google Tag Manager loads only with visitor consent and only on fivexl.io. See [docs/analytics.md](docs/analytics.md) for how it works, how to turn it on and how to set up the GTM container.
