---
title: Work history A to Z
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, history]
---

# Work history A to Z

Back to [[00 Start here]]. The day-by-day detail (with every check that was run)
is the **Session log**: Oct 7 to Nov 3, 2026 in [[11 Session log archive]], later
entries at the bottom of `AGENTS.md`. Commit ids below can be
opened at `github.com/iphaminh/laundry-service-website/commit/<id>`.

## Before Oct 2026: the original site (by `phuocviet`)

- **Aug 2024:** first version (`250a4e7`), built on the "DRYME" template from HTML Codex (Bootstrap and jQuery), hosted on the previous maintainer's own Vercel account.
- **Sep 2024 to Apr 2025:** small updates: favicon, rounded corners, pricing layout, a free-shipping banner, navbar, email.
- **Oct 2025:** a Mid-Autumn Festival theme (branch `midfall-theme`, PR #1).
- **Jun 2026:** a summer theme, an updated pricing table, and a popup announcing the new prices (PRs #2 and #3).

## Oct 7 to 9, 2026: first fixes and the handover

- Claude reviewed the old site against MT's real information and made 6 commits, merged in **PR #4** (Oct 8): correct prices and delivery rules, contact email, links, store and attendant hours, Alterations and ATM, real Google reviews, SEO tags, cleanup (the template's blog pages, PHP mail script, sample stats and stock images removed); the older testimonials were then replaced by four real Google reviews.
- The repo moved from `phuocviet` to `iphaminh`. Claude created the Vercel project `sscoinlaundry` (addresses `sscoinlaundry.vercel.app` and `southern-star-coin-laundry.vercel.app`). The old maintainer's Vercel project was deleted later.
- `AGENTS.md`, `CLAUDE.md` and `.vercelignore` were added (`1fd97a1`): shared notes so Claude and Codex can take turns.

## Oct 23, 2026: phone fixes, then a full rebuild

- Three UI skills were added to `.claude/skills/` (`1439384`).
- Phone fixes on the old template (`ea57589`, branch `mobile-fixes`): hero, pricing cards, popup, stuck hover colours. Superseded the same evening.
- The site owner asked for a modern rebuild inspired by a Behance laundry landing page ("WashNow247"), with our own facts. Built from scratch with a multi-agent workflow (`2274a68`): new `index.html`, `pricing.html`, `contact.html`, one stylesheet, one small script; four reviews (content accuracy, phones, worst-case content, design) found 46 issues and fixed 41. SEO and AI-search work: per-page titles and descriptions, JSON-LD, `robots.txt`, `sitemap.xml`, `llms.txt`, and the sync tools in `tools/seo/`. The old template code and its credit were removed.
- **AI photos and a looping hero video** (`0577612`), made with Higgsfield (24.5 trial credits): hero washer, four service photos, a how-it-works photo, the share image, an 8-second silent video loop. The real shop photo stays on the self-serve card.

## Oct 24 to 26, 2026: finding the look

- **Oct 24:** the site owner said teal and coral looked like a bought template. Researchers and judges compared 3 directions on the real pages; "A: Warm Paper & Ink" won (`8a37e31`). The ATM card was removed (ATM stays in the FAQ). Fonts became self-hosted.
- **Oct 25:** direction B (linen + cobalt) was shown as a clickable preview (branch `preview-cobalt`), then the site owner picked **B with A's zoomed-out hero video** (`af4ebbb`). MT could not open preview links (Vercel login), so, with the site owner's OK, **preview login protection was turned off**.
- **Oct 26:** MT said the blue was "too blue, too saturated" and sent a flyer with calm steel and navy; a steel version was made (`42293d4`). MT and the site owner then found it "so dark" and chose **design C, "neighbourhood signage"**, in a light **soft denim blue**, without the three floating boxes in the hero (`e2fe709`, `48bbb31`). Details: [[05 Design decisions]].

## Oct 27, 2026: live

- After before/after pictures, the site owner said **"go live"**: the `redesign` branch was merged into `main` (fast-forward) and the new site went live on `sscoinlaundry.vercel.app`.
- Domain prices were compared. MT decided to buy the domains herself, with her own card (`19df4dd`).

## Nov 2 to 3, 2026: own domain

- **Nov 2:** MT bought `southernstarlaundry.com` and `southernstarlaundry.ca` at **Porkbun** (5 years, auto-renew on). Pointing the nameservers at Vercel failed (Vercel never created a DNS zone for them), so the site owner added the records at **Porkbun DNS** instead. Vercel verified all four names and issued certificates. The site moved to **https://southernstarlaundry.com** (`4a60d0f`): canonical links, JSON-LD, sitemap and `llms.txt` rebuilt, and `vercel.json` redirects the old `.vercel.app` addresses.
- **Nov 3:** the sitemap dates now come from each page's last commit (`0e7a49b`). The site owner got step-by-step instructions for the free `info@southernstarlaundry.com` email forward and for Google Search Console, Bing Webmaster Tools and the Google listing link. Whether those were done is not recorded yet ([[09 Open items and next steps]]).

## Dec 2026

- **Dec 21:** MT changed **Saturday attendant & pickup hours to start at 10 AM** (`66bd982`), the same as Sunday. Changed in all 9 places on the site, the JSON-LD and `llms.txt`. People are now finding the shop through Google; one customer asked for a business card, and a card with a QR code was offered.
- **Dec 21:** this handoff: the `handoff/` folder, the Notion page, `GEMINI.md`, a `.gitignore` for Obsidian's settings, and the oldest Session log entries moved out of `AGENTS.md` so that OpenAI Codex (which reads only its first 32 KiB) sees the whole file.

## Branches

- `main`: production, the only branch that matters.
- `redesign`: identical to an older `main`; `mobile-fixes`: superseded; `preview-cobalt`: an obsolete mock-up; `midfall-theme`: old, already merged. All can be deleted with the site owner's OK. Never merge `preview-cobalt`.
