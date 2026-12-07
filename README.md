<div align="center">

# robots.txt Builder & Checker

**A free, no-signup tool to build a correct `robots.txt` and lint one you already have.** Decide which AI crawlers (ChatGPT, Claude, Perplexity, Google AI) may read your site, point crawlers at your sitemap, then copy or download the file.

### 👉 [Use it live](https://anirudh-katti.github.io/robots-txt/)

By [Anirudh Katti](https://anirudh.asquareaidigitallabs.co.uk) · SEO · AEO · GEO

</div>

---

## What it does

**Build**
- Allow your whole site, allow it with specific paths blocked, or block all crawlers.
- Control AI answer engines: allow them (best for AEO/GEO), block training crawlers but keep answer engines, or block all of them.
- Add your `Sitemap:` line.
- A live **checks panel** flags the common mistakes as you build.

**Check**
- Paste an existing `robots.txt` and get flagged for: no `User-agent`, accidentally blocking the whole site, a missing sitemap, blocked CSS/JS, and rules sitting before the first user-agent group.

Everything runs **in your browser**, nothing is uploaded or stored.

## Why the AI-crawler control matters

`robots.txt` is now where you decide whether AI answer engines can read and cite your pages. Block `GPTBot` or `Google-Extended` and you opt out of training; block `PerplexityBot`, `ClaudeBot` or `OAI-SearchBot` and you drop out of live AI answers too. Getting this right is a core part of AEO / GEO, so the tool separates **training crawlers** from **answer engines** and explains the trade-off.

## How to use

1. Open the [live tool](https://anirudh-katti.github.io/robots-txt/).
2. Pick your crawler and AI-engine rules, add your sitemap.
3. Hit **Download** (or **Copy**) and put the file at the root of your domain, so it's live at `https://yoursite.com/robots.txt`.

## Honest-use rule

Only block what you genuinely want kept out of search and AI answers. Blocking crawlers to "save crawl budget" usually costs you more visibility than it saves.

## Tech

One self-contained `index.html`, no build step, no dependencies, hosted free on GitHub Pages.

## License

[MIT](https://opensource.org/licenses/MIT)
