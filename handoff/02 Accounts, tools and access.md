---
title: Accounts, tools and access
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff, access]
---

# Accounts, tools and access

Back to [[00 Start here]].

No passwords, tokens, card numbers or login codes are written anywhere in these
notes or in the repo, and none ever should be: the repo is public. If an AI needs
a login, a person signs in or gives the AI access through a proper connector.

## Accounts

| What | Where | Who signs in | Can an AI reach it? |
|---|---|---|---|
| **Website code** | GitHub `github.com/iphaminh/laundry-service-website` (public). Production branch `main`. | Site owner (`iphaminh`) | Yes, through git. Claude Code cloud sessions clone and push it. Codex and Gemini CLI can work on a clone. A chat-only AI can read it through a GitHub import or connector (see below), or you paste files in. |
| **Hosting** | Vercel, team "iphaminh's projects" (Pro, id `team_hiD7sIxXqfuItkb733M7Df9A`), project `sscoinlaundry` (id `prj_eHs2iNMqaPTQRRnhCHc1OpoAdAqy`), framework "Other", root `./` | Site owner | Claude reaches it through the Vercel connector (MCP); it can read domains but cannot edit an existing project domain. Another AI needs the site owner to sign in to the dashboard or set up the Vercel CLI on their own computer. Deploys need no AI access at all: pushing to `main` deploys. |
| **Domains, DNS, email forwarding** | Porkbun, in **MT's own account**, paid with her card | MT (the site owner helps) | No. People only. |
| **Shop email** | `southernstarcoinlaundry@gmail.com` (Gmail) | MT | No. It is the address on the website and the one to use for Google tools. |
| **Google Maps listing** (Google Business Profile) | Google, MT's account | MT | No. People only. |
| **Google Search Console, Bing Webmaster Tools** | Planned with the shop Gmail (steps in [[06 Domains, hosting and email]]). Not confirmed done. | MT / site owner | No. People only. |
| **AI images and video** | Higgsfield, the site owner's account (a 3-day Plus trial from Oct 23, 2026 that renews at $49/month unless cancelled; current state unknown) | Site owner | Claude used it through the Higgsfield connector. Ask the site owner before spending credits. Details in [[09 Open items and next steps]]. |
| **Facebook page** | Facebook | MT | Not linked from the site: it still carries another business's name. |
| **Notion** | Site owner's private Notion, page "Southern Star Coin Laundry: Website handoff" (the same content as these notes) | Site owner | Claude reaches it through the Notion connector. |
| **Obsidian** | These notes: `handoff/` in the repo; copy into a vault | Site owner | Whoever has the files. |

## Tools Claude used (so you know what is possible)

- **Claude Code cloud sessions** (claude.ai/code) with the repo cloned: git, Python 3, Node.js, and a headless Chromium with Playwright for screenshots, layout, contrast and phone-width checks.
- **Vercel connector (MCP):** deployments, domains, certificates, project settings (it turned preview login protection off on Oct 25, 2026), and fetching the live site.
- **Higgsfield connector (MCP):** the AI photos and the hero video (Oct 23, 2026).
- **GitHub:** PR #4 (Oct 2026) and direct pushes.
- **Multi-agent workflows:** for the rebuild, design options with judges, and reviews (including the review of these notes).
- **Skills** in `.claude/skills/`: `mobile-native`, `break-ui`, `emil-design-eng` (plain text guides; other AIs can read the `SKILL.md` files too).
- **Project scripts:** `tools/seo/build_seo.py` and `tools/seo/verify_seo.js` ([[07 SEO and AI search]]).
- **Notion connector:** this handoff.

What the cloud sessions could not do: open Porkbun, Google Search Console, Google
Business Profile or Facebook (no access), or reach some websites, the live .com
included (the session's network proxy blocks them; Vercel's own fetch tool was
used to check the live site instead).

## Starting with another AI

| AI | How it picks up the project |
|---|---|
| **Claude Code** | Reads `CLAUDE.md`, which loads `AGENTS.md`. |
| **OpenAI Codex** (ChatGPT's coding agent) | Reads `AGENTS.md` in the repo by itself, but only the first 32 KiB by default (`project_doc_max_bytes`); larger files are cut off silently. `AGENTS.md` is kept under that limit (older log entries are in [[11 Session log archive]]). Connect Codex to the GitHub repo; it can push branches. |
| **ChatGPT (chat)** | Paste the prompt from [[10 Prompt for a new AI]]. If the ChatGPT GitHub app is installed on GitHub with `iphaminh/laundry-service-website` selected, it can read and search the repo (on some plans only in Deep Research or Agent mode). Otherwise paste `AGENTS.md` too. The GitHub app is read-only: ChatGPT cannot push code or deploy from the chat (use Codex for that). |
| **Gemini CLI** | Reads `GEMINI.md` in the repo, which imports `AGENTS.md` (`@./AGENTS.md`). Run it inside a clone of the repo; `/memory show` lists what was loaded. (Alternative: `{"context": {"fileName": ["AGENTS.md"]}}` in `.gemini/settings.json` makes it read `AGENTS.md` directly; don't list both files while `GEMINI.md` imports `AGENTS.md`, or it loads twice.) |
| **Gemini (chat)** | Paste the prompt from [[10 Prompt for a new AI]]. On a computer you can also attach the repo: Add file, Import code, `https://github.com/iphaminh/laundry-service-website` (public repos need no GitHub login). It is a snapshot, so import again after new pushes. Gemini chat cannot push or deploy. |

## What a change needs

Any change to prices, hours, the FAQ, the hero summary, the address, the phone or
the email must run `python3 tools/seo/build_seo.py`, and should pass
`tools/seo/verify_seo.js`. That needs a clone of the repo with git, Python 3,
Node.js and Playwright with Chromium (`npm install -g playwright && npx playwright
install chromium`). Do such changes with an AI that can run commands in a clone
(Claude Code, Codex, Gemini CLI), or run the commands yourself on a computer that
has these. A chat-only AI (ChatGPT or Gemini in the browser) can only draft the
edits, and editing files directly on github.com skips the script.

Whatever the AI: one AI at a time, read `AGENTS.md` first, and finish by updating
its Status, Open items and Session log.
