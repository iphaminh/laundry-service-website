---
title: Session log archive (Oct 7 to Nov 3, 2026)
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, history]
---

# Session log archive (Oct 7 to Nov 3, 2026)

Back to [[00 Start here]]. These are the oldest Session log entries from
`AGENTS.md`, moved here unchanged on 2026-12-21 so that `AGENTS.md` stays under
the 32 KiB that OpenAI Codex reads. Newer entries are at the bottom of
`AGENTS.md`. Statements like "not merged" or "Next:" describe the state at the
time of each entry, not today. For the summary, see [[04 Work history A to Z]].

- **2026-10-07 to 10-09, Claude Code.**
  - Reviewed the site and made 6 commits, merged in PR #4 (on the repo before its
    transfer) and live: prices, delivery, email, links, hours, Alterations and ATM,
    real reviews, SEO tags, cleanup.
  - Helped transfer the repo from `phuocviet` to `iphaminh`, created the Vercel
    project `sscoinlaundry`, and attached `sscoinlaundry.vercel.app` and
    `southern-star-coin-laundry.vercel.app`.
  - Added this file, `CLAUDE.md` and `.vercelignore`, pushed directly to `main`
    (docs only, no visible site change).
  - Next: the domain purchase (open item 1), then MT's answers (item 2).
- **2026-10-23, Claude Code.**
  - Added the `mobile-native`, `break-ui` and `emil-design-eng` skills to
    `.claude/skills/` (from emilkowalski/skills, MIT) and `.claude/` to
    `.vercelignore`. Pushed to `main`; no visible site change.
  - Open question: MT may want a different Gmail address as the main business
    email. The site keeps `southernstarcoinlaundry@gmail.com` until the site
    owner confirms.
  - Next: the email decision, then the domain purchase (open item 1).
- **2026-10-23 (later), Claude Code.**
  - Ran the `mobile-native` skill on all five pages (Playwright, Chromium only, in
    iPhone 13 / Pixel 5 / 320 px profiles) and fixed what it found. No business
    facts changed.
    - `index.html`: the hero stacks to one column below 992 px (it was a fixed
      2-column grid that clipped text at 320 px and pushed the sun off every
      phone); the services banner loops seamlessly on every width; the "What We
      Offer" cards lift on mouse hover only (inline `onmouseover` removed); the
      price popup lost `data-backdrop="static"` and scrolls inside, so "Got it"
      is on screen on short phones; dead `.hover-effect` and marquee JS removed
      (also from `pricing.html`).
    - Pricing rules, both copies: cards no longer force a 300 px column (no
      sideways scroll at 320 px), the price block wraps under long item names,
      and notes, labels and the badge are 12–12.5 px in darker colours (WCAG AA).
    - `css/style.css`: Bootstrap `:hover` rules gated to mouse pointers, focus
      rings only for keyboard focus, and the new "MOBILE-NATIVE FIXES" block.
      `theme-color` meta on every page. `js/main.js`: a passive `touchstart`
      listener (iOS press feedback) and the review carousel slowed to 10 s (off
      under reduced motion).
  - Verified in emulation: no horizontal overflow at 280–1280 px on any page,
    desktop hover unchanged at 1280 px. Real-phone behaviour is open item 8.
  - Where: branch `mobile-fixes`, pushed for a Vercel preview. Not merged and not
    live. Merge it into `main` once the site owner has checked the preview on a
    phone.
  - Next: check the preview on a phone (item 8) and merge `mobile-fixes` into
    `main`; then MT's popup decision (item 2), the email decision, and the domain
    purchase (item 1).
- **2026-10-23 (evening), Claude Code.**
  - The site owner asked for a full rebuild inspired by a Behance laundry landing
    page ("WashNow247", screenshots supplied), with our own facts, a trendier
    colour scheme, photos, and strong SEO / AI-search work.
  - Built from scratch with a multi-agent workflow: core page, secondary pages,
    four reviews (content accuracy, mobile-native, break-ui, design critique;
    46 findings, 41 fixed, 5 skipped with reasons), a colour pass and an SEO pass.
    - Pages: `index.html` (hero with answer-first summary, why us, stats,
      services, about + how pickup works, pricing cards, reviews, pickup request,
      FAQ), `pricing.html` (full list, verbatim from the old site), `contact.html`
      (hours, map, form); `about.html`/`service.html` redirect.
    - Colours: deep teal + aqua with coral Call buttons; every text pair checked
      ≥ WCAG AA by script.
    - SEO/GEO: per-page titles/descriptions/canonicals/OG, JSON-LD (business,
      prices, FAQ, breadcrumbs), `robots.txt`, `sitemap.xml`, `llms.txt`, and the
      sync tools in `tools/seo/` (101 checks pass).
    - Removed the old template code (`lib/`, `scss/`, `css/style*.css`,
      `js/main.js`, the HTML Codex `LICENSE.txt`) and the footer credit, since no
      template code or image is used any more. Unused images kept (see above).
  - Verified in Chromium: no sideways scroll at 280–1280 px on every page and
    tab, no console errors, one H1 per page, JSON-LD valid, no-JS fallbacks work.
  - Where: branch `redesign`, pushed for a Vercel preview. Not merged, not live.
  - Next: the site owner checks the preview (and on a phone, item 8); add photos
    once credits are in (item 9); then merge `redesign` into `main` (it replaces
    `mobile-fixes`). After going live, do item 5.
- **2026-10-23 (night), Claude Code.**
  - Added AI-generated photos and a hero background video (Higgsfield trial,
    24.5 credits): 6 photos at high/2k (gpt_image_2_5) and an 8 s 1080p
    image-to-video loop (kling4_0) with matching first and last frames.
  - `index.html`: hero video with still-photo fallback and pause button; photos
    on 5 of the 6 service cards (Self-serve keeps the real shop photo, ATM keeps
    its icon); new How-it-works photo; hero still preloaded. `css/site.css`:
    hero layers (photo, video, overlay lighter on the right), photo cards,
    pause button. `js/site.js` §6 loads the right size and format (MP4, else
    WebM). Share image is now `img/og-cover.jpg` 1200×630 (SEO sync re-run).
  - Verified in Chromium: video plays, pauses, resumes, stops off-screen, stays
    off with reduced motion and without JS; all images load; no sideways scroll
    at 320–1440 px; white hero text ≥ 7.5:1 over every video frame (desktop) and
    ≥ 9.5:1 (phone); 101 SEO checks pass. Headless Chromium plays the WebM;
    real Safari/Chrome use the MP4.
  - Where: branch `redesign`, pushed for a Vercel preview. Not merged, not live.
  - Next: the site owner reviews the preview (photos, video, phone check, item
    8), then merge `redesign` into `main`. Decide on the Higgsfield trial before
    it renews (~Oct 26).
- **2026-10-24, Claude Code.**
  - The site owner said the teal/turquoise colours looked like a bought template
    and asked for a 2026-trend restyle plus removing the ATM card.
  - Multi-agent workflow: 2 researchers (2026 colour/type trends with sources:
    Pantone Cloud Dancer, Pinterest Palette 2026 persimmon, warm neutrals,
    laundromat brands escaping "bluish white"; template tells), 3 directions
    rendered on the real pages (A Warm Paper & Ink, B Linen & cobalt
    colour-block, C Neighbourhood signage), 2 judges (customer fit, craft) →
    A won 15.7 vs 13.1 vs 8.4, then implementation and an independent review.
  - Result: paper `#F7F3EB` / manila base, ink `#211A16`, one persimmon `#FF5C34`
    action colour (ink label + 2px ink border), butter `#F4CF5D` accent,
    charcoal dark bands; Besley (headings) + Schibsted Grotesk (text),
    self-hosted in `fonts/` (Google Fonts removed); desktop hero shows the
    washer video in a round "porthole"; new porthole star logo and favicon;
    faint paper grain on section backgrounds; template tells removed (glass
    cards, gradients, pastel icon circles, repeated eyebrows, floating rating
    card). ATM service card and footer link removed (ATM stays in the FAQ and
    JSON-LD); services grid is 2 wide + 3 on desktop.
  - Verified: 0 contrast failures on all text (white hero text ≥ 6.8:1 over
    every video frame on phones, ≥ 9.75:1 on desktop), no sideways scroll
    280–1440 px, 0 tap targets under 44 px, every :hover gated, no-JS and
    reduced-motion OK, 101 SEO checks pass.
  - Where: branch `redesign`, pushed for a Vercel preview. Not merged, not live.
  - Next: the site owner reviews the preview on a phone (item 8); then merge
    `redesign` into `main`. Higgsfield trial renews ~Oct 26 unless cancelled.
- **2026-10-25, Claude Code.**
  - The site owner asked to see direction B (linen + cobalt) as a clickable site.
    Pushed throwaway branch `preview-cobalt` (b6a78ee): commit 0577612 plus B's
    mock-up stylesheet `css/direction-b.css` and its fonts. Vercel preview only;
    not merged, not live. `redesign` (direction A) is unchanged.
  - Next: the site owner picks A or B. If B, implement it properly on `redesign`
    (the mock-up hides the ATM card with CSS and was never reviewed), then delete
    `preview-cobalt`. If A, delete `preview-cobalt` and merge `redesign`.
- **2026-10-25 (later), Claude Code.**
  - The site owner chose to keep design A but asked for "the black changed to
    the 2nd design's blue", with the video framing kept zoomed out like design A.
  - `css/site.css`: dark surfaces are now cobalt (`--cobalt #2330B0` hero,
    booking band, call bands, header logo disc; `--cobalt-deep #1E2899` footer).
    `#2330B0` is a touch darker than design B's `#2A38C8` so the persimmon Call
    button keeps ≥ 3:1 against it. Ink is design B's blue-black `#14162B`, text
    `#3A3C52`, muted `#55576C`. Phone hero and booking band tint the video/photo
    with a cobalt multiply blend (plus a 40% cobalt veil on the booking band) so
    text never drops below its contrast on flat cobalt. Logo and favicon
    recoloured on all 5 pages. Porthole crop verified pixel-identical to design A.
  - Verified: every text pair ≥ AA (white hero text over every video frame ≥
    5.9:1), no sideways scroll 320–1440 px, no console errors, every :hover
    gated, 101 SEO checks pass.
  - Where: branch `redesign`, pushed for a Vercel preview. Not merged, not live.
    `preview-cobalt` (design B) is now obsolete and can be deleted.
  - Next: the site owner reviews the preview; then merge `redesign` into `main`.
- **2026-10-25 (night), Claude Code.**
  - The site owner clarified: keep design B (the `preview-cobalt` preview,
    linen + cobalt, Bricolage Grotesque, sun-yellow buttons, "4.2 on Google"
    sticker) but frame the hero video zoomed out like design A, so the whole
    washer door shows instead of a close-up of the drum.
  - Rebuilt `redesign` from design B: pages, `css/site.css` and B's fonts
    from `preview-cobalt`; design A's fonts and `img/grain.webp` removed.
    B's mock-up stylesheet `css/direction-b.css` is now the final part of
    `css/site.css` (see "Styles"). Made it production-ready without changing
    the look: ATM card, footer ATM link, the hidden hero cards and the
    repeated section labels are removed from the HTML (not hidden with CSS);
    Google Fonts replaced by preloaded self-hosted fonts; logo and favicon
    redrawn as B's porthole mark on all 5 pages; theme-color `#F3EEE4` (also
    in `tools/seo/build_seo.py`); `tools/seo/verify_seo.js` checks B's fonts.
    The ATM stays in the FAQ and the JSON-LD.
  - Hero: on tablets and desktop the porthole element now holds the photo and
    video with design A's crop (photo `116.3%` tall at `90.9% 7.2%`; video
    `205.6%` × `116.3%` at `-96%`, `-1.2%`); tablets load
    `hero-washer-1280`. Phones are unchanged (they already matched A).
  - Verified in Chromium: every page at 1440/1280/820/390/320 px is
    pixel-identical to the B preview except the porthole; the video in the
    porthole matches design A's framing; 101 SEO checks pass; no sideways
    scroll 280–1440 px; no text below WCAG AA; every `:hover` gated; tags
    balanced; still photo shows with JavaScript off.
  - Where: branch `redesign`, pushed for a Vercel preview. Not merged, not
    live. `preview-cobalt` can be deleted.
  - Next: the site owner reviews the preview (and on a phone, item 8); then
    merge `redesign` into `main` when they say go live. Optional tidy-up: fold
    the "Direction B" part of `css/site.css` into sections 1–21 (check it
    stays pixel-identical).
- **2026-10-25 (late night), Claude Code.**
  - MT couldn't open the preview link: branch previews require a Vercel login.
    Made a 23-hour share link for the `redesign` preview (deployment
    `dpl_GAXC2am9bnEZpjGujH287LMvS8rm`, commit af4ebbb) and gave it to the site
    owner (not written here: the repo is public). Documented how under
    "Hosting and deployment". No site change.
  - Where: branch `redesign`, docs only. Not merged, not live.
  - The share link didn't work for MT either (still asked to sign in). The
    project had Vercel Authentication on for "all deployments except custom
    domains". With the site owner's OK, turned it off (`ssoProtection: null`),
    so previews open for anyone with the link. Gave the site owner the fixed
    branch address `sscoinlaundry-git-redesign-iphaminhs-projects.vercel.app`
    (always the latest `redesign` push). Could not test it from the cloud
    container (its proxy blocks vercel.app); the site owner checks in a private
    window.
  - Next: same as the previous entry.
- **2026-10-26, Claude Code.**
  - MT said the blue was too strong ("too blue, too saturated") and sent a
    flyer (Onward Commercial Laundry's 2026 Investor Seminar) with the blues
    she likes: calm steel and deep navy, hue ~215-224, much less saturated.
  - Multi-agent workflow: 3 palettes rendered on the real pages (steel denim,
    deep navy, flyer-style gradient), 2 judges (MT's view, designer's view):
    steel 66.5, flyer gradient 62.5, navy 60; then the winner was refined
    with the judges' tweaks.
  - `css/site.css` section 22 tokens: `--blue #2F4770` (was cobalt
    `#2A38C8`), `--blue-dark #24395B`, `--blue-soft #E1EAEF`, `--aqua
    #D3E2EA`, `--navy #15233C`, `--navy-deep #0E1A2E`, `--navy-mid #1A2B48`,
    `--ink #141B2C`, `--text #384152`, `--muted #565F72`; ink hairlines
    `rgba(20, 27, 44, a)`; booking band print in the new navies; field
    border `#878E9C`; secondary white text on steel 90% (keeps ~7:1 on the
    grain); white focus rings on the page heroes, store-hours card and stats
    band. Logo disc and favicon `#2F4770` on all 5 pages. Flat colours only:
    the flyer's gradient was judged a step back to a template look.
  - Verified in Chromium: 0 contrast failures (white on steel 9.3:1, 8.2 on
    the grain's light specks; yellow on steel 6.0:1); the build matches the
    approved mock-up pixel for pixel; no sideways scroll 280-1440 px; 101 SEO
    checks pass; stale-value check clean.
  - Where: branch `redesign`, pushed; preview at
    `sscoinlaundry-git-redesign-iphaminhs-projects.vercel.app`. Not merged,
    not live.
  - Next: MT and the site owner review the new blue on a phone (item 8);
    then merge `redesign` into `main` when they say go live.
- **2026-10-26 (later), Claude Code.**
  - MT and the site owner found the steel version "so dark" (they also
    blamed the dark button and band shadows), asked for a lighter blue, and
    picked design C ("neighbourhood signage", the third mock-up from Oct 24)
    with "the same effect" but blue instead of green, and without the three
    floating hero boxes (Google rating, $1.80/lb, address).
  - Multi-agent workflow, part 1 (port, commit e2fe709): design C's mock-up
    stylesheet ported into `css/site.css` section 22, replacing design B's
    layer and its porthole hero; every colour made a token (checked with a
    recolour test); C's fixed full-page grain overlay replaced by grain on
    section backgrounds; hero floating cards removed from `index.html`;
    section labels restored above Why us, Services and FAQ; logo rebuilt as
    disc + star + brick dot; Fraunces added and Bricolage removed (fonts and
    licences); theme-color `#FBF6EB` (also in `tools/seo/build_seo.py`);
    `tools/seo/verify_seo.js` checks Fraunces + Hanken.
  - Part 2 (a container restart lost the first run; restarted from the
    port): 3 lighter blues for C (clear mid blue, soft denim, sky + harbour),
    2 judges (MT's view, designer's view): denim 66, clear 59.5, sky 58.5;
    the winner refined with the judges' tweaks: lighter right side of the
    hero overlay, 86% white small notes, gold rating stars on paper, a
    lighter footer logo disc. Mustard became sunflower `#FFCD4A` because
    mustard can't reach the contrast floor on a lighter blue.
  - Verified in Chromium: the repo build matches the approved mock-up pixel
    for pixel at 1440 and 390 on all 3 pages; 0 contrast failures; white
    hero lead >= 6.1:1 over the still photo and 5 video frames at 320-1440 px
    (kicker >= 4.6, notes >= 5.4); no sideways scroll 280-1440 px; every
    :hover gated; tags balanced; 101 SEO checks pass; stale-value check
    clean.
  - Where: branch `redesign`, pushed; preview at
    `sscoinlaundry-git-redesign-iphaminhs-projects.vercel.app`. Not merged,
    not live.
  - Next: MT and the site owner review the denim on a phone (item 8). If
    they call it greyish, a slightly bluer variant was tested (brand
    `#34649C`, bands `#326098` → `#26548C`); if still dark, the kicker can go
    pale butter and the hero overlay drop to .88. Then merge `redesign` into
    `main` when they say go live.
- **2026-10-27, Claude Code.**
  - The site owner asked for before/after pictures of the old live site
    against the new design, then said "go live". Merged `redesign` into
    `main` by fast-forward (48bbb31 plus this log entry), so every push to
    `main` deployed the new site to production
    (https://sscoinlaundry.vercel.app).
  - Domains: `southernstarlaundry.com` and `southernstarlaundry.ca` are both
    available. Vercel quotes for 3 years: .com $33.75, .ca $50.97 (USD, before
    tax, auto-renew on, non-refundable). The site owner chose Vercel for both
    for 3 years, but nothing is bought yet: the registrant (a real person; for
    .ca a Canadian citizen, permanent resident or corporation, postal code
    with a space) must come from MT through the site owner, and a fresh quote
    (valid 5 minutes) plus "confirm" is needed. Never write those details
    here: the repo is public.
  - Next: (1) check the live site on a phone (item 8); (2) buy the domains
    when the registrant details arrive, then add both to the Vercel project
    with `.com` primary and 308 redirects from `.ca`, `www`,
    `sscoinlaundry.vercel.app` and `southern-star-coin-laundry.vercel.app`,
    change `SITE` in `tools/seo/build_seo.py`, re-run it, submit
    `sitemap.xml` (open item 1); (3) item 5 (Google listing, directories).
- **2026-10-27 (later), Claude Code.**
  - The site owner said MT wants to pay for the domains with her own card, so
    the plan moved from "buy on Vercel" to "MT buys at her own registrar, then
    points the nameservers at Vercel". Nothing bought; no card or personal
    details were given to the agent. Open item 1 updated.
  - Next: when MT has bought `southernstarlaundry.com` and `.ca` and set the
    nameservers to `ns1.vercel-dns.com` / `ns2.vercel-dns.com`, add both to the
    Vercel project, make `.com` primary, set up the 308 redirects, update
    `SITE` in `tools/seo/build_seo.py` and re-run it (open item 1).
- **2026-11-02, Claude Code.**
  - MT bought `southernstarlaundry.com` and `.ca` at Porkbun (her account, her
    card, 5 years, auto-renew on). Added both to the Vercel project: the .com
    as the production domain, `www.southernstarlaundry.com`,
    `southernstarlaundry.ca` and `www.southernstarlaundry.ca` as 308 redirects
    to it.
  - Vercel nameservers didn't work: Vercel never created a DNS zone for the
    externally registered domains (`zone: false`, `create_record` →
    `invalid_zone`). Switched to Porkbun DNS instead (the site owner did it):
    A `216.150.1.1` / `216.150.16.1` and `www` CNAME `cname.vercel-dns.com`.
    Vercel then verified all four names and issued certificates.
  - Published the address switch on `main` (commit 4a60d0f plus this log):
    `SITE` in `tools/seo/build_seo.py` and `verify_seo.js` is now
    `https://southernstarlaundry.com/`, the SEO build re-run (canonicals,
    og:url, JSON-LD, sitemap, robots, llms.txt), the redirect pages'
    canonicals updated, and a new `vercel.json` 308-redirects
    `sscoinlaundry.vercel.app`, `sscoinlaundry-theta.vercel.app` and
    `southern-star-coin-laundry.vercel.app` to the .com (host rules). 101 SEO
    checks pass; stale-value check clean.
  - Next: open item 1's follow-ups (Search Console, Google listing link,
    optional one-hop redirect), item 4 (info@ forwarding), item 8 (phone
    check).
- **2026-11-03, Claude Code.**
  - The site owner confirmed the `.ca` redirects to the .com and asked for the
    info@ email and everything needed before Google Search Console.
  - Sitemap `lastmod` was hard-coded to 2026-10-23. `tools/seo/build_seo.py`
    now takes each page's last commit date from git (today if it has
    uncommitted edits); the sitemap now says 2026-11-02. Build re-run
    (idempotent), 101 SEO checks pass, stale-value check clean. Checked the live
    `robots.txt` (allows all, points at the .com sitemap, served over HTTPS
    with HSTS). Every page name of the old site (`about`, `service`, `pricing`,
    `contact`, `index`) still exists, so no old URL 404s.
  - Gave the site owner the Porkbun email-forward steps and the Search Console /
    Bing / Google Business Profile steps (open items 1 and 4). Nothing on
    Porkbun or Google was changed by the agent (no access).
  - Where: `main`, pushed and live (sitemap change only, no visible change).
  - Next: when the site owner says info@ works, switch the site's email (open
    item 4); after Search Console verifies, check the sitemap shows "Success"
    and nothing in Pages is unexpectedly "not indexed"; then item 5.
