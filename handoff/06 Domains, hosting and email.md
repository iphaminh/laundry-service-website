---
title: Domains, hosting and email
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, domains]
---

# Domains, hosting and email

Back to [[00 Start here]]. Ask the site owner before changing anything here: it
can take the site or the email offline.

## Addresses

| Address | What happens |
|---|---|
| **https://southernstarlaundry.com** | The real site (primary since Nov 2, 2026). |
| `www.southernstarlaundry.com`, `southernstarlaundry.ca`, `www.southernstarlaundry.ca` | Permanent (308) redirect to the .com (project-domain redirects in Vercel). |
| `sscoinlaundry.vercel.app`, `sscoinlaundry-theta.vercel.app` | 308 redirect to the .com through host rules in `vercel.json`. |
| `southern-star-coin-laundry.vercel.app` | Redirects to `sscoinlaundry.vercel.app`, then to the .com (two hops). `vercel.json` also has a host rule for it, which that project-domain redirect pre-empts today. The site owner can point it straight at the .com in Vercel, Project, Settings, Domains. |
| `sscoinlaundry-git-<branch>-iphaminhs-projects.vercel.app` | The preview of a branch's latest push. Public (login protection is off since Oct 25, 2026, at the site owner's request; do not turn it back on without asking). Holds for short branch names (lowercase letters, digits, hyphens); a slash becomes a hyphen and long names get shortened, so copy the exact link from the Vercel check on the GitHub commit when in doubt. |

All three host rules in `vercel.json` must stay: old links and the old Google
listing use those addresses.

## Domains and DNS

- Both domains were bought by MT at **Porkbun**, in her own account, with her own card, for 5 years (to Nov 2031), auto-renew on.
- **DNS is at Porkbun** (Porkbun nameservers). The .com and the .ca each have their own records:
  - apex `A` records `216.150.1.1` and `216.150.16.1`
  - `www` `CNAME` `cname.vercel-dns.com`
- On the .com, Porkbun's 2 `MX` records and the `SPF` `TXT` record (for free email forwarding) and 2 old `_acme-challenge` `TXT` records stay.
- **Do not move the nameservers to Vercel.** That was tried first: Vercel never created a DNS zone for these externally bought domains (`invalid_zone`).
- MT should accept the `.ca` registrant agreement email (from CIRA) in the shop Gmail, if not done yet.

## If an address stops working (for example the .ca)

1. From a normal connection: `curl -sI https://southernstarlaundry.ca` and `curl -sI https://www.southernstarlaundry.ca` should answer `308` with `location: https://southernstarlaundry.com/`. Check the .com too (it should answer `200`).
2. DNS: `dig +short southernstarlaundry.ca A` must give `216.150.1.1` and `216.150.16.1`; `dig +short www.southernstarlaundry.ca CNAME` must give `cname.vercel-dns.com.`; `dig +short NS southernstarlaundry.ca` must show Porkbun's nameservers.
3. Registration: `whois southernstarlaundry.ca` (status and expiry), and ask whether MT accepted the CIRA registrant-agreement email. MT or the site owner checks the domain in Porkbun.
4. Vercel: Project `sscoinlaundry`, Settings, Domains must show the .ca and www.ca as valid and redirecting to `southernstarlaundry.com`. Only the site owner changes this (Claude's Vercel connector can read it but cannot edit an existing project domain).

Do NOT: move the nameservers to Vercel; delete or edit the MX, SPF or
`_acme-challenge` records; remove and re-add a domain in Vercel; create another
Vercel project; touch `vercel.json`'s host rules; change DNS yourself. Report what
you found and give the site owner the exact record to fix.

## Hosting (Vercel)

- Team "iphaminh's projects" (Pro), project `sscoinlaundry`, framework "Other", root `./`. Do **not** create another Vercel project for this repo.
- Push to `main` deploys to production automatically. Every other branch gets a preview.
- `.vercelignore` keeps `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.claude/`, `tools/` and `handoff/` off the live site.

## Email: info@southernstarlaundry.com (planned)

Plan given to the site owner on Nov 3, 2026. **Not confirmed done.**

1. In MT's Porkbun account: Domain Management, `southernstarlaundry.com`, Email Forwarding. Create a forward `info` to `southernstarcoinlaundry@gmail.com`. Keep the existing MX and SPF records.
2. Test from another address; check Spam the first time.
3. It is receive-only: replies still come from the Gmail. Sending as info@ needs a mailbox (Porkbun about $36/yr, Zoho's free plan, or Hostinger).
4. When it works and the site owner asks, switch the website's email to info@. Search for `southernstarcoinlaundry`, not the full address: the visible text is written `southernstarcoinlaundry<wbr>@gmail.com` (6 places), so a search for the whole address misses it. Search `index.html`, `pricing.html`, `contact.html`, `js/site.js` and `tools/seo/build_seo.py`. That covers every `mailto:` link, the visible address in the contact card and the footers, the pickup form's `action="mailto:..."` and its `#pickup-mailto` fallback link (on `index.html` and `contact.html`), `EMAIL` in `js/site.js`, and the two lines in `build_seo.py`. Re-run the build and the checks, confirm `grep -rn southernstarcoinlaundry *.html js tools llms.txt` prints nothing, and test the form on a phone. Then update the email in `AGENTS.md` ("Confirmed business facts") and in notes 02, 03 and 06.

## Google Search Console, Bing, Google listing (planned)

Steps given on Nov 3, 2026. **Not confirmed done.** The site side is ready.

1. Sign in to Google Search Console with the shop Gmail so MT owns it. Add a **Domain** property `southernstarlaundry.com`.
2. Copy Google's `google-site-verification=...` value. At Porkbun, add a `TXT` record with the host left blank and that value. Change nothing else. Click Verify (it can take 15 to 30 minutes).
3. Submit `sitemap.xml`. Optionally inspect `https://southernstarlaundry.com/` and request indexing.
4. Bing Webmaster Tools: sign in and "Import from Google Search Console".
5. On MT's Google Business Profile: website = `https://southernstarlaundry.com`; name = just "Southern Star Coin Laundry". If the listing shows Saturday attendant/pickup hours (for example under "More hours") starting at 9 AM, change them to 10 AM. Leave the main opening hours as they are: 5 AM to 11 PM every day.
