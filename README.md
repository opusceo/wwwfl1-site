# wwwfl1-site

Preview site for Erik Hošek’s Ascend NPU / AI-training notes (eventual home: wwwfl1.com).

## Look

Research-lab notebook: warm paper background (dark via `prefers-color-scheme`), Fraunces + Source Sans 3 + IBM Plex Mono, numbered experiment cards with pulled-out result stats, editorial article layouts.

## Stack

- Static HTML + CSS (no build step, no JS framework)
- Hosted on Cloudflare Pages (preview `*.pages.dev` until DNS moves)
- Comments: [Giscus](https://giscus.app) → GitHub Discussions on this repo

## Local preview

```bash
python3 -m http.server 8080 --directory .
```

## Giscus setup (one-time, needs a browser)

1. Enable **Discussions** on this repository (Settings → General → Features → Discussions).
2. Install the GitHub App: https://github.com/apps/giscus — grant access to `opusceo/wwwfl1-site`.
3. Open https://giscus.app , select this repo, category **Announcements** (or create one), theme matching the page.
4. Copy `data-repo-id` and `data-category-id` into every article’s Giscus `<script>` (search for `REPLACE_WITH_GISCUS_`).

## Deploy

Cloudflare Pages project: `wwwfl1-site`, production branch `main`, direct upload (static root).
