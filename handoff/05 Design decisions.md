---
title: Design decisions
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, design]
---

# Design decisions

Back to [[00 Start here]].

## The current look: design C, "neighbourhood signage", in soft denim

Chosen by the site owner and MT on Oct 26, 2026. Cream paper background, soft
denim blue bands, one brick-red action colour, sunflower-yellow sparks, hard
offset shadows tinted light denim, a faint grain on section backgrounds, and the
washer photo or video full-bleed in the hero under a denim overlay (darker under
the text, a light veil on the right so the washer shows).

Main tokens (in `css/site.css`, section 22's `:root`, around line 1412):

| Token | Value | Used for |
|---|---|---|
| `--bg` | `#F1E8D6` | Cream page background |
| `--card` | `#FBF6EB` | Paper cards, header, browser theme colour |
| `--blue` | `#3A6496` | Soft denim: links, icons, step numbers, logo disc |
| `--band-1/2/3` | `#386092` to `#305583` | Stats, pricing and booking bands, page heroes |
| `--navy` | `#2E527E` | Footer |
| `--cta` | `#C23A1C` | Brick red: the **only** action colour (Call, Send), white label |
| `--amber` | `#FFCD4A` | Sunflower: chips, checks, stat figures |
| `--aqua` | `#F9DC8A` | Pale butter labels and the wavy underline on blue |
| `--ink`, `--text`, `--muted` | `#1D2733`, `#3A4553`, `#5B6573` | Text |

Fonts: **Fraunces** (headings, prices, figures) and **Hanken Grotesk** (text),
self-hosted in `fonts/`, preloaded on every page.

Logo: a round badge (denim disc, cream star, small brick dot) drawn inline in the
header and footer of the three content pages; its colours come from the
`--logo-disc` (= `--blue`), `--logo-star`, `--logo-dot` (= `--cta`) and
`--logo-disc-footer` tokens. The favicon is the same mark as an SVG data URL on
all five pages, with hard-coded colours.

## Recolouring the blue (read before touching colours)

- Edit only section 22's `:root` (around line 1412). The first `:root` near line 34 holds old teal values that section 22 overrides: editing it changes nothing.
- The blue family is more than the table above: `--blue`, `--blue-dark` (pressed and hover, button edge), `--blue-soft`, `--navy`, `--navy-deep`, `--navy-mid`, `--band-1/2/3`, `--hero-shade-1` to `-4`, `--hero-shade-phone-1/2`, `--hero-pause-bg` and `-hover`, `--book-shade-1` to `-3`, `--tint-brand-1/2`, `--logo-disc-footer`, and the shadows and edges written as `rgba(58, 100, 150, ...)` or `rgba(46, 82, 126, ...)` (`--shadow*`, `--edge-brand*`, `--rule-brand`, `--menu-shadow`).
- The favicon fill is URL-encoded (`%233A6496`) in the `<head>` of all five pages: search for `3A6496` without the `#`.
- Then re-check contrast: white text on the bands and over the hero photo and video at least 4.5:1, at 320 to 1440 px wide.

## How we got here (and what not to bring back)

| When | Look | Verdict |
|---|---|---|
| Oct 23 | Teal and aqua with coral buttons | "Looks like a bought template" |
| Oct 24 | A: Warm Paper & Ink (persimmon, charcoal) | Won the judges, then replaced |
| Oct 25 | A with cobalt, then B: linen + cobalt | Picked, then MT: "too blue, too saturated" |
| Oct 26 | Steel `#2F4770` and navy `#15233C` from MT's flyer | "So dark" (also the dark shadows) |
| Oct 26 | **C: neighbourhood signage, soft denim** | **Final** |

So: keep the blue light and calm. No near-black bands, no heavy dark shadows, no
saturated cobalt. A slightly bluer denim (`#34649C`, bands `#326098` to
`#26548C`) was tested in case MT ever calls it greyish.

If anyone asks for a darker blue: the darker steel and navy were rejected as "so
dark". First ask the site owner whether MT means darker or "more blue" (the
tested bluer variant). Change one small step on a branch, send the preview link,
and wait for the site owner and MT to approve before `main`.

## Rules that came from feedback

- **No floating boxes in the hero.** The site owner asked to remove the Google rating, the $1.80/lb badge and the address boxes there. Those facts appear further down the page.
- **Section labels** (small uppercase eyebrows) sit above every section heading.
- **Phone first.** Every `:hover` rule sits inside `@media (hover: hover) and (pointer: fine)` so taps on phones never leave stuck colours; presses use `:active`. No sideways scrolling from 280 px to 1440 px wide.
- **Contrast:** every text pair passed WCAG AA when design C was built (Oct 26, 2026). White hero text measured 6.1:1 or more over the still photo and 5 sampled video frames at 320 to 1440 px.
- **Hero video:** loads only after the page, never with reduced motion or Data Saver, pauses off-screen, has a pause button; the still photo is the first paint and the fallback.
- **Works without JavaScript:** all price tabs show, the form is a plain form, the FAQ uses native `<details>`.
- **AI images are illustrative only;** real photos or a 10-second phone video of MT's shop would be better whenever she has them (same file names and sizes). The old template photos (`about.jpg`, `carousel-*.jpg`) are stock, not the shop.
