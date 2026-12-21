---
title: Open items and next steps
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, todo]
---

# Open items and next steps (as of Dec 21, 2026)

Back to [[00 Start here]]. The live list is "Open items" in `AGENTS.md`.

## People to do (no AI access)

- [ ] **Google Search Console:** verify `southernstarlaundry.com` with a TXT record at Porkbun, submit `sitemap.xml` (steps in [[06 Domains, hosting and email]]). Then Bing Webmaster Tools, "Import from Google Search Console".
- [ ] **Google listing:** website = `https://southernstarlaundry.com`; name = just "Southern Star Coin Laundry" (no extra keywords); categories laundromat + dry cleaner; services; photos. If it shows Saturday attendant/pickup hours from 9 AM (for example under "More hours"), change them to 10 AM; leave the main opening hours at 5 AM to 11 PM every day.
- [ ] **info@ email:** create the Porkbun forward to the shop Gmail and test it. Then tell the AI to switch the website's email.
- [ ] **.ca agreement:** MT accepts the CIRA registrant-agreement email in the shop Gmail.
- [ ] **Optional:** point `southern-star-coin-laundry.vercel.app` straight at the .com in Vercel (one hop instead of two).
- [ ] **Real-phone check** on an iPhone and an Android phone: buttons return to normal after a tap, the menu opens and scrolls in landscape, the reviews row swipes, the map pans with two fingers, "Send request by email" opens the mail app filled in.
- [ ] **Higgsfield:** check whether the Plus trial (started Oct 23, 2026, renews at $49/month) was cancelled, if it is not wanted.
- [ ] Old branches `redesign`, `mobile-fixes`, `preview-cobalt` can be deleted (site owner's OK).

## Waiting on MT's answers

- [ ] Self-serve washer and dryer prices (to add a price list).
- [ ] The same-day add-on price.
- [ ] Are "Organic Solvents", "Progressive Cleaning System", "Non-Toxic" true? (Left out until confirmed.)
- [ ] Price notice popup: does she want one again?
- [ ] "Skirt (Pleated) · Beads +$4.24": typo for $4.25?
- [ ] Real photos or a short phone video of the shop, to replace the AI images.

## Ideas offered, not started

- **Business card** with the address, phone, hours and a QR code to the website or Google Maps (a customer asked for one on Dec 21, 2026).
- Free listings: Bing Places, Apple Business Connect, Yelp. Rename the Facebook page, then link it.
- Ads later (final URL = the .com; radius targeting, "Presence").
- Make the repo private (optional; Vercel deploys keep working).

## For the AI after the next change

- When info@ works: switch the site email (places listed in [[06 Domains, hosting and email]]).
- After Search Console verifies: check the sitemap shows "Success" and nothing in Pages is unexpectedly "not indexed".

## Higgsfield source jobs (to regenerate or re-download the AI media)

Only usable with the site owner's Higgsfield account (Claude through the
Higgsfield connector, or the site owner in the Higgsfield web app). **Ask the
site owner before spending any credits**, and first check whether the Plus trial
is still active. A Claude Code cloud session must allow the host
`d8j0ntlcm91z4.cloudfront.net` to download Higgsfield files.

Recipe used on Oct 23, 2026: photos with `gpt_image_2_5` at high/2k; the hero
video as an 8-second, 1080p, silent image-to-video loop (`kling4_0`) with the
same first and last frame so it loops without a jump. Deliver
`img/hero-loop-1280.{mp4,webm}` and `img/hero-loop-854.{mp4,webm}` (MP4 = H.264,
WebM = VP9, no sound; `js/site.js` picks the format), and
`img/hero-washer-{1920,1280,960}.{webp,jpg}` if the still changes. Keep the same
names and sizes, or update the markup. Afterwards, white hero text must stay at
WCAG AA over the video at 320 to 1440 px.

Job ids: hero still `3d14ab9c-7151-41de-8590-35345ca1f7fe`, hero video
`32026bab-223c-4ba7-808e-2285daed1db6`, wash & fold
`41571db2-ac08-4a7b-8637-9fe4f96fad58`, dry cleaning
`546361f6-c4ab-4a88-bd48-5cf231ac14a6`, pickup
`dcecc032-6081-41a1-a3eb-1361d691bd67`, alterations
`75bf1b73-fa5f-43d5-8f37-66cee4c114d8`, folding
`05073782-306b-4bc3-a9b7-fd8b9f9fea18`.
