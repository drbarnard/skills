# Hosting a privacy policy: recommended deployment patterns

Most privacy-policy guides stop at "host it at a public HTTPS URL." That's the legal floor — but *how* you host matters for whether the policy stays accurate over the lifetime of the product. A policy that drifts away from what the code actually does is the single most common cause of FTC and AG enforcement actions.

This reference captures patterns that keep the policy honest by versioning it alongside the code, and patterns to avoid that let it drift.

Load at Phase 8 (compliance checklist) of the workflow when the user asks "where do I put this thing?"

---

## What a good hosting pattern gives you

1. **Source-of-truth versioning** — the policy lives in git alongside the code, so changes to one drive changes to the other.
2. **Diff-able in PRs** — when a developer adds a new SDK, the privacy policy change is part of the same PR.
3. **Build-time validation** — the policy can be linted, smoke-tested, and verified at deploy time.
4. **Cheap or free hosting** — most patterns below run at $0/month at app launch volume.
5. **A standalone copy** — even if the live host goes down, a local HTML copy survives.

## What a bad hosting pattern looks like

- Policy lives in **Notion / Google Docs / a hosted CMS** with no version control. Edits don't show up in PRs. Drift goes undetected.
- Policy is **hand-typed into iubenda / PolicyForge / Termly** with the canonical version living only on a vendor's dashboard. Subject to vendor outages, vendor takedowns, vendor terms changes.
- Policy is **a PDF attached to a marketing site** with no diff history. Updates are full rewrites, nobody can tell what changed.
- Policy is **inlined into the app binary** so users have to update the app to see new versions. Doesn't work for users who don't update.

The common failure mode in all of these: the policy is somewhere the developers don't routinely look at, so it stops reflecting reality.

---

## Recommended pattern: markdown source + build script + edge function

This is the strongest of the options below for any product team that wants their legal pages to evolve with their codebase.

### Layout

```
workers/legal/                  ← lives in the app's main repo
├── content/
│   ├── privacy.md              ← markdown source of truth
│   └── terms.md
├── build.py                    ← markdown → HTML, runs without deps
├── dist/
│   ├── index.html              ← generated standalone HTML (committed)
│   ├── privacy.html
│   └── terms.html
└── src/
    ├── index.ts                ← edge worker entry, serves embedded HTML
    └── content.generated.ts    ← generated TS module, imported by worker
```

### Update workflow

1. Edit `content/privacy.md` or `content/terms.md`.
2. Bump `**Effective Date:**` and `**Last Updated:**` at the top of the file.
3. Run `python3 build.py` (or equivalent in your stack).
4. Commit both the markdown and the regenerated HTML/TS.
5. Deploy the worker.
6. Smoke-test the live URLs.

The build script is small (under 500 lines of Python). It handles:
- Markdown → HTML conversion for a constrained subset of markdown (ATX headers, paragraphs, **bold**, *italic*, `[text](url)` links, `inline code`, lists, GFM tables, horizontal rules).
- Wrapping the body in a branded HTML template.
- Email obfuscation (replace plain-text emails with JS-reassembled spans so scrapers can't easily harvest).
- Writing both standalone HTML files AND a TypeScript module the worker imports.

### Why it works

- **Markdown is the source of truth.** Diffs in PRs show meaningful prose changes.
- **HTML is a build artifact.** Committed so deploy agents (Codex, CI runners) don't need a build toolchain. Inspectable locally by opening the file.
- **Edge worker is small.** Just route → serve embedded HTML. No upstream fetch, no template rendering at request time, no markdown parsing. The worker is hard to break.
- **Standalone fallback.** If the edge worker is misbehaving, the same `dist/*.html` can be uploaded to any static host (Cloudflare Pages, Vercel, S3, GitHub Pages) in five minutes.

### When NOT to use this

- If you don't already have a Cloudflare Worker / Vercel Edge Function / similar in your stack, the setup cost may not be worth it for a single static page. Use the "static site" patterns below instead.

---

## Alternative: static site (Cloudflare Pages, Vercel, Netlify, GitHub Pages)

If you don't want a worker, deploy the same `dist/` directory as a static site.

### Layout

Same as above, but skip `src/` and the edge worker entirely. Point the static host at `workers/legal/dist/` (or rename to `web/legal/` since it's no longer a worker).

### Update workflow

1-4: same as the worker pattern.
5. `wrangler pages deploy dist/` (Cloudflare Pages) or `vercel deploy` (Vercel) or push to the deploy branch (GitHub Pages, Netlify auto-deploy).
6. Smoke-test.

### Why it works

- Zero infrastructure beyond the static host. Free tier covers tiny indie apps indefinitely.
- Same diff/PR/review benefits as the worker pattern.
- Slightly harder to do redirects (`/privacy` → `/privacy-policy`) without an edge function, but most static hosts have a `_redirects` file or routing config that handles it.

### When NOT to use this

- If you need server-controlled cache headers, CSP nonces, or anything beyond basic static delivery.

---

## Alternative: marketing-site repo with `/privacy` and `/terms` routes

If you already have a marketing site (Next.js, Astro, SvelteKit, etc.), drop the privacy markdown into that repo and render it through the existing site's content pipeline.

### Layout

```
marketing-site/
├── content/legal/
│   ├── privacy.md
│   └── terms.md
└── routes/
    ├── privacy/+page.svelte    ← reads content/legal/privacy.md
    └── terms/+page.svelte
```

### Why it works

- One repo for the marketing site and the legal pages. Easy mental model.
- Whatever build pipeline you use for the marketing site (Markdown plugin, MDX, content loader) handles the legal pages.

### When NOT to use this

- If the marketing site lives in a different repo from the app. The legal-pages-in-app-repo benefit (atomic PRs adding SDKs + updating disclosures) is lost.

---

## Anti-pattern: a hosted-vendor policy generator

Iubenda, Termly, PolicyForge, TermsFeed, etc. host generated policies on their own infrastructure and let you embed them via an iframe or a generated HTML snippet.

### Why this is fragile

- **The vendor's templates may not match your actual practices.** Their forms ask categorical questions; your codebase has the real answer. The two routinely diverge.
- **You depend on the vendor's uptime, terms changes, and business continuity.** Several vendors in this space have changed pricing dramatically or shut down with little notice.
- **You may not control the canonical URL.** If you ever switch vendors, every link in the app, App Store listing, and marketing materials may need to change.
- **No diff history.** You can't see what changed when, can't blame which PR introduced a drift between the policy and the code.

### The defensible exception

Hosted policies *can* work as a temporary stopgap when you're about to ship and don't have time to build a proper pipeline. But move off them as soon as you have a real launch behind you. The right time is: when you're about to add a new SDK, generate the policy update via the skill, host it yourself going forward, and stop paying the vendor.

---

## Generic markdown → HTML build script (no dependencies)

The minimal pieces a build script needs:

```python
# build.py — minimal viable markdown → HTML build for a privacy policy.
# Replace TEMPLATE with your branded HTML wrapper.

import re
from pathlib import Path

TEMPLATE = """<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{title}</title>
  <style>{css}</style>
</head>
<body>
  <main>{body_html}</main>
</body>
</html>"""

CSS = """body { max-width: 720px; margin: 2rem auto; padding: 0 1rem;
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif;
  line-height: 1.6; color: #1a1a1a; }
h1, h2, h3 { line-height: 1.2; }
table { border-collapse: collapse; width: 100%; }
th, td { padding: 0.5em; border-bottom: 1px solid #ddd; text-align: left; }
a { color: #0066cc; }
"""

def md_to_html(text: str) -> str:
    # Minimal parser supporting: # headers, **bold**, *italic*, [text](url),
    # `inline code`, - lists, GFM tables, --- horizontal rules, paragraphs.
    # A production implementation runs ~200-300 lines of Python with no
    # external dependencies. See the "Production build.py checklist" below
    # for the full feature set.
    ...
    return body_html

def main():
    for slug, title in [("privacy", "Privacy Policy"), ("terms", "Terms of Service")]:
        md = Path(f"content/{slug}.md").read_text()
        html = TEMPLATE.format(title=title, css=CSS, body_html=md_to_html(md))
        Path(f"dist/{slug}.html").write_text(html)

if __name__ == "__main__":
    main()
```

### Production build.py checklist

A complete working build script for this pattern should:

- Parse the constrained markdown subset above (ATX headers, paragraphs, bold/italic, links, inline code, unordered/ordered lists, GFM tables, horizontal rules — no nested lists, no blockquotes, no fenced code blocks)
- Wrap the rendered body in a branded HTML template (brand colors, logo SVG, typography matching the app's design system)
- Obfuscate plain-text email addresses (replace with JS-reassembled spans so naive scrapers can't easily harvest them)
- Emit both standalone HTML files (for static-host fallback and local preview) AND, if using the edge-function pattern, a TypeScript or JavaScript module the worker can import as string constants
- Be runnable with zero external dependencies (Python stdlib, or Node + a couple of stdlib equivalents) so any deploy agent can rebuild from a clean clone
- Print a one-line success summary for CI smoke tests

Implement once for your stack and reuse across products.

---

## Cross-cutting requirements regardless of hosting

1. **Public HTTPS URL.** Required by App Store Connect, Google Play Console, and every regulatory framework. No password-gated policies.
2. **Stable canonical URLs.** Once published, never change `/privacy` and `/terms` paths. App Store listings, marketing emails, and other apps' policies link to them. 301-redirect old URLs if you ever do change them.
3. **Mobile-responsive rendering.** Most users read on phones. Tap targets, font size, contrast all matter.
4. **No tracking on the policy page itself.** Don't load analytics, ads, or cookies on the privacy policy URL. The page is a legal document, not a marketing surface.
5. **Cache invalidation.** When you publish a new version, users should see it within minutes. Don't set multi-day cache headers.
6. **Effective Date and Last Updated visible above the fold.** Both, not just one.
