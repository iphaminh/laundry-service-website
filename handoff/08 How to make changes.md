---
title: How to make changes
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, runbook]
---

# How to make changes (runbook)

Back to [[00 Start here]].

## Start of a session

1. `git remote -v` shows `https://github.com/iphaminh/laundry-service-website`.
2. `git fetch --all --prune`, then `git checkout main && git pull --ff-only`.
3. `git status` is clean.
4. Look for unfinished work: `git branch -a --no-merged origin/main`, and open pull requests on GitHub.
5. Read the last **Session log** entry in `AGENTS.md`: what was done, where, what is next.

## Making a change

1. **Preview locally:** `python3 -m http.server 8000` in the repo root, open http://localhost:8000. Check at phone width (about 375 px) and on desktop.
2. **Find every copy of what you change.** Facts appear in several places:
   - **Prices and terms:** `pricing.html` (page intro, Wash & Fold box, the 5-tab dry-cleaning list, the "Effective Jun 01, 2026 · HST" lines); `index.html` (hero summary and checklist, Why us, stats band, service cards, How it works, the 3 pricing cards and the line under them, FAQ); `contact.html` (intro, contact card, booking note); **and** `tools/seo/build_seo.py` (page descriptions, `per_lb(...)` twice, `REP`, the `llms.txt` lines) and `tools/seo/verify_seo.js` (expected prices). Ask MT whether the "Effective Jun 01, 2026" date changes too.
   - **Store hours** (5 AM to 11 PM daily): hero chip, Why us, stats band, FAQ, contact page, footer, **and** `tools/seo/build_seo.py` (`HOURS`, page descriptions, the self-serve line, `llms.txt`) and `tools/seo/verify_seo.js`.
   - **Attendant & pickup hours:** `index.html` (How it works table, booking band, FAQ), `contact.html#hours`, and two places in `tools/seo/build_seo.py` (`ATTENDANT` and the `llms.txt` lines).
   - **Header and footer** are repeated on all three content pages: change all three.
   - Search: `grep -rn -F "old value" *.html js tools/seo llms.txt`. The email is written `southernstarcoinlaundry<wbr>@gmail.com` in visible text, so search for `southernstarcoinlaundry` alone.
3. **Run the SEO sync** if prices, FAQ, hours, the address or the hero summary changed: `python3 tools/seo/build_seo.py`. Then the browser checks (see [[07 SEO and AI search]]).
4. **Stale-value check.** This must print nothing:
   `grep -n -i -e '1\.65' -e '/lbs' -e 'hieuthuong' -e 'yahoo' -e '3 days' -e 'delivered by thursday' *.html`
5. Every opened HTML tag is closed.
6. **Commit** small, with a clear message. **Push to `main` only when it is ready to go live.** For anything uncertain, push a short-named branch and give the site owner (and MT) the preview link first.
7. **Log it:** update Status, Open items and the Session log in `AGENTS.md` (date, what changed, branch, live or not, what is next). If you changed a fact, an account or the way to work, update the matching note in `handoff/` too. Keep `AGENTS.md` under 32 KB (`wc -c AGENTS.md`). Commit and push.

## Worked example 1: Saturday hours (Dec 21, 2026, done)

MT wrote (through the site owner): "giờ pickup ngày T7 là 10h luôn", Saturday pickup
hours start at 10 AM too. The change touched 9 places:

- `index.html`: the How it works table, the booking band, the FAQ answer, and (through the sync script) the FAQ JSON-LD.
- `contact.html`: the hours table and (through the script) the business JSON-LD description.
- `llms.txt` (through the script).
- `tools/seo/build_seo.py`: the `ATTENDANT` text and the `llms.txt` line.

Then: the sync script, 101 checks passed, the Saturday rows checked at 320, 390 and
1280 px wide, "Confirmed business facts" in `AGENTS.md` updated, pushed to `main`,
the live `llms.txt` checked through the Vercel connector. Commit `66bd982`.

## Worked example 2: Fold only $1.00 to $1.10 (hypothetical)

1. Page text: `pricing.html` (intro paragraph, Fold only box), `index.html` (service card, How it works, Fold only pricing card, FAQ answer).
2. `tools/seo/build_seo.py`: the pricing-page description, `per_lb('Fold only', '1.00', ...)` (2 places), the `Fold only: $1.00/lb` line of `llms.txt`.
3. `tools/seo/verify_seo.js`: the expected Fold only price `'1.00'` becomes `'1.10'`.
4. `grep -rn -F '1.00' *.html js tools/seo llms.txt` shows no Fold only hit left.
5. Run the build, the 101 checks, the stale-value check, look at 375 px.
6. Update "Confirmed business facts" in `AGENTS.md` and [[03 Business facts]], commit, push a branch for a preview (or `main` once the site owner says go), and log it in `AGENTS.md`.

## Never

- Never commit passwords, API keys, card numbers or anyone's personal details (the repo is public). Never write MT's legal name, home address or personal contacts in the repo.
- Never invent business facts.
- Never spend money, buy anything, or change domains, DNS, billing or ownership without the site owner's OK.
- Never delete the redirects in `vercel.json` or move the nameservers to Vercel.
- Never merge `preview-cobalt`.
- Never mark up reviews as schema.org `Review` or `AggregateRating`.
- Never present an AI image as the real shop or staff, and never use the old HTML Codex images (`about.jpg`, `carousel-1.jpg`, `carousel-2.jpg`) or code without restoring the HTML Codex credit.
- Never leave work uncommitted at the end of a session.
