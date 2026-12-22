# Southern Star Coin Laundry website: project notes for AI agents

This file is the shared memory between the AI assistants that work on this site
(Claude Code, OpenAI Codex and Gemini, taking turns). Read all of it before changing
anything, and follow the start and end checklists so nothing is lost between
sessions.

**Only one agent works at a time.** Finish, push and log your work before the
other one starts.

## Start-of-session checklist

1. `git remote -v` must show `https://github.com/iphaminh/laundry-service-website`.
   If it shows `phuocviet`, run
   `git remote set-url origin https://github.com/iphaminh/laundry-service-website.git`.
2. `git fetch --all --prune`, then `git checkout main && git pull --ff-only`.
3. `git status` must be clean.
4. Check for unfinished work: `git branch -a --no-merged origin/main` and any open
   pull requests on GitHub.
5. Read the last entry of the **Session log** at the bottom of this file. It says
   what was done, where it is (branch or PR), and what is next.

## End-of-session checklist

1. Run the stale-value check and preview the pages (see "How to work on it").
2. Update **Status**, **Open items** and the **Session log** in this file.
3. Commit and push everything, this file included. Never leave work uncommitted.
4. The Session log entry must name the branch, the PR link if any, whether the
   change is merged and live, and what the next agent should do.
5. If you changed a business fact, an account or tool, or the way to work, update
   the matching note in `handoff/` too (and its `updated:` date), and tell the
   site owner the Notion copy needs the same change.
6. Keep this file under 32 KB (`wc -c AGENTS.md`): Codex reads only the first
   32 KiB and silently drops the rest. When it passes about 30 KB, move the
   oldest Session log entries to `handoff/11 Session log archive.md`.

## People

- **MT**: the shop owner. Business facts and decisions come from her.
- **Site owner**: GitHub `iphaminh`. Manages the site for MT, and owns the GitHub
  repo and the Vercel account. Ask them before anything that costs money or
  changes ownership, billing, domains or DNS.
- The previous maintainer (GitHub `phuocviet`) has handed everything over and is
  no longer involved.

## What this is

A small static marketing site for a laundromat and dry cleaner in North York,
Toronto. Plain HTML, one stylesheet and one small script: no framework, no
build step, no backend, no jQuery or Bootstrap. It was rebuilt from scratch in
Oct 2026 (design inspired by a Behance laundry landing page, adapted to our
facts) and no longer uses the old DRYME / HTML Codex template, so the old
"Designed by HTML Codex" credit rule no longer applies. If any HTML Codex file
is ever brought back, its credit must come back with it.

**Handoff notes.** `handoff/` holds a longer handoff for people and other AIs:
history, accounts and tools, runbook, a prompt to start a new AI (begin with
`handoff/00 Start here.md`; the files work as Obsidian notes). The same content
is in the site owner's private Notion page "Southern Star Coin Laundry: Website
handoff". `GEMINI.md` points Gemini CLI to this file, as `CLAUDE.md` does for
Claude Code; Codex reads this file directly. The notes are a snapshot of
2026-12-21: if they disagree with this file, this file wins.

## Hosting and deployment

| Thing | Value |
|---|---|
| Repo | `github.com/iphaminh/laundry-service-website` (public) |
| Production branch | `main`. Every push to `main` deploys to production automatically. Branches get Vercel preview deployments. |
| Vercel team | "iphaminh's projects" (Pro), team id `team_hiD7sIxXqfuItkb733M7Df9A` |
| Vercel project | `sscoinlaundry`, project id `prj_eHs2iNMqaPTQRRnhCHc1OpoAdAqy`, framework preset "Other", root `./` |
| Live URL (primary, since 2026-11-02) | https://southernstarlaundry.com |
| Other addresses | `www.southernstarlaundry.com`, `southernstarlaundry.ca` and `www.southernstarlaundry.ca` 308-redirect to the primary (Vercel project-domain redirects). `sscoinlaundry.vercel.app` and `sscoinlaundry-theta.vercel.app` 308-redirect to it through host rules in `vercel.json`. `southern-star-coin-laundry.vercel.app` still has a project-domain redirect to `sscoinlaundry.vercel.app`, so it takes two hops (`vercel.json` also has a host rule for it, which that redirect pre-empts; keep it); the site owner can point it straight at the .com in Vercel → Project → Settings → Domains (the MCP tools can't edit an existing project domain). |
| Domains | `southernstarlaundry.com` and `.ca`, registered at **Porkbun** in MT's own account, paid with her card, 5 years (to Nov 2031), auto-renew on. **DNS is Porkbun's** (Porkbun nameservers): apex A `216.150.1.1` + `216.150.16.1`, `www` CNAME `cname.vercel-dns.com`. On the .com Porkbun's 2 MX + SPF records (free email forwarding) and 2 old `_acme-challenge` TXT records stay. Vercel's own DNS was tried first and never created a zone for these external domains (`invalid_zone`), so don't switch the nameservers to Vercel. |

- Do **not** create another Vercel project for this repo. One already exists.
- Deployment Protection (Vercel Authentication) is **off** since Oct 25, 2026,
  at the site owner's request, so MT can open previews without a Vercel login.
  Every preview URL is public (fine: the repo is public too). Each branch has a
  fixed address that always shows its latest push:
  `https://sscoinlaundry-git-<branch>-iphaminhs-projects.vercel.app` (for
  example `-git-redesign-`). Don't turn protection back on without asking the
  site owner. If it is ever on again, a share link (Vercel MCP
  `get_access_to_vercel_url`) works for 23 hours for one deployment; never
  commit one.
- `.vercelignore` keeps `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `tools/`
  and `handoff/` off the live site.
- The old `.vercel.app` addresses must keep redirecting (old links, the Google listing
  until the site owner updates it). Never delete `vercel.json`'s host redirects.
- The old remote branch `midfall-theme` is already merged into `main`. It's safe
  to ignore or delete.

## Confirmed business facts (source of truth)

Confirmed by MT. If the site disagrees with this list, the list wins. Change it
only with new confirmation from MT.

- **Name:** Southern Star Coin Laundry
- **Address:** Unit 10, 3685 Keele Street, North York, ON M3J 3H6
- **Phone:** 437-423-3962 (`tel:+14374233962`)
- **Email:** southernstarcoinlaundry@gmail.com
- **Google Maps listing:** https://maps.app.goo.gl/hLKiNmSBhVdrMN4HA (about 4.2 stars from about 100 reviews as of Oct 2026)
- **Store hours:** open every day, 5 AM to 11 PM. Holiday hours may differ.
- **Holiday hours 2026/27** (MT's printed closure notice): closed at 7 PM on Dec 24
  and 25, 2026; closed at 5 PM on Dec 31, 2026 and Jan 1, 2027.
- **Attendant & pickup hours** (copied from the Google listing; Saturday changed
  by MT on 2026-12-21):
  - Mon, Wed, Thu, Fri: 10 AM to 5 PM, and 7 to 11 PM
  - Tue: 7 to 11 PM only
  - Sat: 10 AM to 11 PM
  - Sun: 10 AM to 11 PM
- **Wash & Fold:** $1.80/lb. Fold only: $1.00/lb. Minimum 10 lbs.
- **Turnaround:** ready in 1 day. Same-day is an add-on "fast service"; its price is **not known yet**.
- **Pickup & delivery:** free within 2 km, minimum 20 lbs (the site writes `2&nbsp;km`).
- **Services:** dry cleaning, wash & fold, pickup & delivery, alterations ("ask in store for pricing"), ATM on site.
- **Holiday promo (MT, Dec 2026):** Dec 14, 2026 to Jan 14, 2027. 20% off all dry
  cleaning and wash & fold; bills over $100 get 25% off. A bill of exactly $100
  gets 20% (confirmed by the site owner on 2026-12-21).
- **Dry-cleaning price list:** the item list on `pricing.html`, effective Jun 1, 2026. HST applies to all prices.
- **Social:** no Instagram. A Facebook page exists but still carries another business's name, so do not link it until it is renamed.

## Where things are in the code

- **Pages:** `index.html` (the landing page, all sections), `pricing.html` (full
  price list), `contact.html` (hours, map, pickup request). `about.html` and
  `service.html` are tiny `noindex` redirects to `index.html#about` and
  `index.html#services`, kept so old links and Google results still work.
- **Styles:** `css/site.css` only. Look: design C, "neighbourhood signage",
  in soft denim blue (chosen by the site owner on Oct 26, 2026). The file has
  two parts: sections 1–21 are the layout (grid, spacing, components), and
  the final part, section 22 "Direction C" (from its `@font-face` rules to the
  end), sets the look and overrides the older colour values above it. Every
  colour is a token in section 22's `:root` (commented with what it colours
  and its contrast), so recolouring means changing those tokens only; a short
  block at the very end holds the few rules a token can't reach. Main tokens:
  `--bg` `#F1E8D6` (cream) and `--card` `#FBF6EB` (paper, also the header and
  theme-color), `--blue` `#3A6496` (soft denim: links, icons, rings, step
  numbers, secondary buttons, logo disc), `--band-1/2/3` `#386092` →
  `#305583` (stats, pricing and booking bands, page heroes), `--navy`
  `#2E527E` (footer), `--hero-shade-*` (the hero overlay), `--cta` `#C23A1C`
  (brick red: the ONLY action colour, white label, `--cta-edge` painted edge),
  `--amber` `#FFCD4A` (sunflower spark: chip, kicker, checks, stat figures,
  stamps), `--aqua` `#F9DC8A` (pale butter labels and the wavy underline on
  blue), `--ink` `#1D2733`, `--text` `#3A4553`, `--muted` `#5B6573`. History
  of the blue: cobalt `#2A38C8` was "too blue, too saturated" (MT), the steel
  `#2F4770` / navy `#15233C` that followed was "so dark"; denim is the
  answer to both, so keep the blue light and calm and don't bring back
  near-black bands or heavy dark shadows. Shadows are hard offsets tinted in
  light denim. Hero: the washer photo/video full-bleed under a directional
  denim overlay (deep under the text, a light 22% veil on the right so the
  washer shows); on phones an even overlay. No floating cards in the hero:
  the site owner asked to remove the Google rating, the $1.80/lb badge and
  the address boxes there (the reviews section and the rest of the page
  still carry them). Section labels (small uppercase eyebrows) sit above
  every section heading. A faint grain sits on section backgrounds (an
  inline PNG in the `--grain` token). Every `:hover` rule
  must sit inside `@media (hover: hover) and (pointer: fine)` so taps on phones
  don't leave stuck colours; presses use `:active`.
- **Fonts:** self-hosted in `fonts/` (Fraunces for headings, prices and
  figures, variable with opsz/SOFT/WONK/wght axes; Hanken Grotesk for
  everything else), latin subsets from `@fontsource-variable`, SIL OFL 1.1
  (licences next to the files). Both are preloaded in each page `<head>`;
  no Google Fonts.
- **Script:** `js/site.js` (no dependencies): mobile menu, sticky-header shadow,
  pricing tabs, reviews prev/next, and the pickup form, which opens the
  customer's email app with a pre-filled message to the shop email. Everything
  still works with JavaScript off (all price tabs show, the form is a plain
  form, FAQ uses native `<details>`).
- **Holiday strips:** `#holiday-promo` and `#holiday-hours`, first blocks in
  `<main>` of `index.html`, `pricing.html` and `contact.html`, plus
  `.holiday-note` in `contact.html#hours` (styles: `.promo`, `.holiday-hours`,
  `.holiday-note` in `site.css`). The small script after them shows any element
  that has `data-from` and `data-until` only between those two times; before,
  after, and with JavaScript off it stays hidden. To reuse, change the text and
  dates in all three pages. The same holiday hours are typed in `build_seo.py`
  (`HOLIDAY_HOURS` for the JSON-LD, and one `llms.txt` line).
- **Images and video:**
  - Real photo: `img/laundromat_img.jpg` (MT's dryers, 640×480) on the
    Self-serve service card and behind the booking band.
  - AI-generated (Higgsfield, Oct 2026), illustrative only: hero washer still
    `hero-washer-{1920,1280,960}.{webp,jpg}`, hero loop video
    `hero-loop-{1280,854}.{mp4,webm}` (8 s, silent, seamless), service card
    photos `svc-{washfold,dryclean,pickup,alterations}`, the How-it-works photo
    `how-folding` (mirrored so the hours card doesn't cover her face), and the
    1200×630 share image `og-cover.jpg`. Never present an AI image as "our shop"
    or "our staff"; alt texts describe the scene only.
  - The hero video only loads after the page, never with reduced motion or Data
    Saver, pauses off-screen, and has a pause button (`js/site.js` §6). The
    still photo is the first paint and the fallback.
  - Icons are inline SVG. The logo is a round badge (denim disc, cream star,
    small brick dot; a lighter denim disc in the footer) drawn inline in the
    header and footer of the three content pages; its colours come from the
    `--logo-*` tokens. The favicon is the same mark as an SVG data URL on all
    five pages with hard-coded, URL-encoded fills (`%233A6496`, `%23F6E7C6`,
    `%23C23A1C`): change it by hand when the tokens change.
- **Repeated on every page:** the header (logo, nav, Call button) and the footer
  (contact details, hours, quick links). Edit all three content pages (and the
  two redirects' `<head>` if titles change) when you change them.

**Prices and terms appear in several places.** When a price or term changes,
update every one, then run the SEO sync (below):
- `pricing.html`: the Wash & Fold / Fold only box, the full dry-cleaning list
  (5 tabs), and the "Effective Jun 01, 2026 · HST" lines.
- `index.html`: the hero summary and checklist, the "Why us" cards, the stats
  band, the service cards, the "How it works" steps, the 3 pricing cards and the
  line under them, the FAQ answers.
- `contact.html`: the intro, the contact card and the booking note.
- `tools/seo/build_seo.py` and `tools/seo/verify_seo.js`. The script reads only
  the hero summary, the FAQ and the dry-cleaning list from the pages; the page
  titles and descriptions, the Wash & Fold / Fold only offers, the delivery
  terms, "from $3.45", the effective date, store and attendant hours, address,
  phone, email and most of `llms.txt` are typed in the script, and
  `verify_seo.js` checks some fixed values. Search both for the old value
  (`grep -n -F '<old>' tools/seo/*.py tools/seo/*.js`), update every hit, then
  re-run. Never hand-edit the generated output (head tags, JSON-LD, sitemap,
  robots, `llms.txt`): the next build overwrites it.

**Hours:** store hours (5 AM – 11 PM daily) appear in the hero chip, "Why us",
the stats band, the FAQ, the contact page, the footer and the JSON-LD (`HOURS`,
the page descriptions and `llms.txt` in `build_seo.py`). The attendant & pickup
hours are in `index.html` (How it works table, booking band, FAQ answer),
`contact.html#hours`, and two places in `build_seo.py` (`ATTENDANT` and the
`llms.txt` lines).

**Reviews:** `index.html#reviews` holds the four real Google reviews (first name
+ last initial, original wording, trimmed only by whole sentences), each
labelled "Google review", plus "Read more reviews on Google". Never mark them up
as schema.org `Review`/`AggregateRating` (Google forbids self-serving markup of
third-party reviews).

**SEO, answer engines and AI search (GEO):**
- Each indexable page has a unique title (≤ 60 chars), description (140–160),
  canonical, Open Graph and Twitter tags, and one H1 with the page's main phrase.
- JSON-LD in each `<head>`: `index.html` has WebSite + DryCleaningOrLaundry
  (address, geo, phone, email, hours, price list) + FAQPage; `pricing.html` and
  `contact.html` have BreadcrumbList + the business. Only store hours are marked
  up as opening hours; attendant hours are text.
- The hero paragraph on `index.html` is an "answer-first" summary written to be
  quoted by AI assistants. Keep it factual and about three sentences.
- `robots.txt` allows all crawlers, AI crawlers included; `sitemap.xml` lists the
  three indexable pages; `llms.txt` is a plain summary for AI crawlers. Each
  sitemap `lastmod` is the page's last commit date (today if it has uncommitted
  edits), so commit page changes before re-running the build when you can.
- **Keep them in sync:** run `python3 tools/seo/build_seo.py` after changing the
  FAQ, any price, any hours, the hero summary or the address. It regenerates
  the head tags, JSON-LD, sitemap and `llms.txt` (from the page text it reads
  plus the facts typed in the script, see "Prices and terms" above) and is safe
  to re-run. `tools/seo/verify_seo.js` checks the result (see
  `tools/seo/README.md`); all 101 checks passing does not prove a fact typed in
  the script was updated.
- When the primary domain changes, edit `SITE` in `tools/seo/build_seo.py` and
  `tools/seo/verify_seo.js` and re-run it (canonical, og:url, JSON-LD
  `url`/`@id`, sitemap, robots, llms.txt all follow). Then update by hand the
  canonical in `about.html` and `service.html` (the script only adds one if it
  is missing) and the `destination` of the host redirects in `vercel.json`.

**Unused leftovers, kept on purpose for now** (ask the site owner before deleting;
the Mid-Autumn images may be reused each year): the old `img/` files
(`SOUTHERN_STAR.png`, `about.jpg`, `banner_free_shipping.jpg`, `carousel-*.jpg`,
`clothes*.png`, `delivery-truck_*.png`, `free_shipping.png`, `hanger_*.png`,
`icon-southernstar*.ico`, `mid_autumn.png`, `trung_thu_banner.png`,
`washing-machine_*.png`). Note `about.jpg`, `carousel-1.jpg` and `carousel-2.jpg`
came with the old HTML Codex template (stock photos, not MT's shop): don't use
them on the new site without restoring that template's credit, and never as
"real photos".

## How to work on it

- **Preview:** `python3 -m http.server 8000` in the repo root, then open
  http://localhost:8000. Check phone width (about 375 px) as well as desktop.
- **Stale-value check:** this must return nothing:
  `grep -n -i -e '1\.65' -e '/lbs' -e 'hieuthuong' -e 'yahoo' -e '3 days' -e 'delivered by thursday' *.html`
- **Before committing:** make sure every opened HTML tag is closed, and if you
  changed prices, FAQ, hours or the summary, run `python3 tools/seo/build_seo.py`.
- **Commits:** small, with clear messages. Push to `main` only when the change is
  ready to go live, since `main` is production. For anything uncertain, push a
  branch, open a PR, and let the site owner check the Vercel preview first. Log
  the branch and PR in the Session log.
- **Never commit** card numbers, passwords, API keys or anyone's personal details.
  The repo is public. Never write MT's legal name, citizenship, home address or
  personal contacts here; domain registrant details come from the site owner at
  purchase time.
- **Don't invent business facts** (prices, hours, claims, reviews). Ask the site
  owner, who checks with MT.

## Design skills (optional helpers)

`.claude/skills/` holds three UI skills copied from
https://github.com/emilkowalski/skills (MIT license; see
`.claude/skills/LICENSE-emilkowalski-skills.txt`). They were copied unchanged
from commit `e8a175d` after a safety review: text only, no scripts.

- `mobile-native`: makes the site feel right on phones (tap highlights, sticky
  hover, input zoom, safe areas, the 100vh bug). Most customers visit on a phone.
- `break-ui`: stress-tests a page with worst-case content (long names, long
  prices, empty states) and reports what breaks.
- `emil-design-eng`: general UI polish and animation judgement.

Claude Code loads them automatically from `.claude/skills/`; Codex can read the
same `SKILL.md` files as guides. They are advice for the agent, not part of the
website, and `.vercelignore` keeps `.claude/` off the live site. The business
facts in this file always win over a design suggestion.

## Status (as of 2026-12-21)

- **Live on `main` since 2026-10-27:** the full rebuild (phone-first, SEO +
  AI-search work, AI photos and a hero video, design C "neighbourhood
  signage" in soft denim blue), merged from `redesign` by fast-forward at the
  site owner's "go live". The old template site is gone from `main` (it is
  still in git history, last commit `1439384`).
- Branches `redesign` (now identical to `main`), `mobile-fixes` (superseded)
  and `preview-cobalt` (obsolete mock-up) can be deleted; ask the site owner
  first. Never merge `mobile-fixes` or `preview-cobalt`.
- Ownership: the repo, the Vercel project and the `.vercel.app` addresses all
  belong to the site owner. The previous maintainer's Vercel project is deleted.

## Open items

1. **Domain (done 2026-11-02, follow-ups).** `southernstarlaundry.com` is the
   primary address; see "Hosting and deployment". Still to do:
   - Google Search Console (steps given to the site owner on 2026-11-03; the
     site side is ready): sign in with the shop Gmail so MT owns it, add a
     **Domain** property `southernstarlaundry.com`, add Google's
     `google-site-verification=…` value at Porkbun as a TXT record with the host
     left blank (keep every other record), Verify, then submit `sitemap.xml`.
     The `.ca` needs no property (it redirects). Then Bing Webmaster Tools:
     sign in and "Import from Google Search Console".
   - the site owner updates the website link on MT's Google Business Profile to
     `https://southernstarlaundry.com`
   - optional: point `southern-star-coin-laundry.vercel.app` straight at the .com in
     the Vercel dashboard (one hop instead of two)
   - MT checks the shop Gmail for the `.ca` (CIRA) registrant-agreement email
2. **Waiting on MT:**
   - self-serve washer and dryer prices (to add a price list)
   - the same-day add-on price
   - whether "Organic Solvents", "Progressive Cleaning System" and "Non-Toxic"
     are true. The new site leaves them out; add them back only with MT's
     confirmation (green claims need proof under Canadian advertising law).
   - the June 2026 price-announcement popup is not in the new site. Ask MT
     whether she wants a price notice back.
   - "Skirt (Pleated) · Beads +$4.24" on the price list: every other beads
     add-on ends in 5 ($4.25). Typo for $4.25? The site keeps $4.24 until MT says.
3. **MT's Google listing:** shorten the business name to just "Southern Star Coin
   Laundry" (Google's rules forbid extra keywords in the name) and list the services
   and categories instead. Saturday Pickup hours on the listing were changed to
   10 AM on 2026-12-21. The listing's special hours match MT's
   notice (Jan 1 was corrected from 11 PM to 5 PM on 2026-12-22).
4. **Domain email (steps given 2026-11-03):** `info@southernstarlaundry.com`
   through Porkbun's free email forwarding (receive only, up to 20 addresses, no
   catch-all) to the shop Gmail; its MX and SPF records are already on the .com
   at Porkbun, so MT or the site owner only creates the forward (Porkbun →
   Domain Management → the .com → Email Forwarding) and sends a test from
   another address (check Spam the first time). Replies still come from the
   Gmail; sending as info@ needs a mailbox (Porkbun $36/yr, Zoho free plan,
   Hostinger). The site keeps `southernstarcoinlaundry@gmail.com` until the site
   owner confirms info@ works and asks to switch. Then change it in
   `index.html`, `pricing.html`, `contact.html` (links, text, footer), `js/site.js`
   (the pickup form's mailto) and the two places in `tools/seo/build_seo.py`,
   re-run the build (JSON-LD, `llms.txt`), and update "Confirmed business facts".
5. **Local SEO and AI search:** claim Yelp, Bing Places and Apple Business Connect
   listings; rename the Facebook page and then link it; keep collecting Google
   reviews. Research (Oct 2026) found .ca vs .com barely matters; the Google
   Business Profile, reviews and directory listings drive local and AI visibility.
   Google Business Profile: categories laundromat + dry cleaner, services, hours,
   photos, website = the canonical URL. Use the identical name, address and phone
   everywhere. Submit `sitemap.xml` to Google Search Console and Bing Webmaster
   Tools once the site is live.
6. **Ads (later):** an ad's final URL must be the primary domain, never one that
   redirects. Target a radius around the shop and use "Presence" location targeting.
7. **Repo visibility:** the repo is public. The site owner could make it private;
   Vercel deploys keep working either way.
8. **Real-phone check of the new site** (emulation can't show these): on an
   iPhone and an Android phone, check buttons and cards return to normal after a
   tap, presses show feedback, the menu opens/closes and scrolls in landscape,
   the reviews row swipes, the Google map on `contact.html` pans with two fingers
   and the Directions button is easy to reach, the notch padding in landscape,
   and that "Send request by email" opens the mail app with the details filled in.
9. **Photos (done, could be better).** AI photos and the hero video are on the
   `redesign` branch (see "Images and video" above). Real photos or a 10-second
   phone video of MT's shop would be more authentic; swap them in when she has
   them (same file names and sizes, or update the markup). Higgsfield source
   jobs (to regenerate or re-download): hero still `3d14ab9c-7151-41de-8590-35345ca1f7fe`,
   hero video `32026bab-223c-4ba7-808e-2285daed1db6`, wash & fold
   `41571db2-ac08-4a7b-8637-9fe4f96fad58`, dry cleaning
   `546361f6-c4ab-4a88-bd48-5cf231ac14a6`, pickup `dcecc032-6081-41a1-a3eb-1361d691bd67`,
   alterations `75bf1b73-fa5f-43d5-8f37-66cee4c114d8`, folding
   `05073782-306b-4bc3-a9b7-fd8b9f9fea18`. The site owner's Higgsfield account
   is on a 3-day Plus trial started Oct 23 that renews at $49/month unless they
   cancel; ask before spending credits. The cloud environment must allow
   `d8j0ntlcm91z4.cloudfront.net` to download Higgsfield files.

10. **Business card (offered 2026-12-21, not started):** address, phone, hours
    and a QR code to the site or the Google Maps listing. A customer who found
    the shop through Google asked for one.

11. **After Jan 14, 2027:** the holiday strips hide themselves; nothing has to be
    done on time. Its markup can be deleted from the three pages later as tidying.

## Session log

Newest entry last. Each entry: date, agent, what changed, where it is (branch, PR,
merged/live), and what is next. Entries from 2026-10-07 to 2026-11-03 are in
`handoff/11 Session log archive.md` (moved unchanged on 2026-12-21 to keep this
file under Codex's 32 KiB limit).

- **2026-12-21, Claude Code.**
  - MT (through the site owner) changed Saturday attendant & pickup hours to
    start at 10 AM, like Sunday: Sat is now 10 AM – 11 PM. Store hours (5 AM –
    11 PM daily) are unchanged.
  - Changed in all 9 places: `index.html` (How it works table, booking band,
    FAQ text, and the FAQPage JSON-LD via the build), `contact.html` (hours
    table, and the business JSON-LD description via the build), `llms.txt` and
    both copies in `tools/seo/build_seo.py`. "Confirmed business facts" updated.
    The build moved the sitemap `lastmod` of `/` and `contact.html` to
    2026-12-21.
  - Verified: no Saturday "9 AM" left anywhere; 101 SEO checks pass;
    stale-value check clean; the Saturday rows fit on one line with no sideways
    scroll at 320, 390 and 1280 px; the live `llms.txt` on the .com showed the
    new hours (fetched through the Vercel connector).
  - Where: `main`, pushed and live.
  - Next: MT checks the Saturday hours on her Google listing (open item 3).
    Still open from 2026-11-03: info@ forward and Search Console (items 1, 4).
- **2026-12-21 (later), Claude Code.**
  - The site owner asked for the whole project, A to Z, in Notion and Obsidian
    so another AI (ChatGPT, Gemini) can continue without a gap.
  - Added `handoff/`: 12 Obsidian-style notes (start here, overview, accounts
    and access, facts, history, design, domains and email, SEO, runbook, open
    items, a prompt for a new AI, and the Session log archive). The same
    content is in the site owner's private Notion page "Southern Star Coin
    Laundry: Website handoff". Added `GEMINI.md` (imports this file), a
    `.gitignore` for Obsidian's `.obsidian/`, and `GEMINI.md` + `handoff/` to
    `.vercelignore`.
  - Four independent reviewers checked the notes (facts against the repo,
    privacy, a cold-start run by a "new AI", claims about other tools); all
    32 findings were fixed. Main ones: Codex reads only the first 32 KiB of
    this file, so the Oct 7 to Nov 2 Session log entries moved unchanged to
    `handoff/11 Session log archive.md` (this file is now under 30 KB, rule
    added to the end checklist); `build_seo.py` reads only the hero summary,
    FAQ and dry-cleaning list, so the notes, this file and
    `tools/seo/README.md` now say which facts are typed in the script.
  - Where: `main`, pushed. No visible site change.
  - Next: unchanged: open items 1 (Search Console), 3 (Google listing), 4
    (info@), 10 (business card, if wanted).
- **2026-12-21 (evening), Claude (Cowork).**
  - The site owner asked for MT's holiday promo on the site, taking itself down
    after Jan 14. Added the self-expiring strip to `index.html` and
    `pricing.html`, then `contact.html` (two ad groups land there); see "Where
    things are in the code". No prices changed.
  - Verified in Chromium: 42 date and time-zone cases (shown Dec 14 to Jan 14,
    hidden before and after), a page left open past the deadline, JavaScript
    off, and no sideways scroll at 320, 390 and 1280 px.
  - Moved the 2026-11-03 entry to the archive (file size rule).
  - Where: `main`, pushed and live.
- **2026-12-22, Claude (Cowork).**
  - MT's closure notice (photo from the site owner): added self-expiring holiday
    hours to the three pages, `contact.html#hours`, the JSON-LD
    (`specialOpeningHoursSpecification`) and `llms.txt`. The Dec 24/25 line goes
    after Dec 25, the rest after Jan 1.
  - Verified: 81 date, time-zone and page cases; a page left open past the
    deadline; 320, 390 and 1280 px; 101 SEO checks pass.
  - Where: `main`, pushed and live.
  - Next: MT may give attendant hours for the four holidays (not on the notice).
