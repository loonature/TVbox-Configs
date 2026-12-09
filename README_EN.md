# TVbox-Configs

Aggregates public video endpoints, verifies each one against a real CMS response, deduplicates and classifies them, then publishes subscriptions that TVBox, YSC and MoonTV clients can import directly. GitHub Actions regenerates every Monday 00:00 (UTC+8); edits can be published immediately from the admin page.

[中文](README.md) · [Disclaimer](DISCLAIMER_EN.md) · [Admin page](https://loonature.github.io/TVbox-Configs/) · [Live status](api/status.json)

## Quick start

TVBox / YSC: Settings → Config URL, paste:

```
https://ghproxy.net/https://raw.githubusercontent.com/loonature/TVbox-Configs/main/api/tvbox.json
```

If it fails, switch routes in order: `gh-proxy.org` → `ghfast.top` → Raw direct → GitHub Pages. The admin page lists and copies every route.

In YSC, enable the repository under "Repository Management" after import; delete the old config and clear the cache before changing the URL.

## Subscription files

| File | Clients | How to use |
| :-- | :-- | :-- |
| `api/tvbox.json` | TVBox / YSC | Single-repo config URL |
| `api/tvbox.txt` | Multi-repo TVBox / YSC | Multi-repo TXT index |
| `api/moontv.json` | MoonTV / LunaTV / KatelyaTV / DecoTV / MoonTVPlus | Paste JSON |
| `api/list.json` | OuonnkiTV / KVideo / LibreTV | JSON array of sources |
| `api/sources.txt` | Clients accepting `name\|API` | Plain text list |
| `api/healthy.json` | Scripts / dashboards | Verified sources only, with latency, group and searchable flag |

`status.json`, `mirror.json` and `index.json` are internal data — do not use them as a client config. `probe.json` is produced on demand by the cloud check behind the page's "Test" button.

## Maintenance

- Only endpoints that verify (a real vod list with playable links) reach the subscription.
- Entries labelled "adult" are **never written into published subscription files** by default; they stay in `sources/sources.json` for editing and probing. Publishing them requires an explicit `-allow-adult` flag or `TVBOX_ALLOW_ADULT=1`.
- The admin page can add, bulk import, test, edit, enable/disable and delete; edits are written to `sources/sources.json` and published on "Regenerate now" or the weekly run. Read-only without a token.
- Deletions are recorded in `removed`, so feeds never re-add them; `sources/feeds.json` is a one-shot queue that clears after a successful fetch.

## Deploy

1. Fork the repo and enable the workflows under Actions.
2. Settings → Pages: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Make the repo Public and enter a fine-grained token with `Contents` and `Actions` read/write for this repo in the admin page.

Subscription URLs follow your own account and repository automatically.

## Disclaimer

This project is a **config text generator**, not a content provider. It only arranges the **addresses and category labels** of third-party video endpoints into text. It does not crawl, download, store, cache, transcode, proxy or distribute any audiovisual content, and it cannot play anything.

- **Where endpoints come from**: entered by the user, or taken from third-party lists the user configured. The project owns none of them, holds no licence for any work, and warrants nothing about their content, rights status, legality or availability.
- **Restricted content**: the source list may include third-party "adult / NSFW" endpoints, for users of legal age only. Anyone below 18 (or the higher age where they live) must not access or import them.
- **At your own risk**: **a disclaimer cannot waive liability imposed by mandatory law, and it is not a defence to infringement.** Confirm compliance with local law and platform rules yourself, and never use the subscriptions to provide on-demand, live or commercial services to others.
- **Takedown**: rights holders may submit a notice through the repository Issues; entries will be removed or blocked after verification.

The full terms — 17 sections covering the project's nature and behavioural limits, third-party content and IP, no warranty, user obligations, age limits, limitation of liability, indemnity, infringement notices and takedown, scope of licence, platform rules, governing law and disputes, severability, and changes — are in **[DISCLAIMER_EN.md](DISCLAIMER_EN.md)**; Chinese version in [DISCLAIMER.md](DISCLAIMER.md).
