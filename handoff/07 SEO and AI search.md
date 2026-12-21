---
title: SEO and AI search
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, seo]
---

# SEO and AI search

Back to [[00 Start here]].

## What is in place

- Each page that should be found has a unique title (60 characters or less), a description (140 to 160 characters), a canonical link, Open Graph and Twitter tags, and one H1 with the page's main phrase.
- **JSON-LD** (structured data) in each page head: `index.html` has WebSite, DryCleaningOrLaundry (address, map position, phone, email, store hours, price list) and FAQPage; `pricing.html` and `contact.html` have BreadcrumbList and the business. Only store hours are marked up as opening hours; attendant hours are text.
- The hero paragraph on `index.html` is an "answer-first" summary meant to be quoted by AI assistants: factual, about three sentences.
- `robots.txt` allows every crawler, AI crawlers included (GPTBot, ClaudeBot, PerplexityBot, Google-Extended and others) and points to the sitemap.
- `sitemap.xml` lists the 3 pages; each `lastmod` is the page's last commit date (today if the page has uncommitted edits).
- `llms.txt` is a plain-text summary of the shop, hours, services and the full price list, for AI crawlers.
- Reviews are never marked up as `Review` or `AggregateRating` (Google forbids it for reviews you show about yourself).

## The sync script (read this before changing any fact)

`tools/seo/build_seo.py` writes the head tags, JSON-LD, `sitemap.xml`,
`robots.txt` and `llms.txt`. Never hand-edit that output: the next build
overwrites it.

The script reads **only three things** from the pages: the hero summary, the FAQ,
and the dry-cleaning list (the 5 tabs on `pricing.html`). **Everything else it
writes is typed into the script itself:** every page title and description
(`PAGES`), the address, phone, email and map position, store hours (`HOURS`),
attendant hours (`ATTENDANT`), the wash & fold and fold-only prices (`per_lb(...)`,
twice each), "from $3.45", four sample dry-cleaning prices (`REP`: the build stops
with an error if one no longer matches the page), the effective date, the pickup
terms, and the top half of `llms.txt`. `tools/seo/verify_seo.js` also hard-codes
some of these (the per-lb prices, store hours, address, phone, parts of
`llms.txt`).

So when a price, hours, the address, the phone, the email or a delivery term
changes:

1. Edit the pages.
2. `grep -n -F '<old value>' tools/seo/build_seo.py tools/seo/verify_seo.js` and edit every hit.
3. Run the build: `python3 tools/seo/build_seo.py` (safe to run again and again).
4. Run the checks (below).

If you skip step 2, the old value stays in Google's data and `llms.txt`, and the
checks can still pass.

To run the checks (Node.js with Playwright and Chromium installed globally):

```
python3 -m http.server 8000 &     # or run it in a second terminal
NODE_PATH=$(npm root -g) node tools/seo/verify_seo.js
kill %1
```

It runs 101 checks (JSON-LD parses, name, address and phone match, the FAQ and
the dry-cleaning list match the page, wash & fold prices and store hours match
fixed values in the script, one H1, title and description lengths, no sideways
scroll). All 101 must pass.

When the main domain changes: edit `SITE` at the top of `build_seo.py` and in
`verify_seo.js`, and re-run the build. Then update by hand the canonical link in
`about.html` and `service.html` (the script only adds one if it is missing) and
the `destination` of the host redirects in `vercel.json`.

## What brings customers (research, Oct 2026)

- .com versus .ca barely matters. The **Google Business Profile** (Maps listing), reviews and directory listings drive local and AI visibility.
- Google listing: categories laundromat + dry cleaner, services, hours, photos, website = `https://southernstarlaundry.com`. The same name, address and phone everywhere.
- Free listings worth claiming: Bing Places, Apple Business Connect, Yelp. Rename the Facebook page, then link it from the site.
- Keep collecting Google reviews.
- Ads (later): the final URL must be the .com itself (not a redirect); target a radius around the shop with "Presence" location targeting.
