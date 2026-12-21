---
title: Start here (website handoff)
project: Southern Star Coin Laundry website
updated: 2026-12-21
tags: [southern-star, website, handoff]
---

# Southern Star Coin Laundry website: start here

> **Tóm tắt (tiếng Việt).** Đây là bộ ghi chú bàn giao cho website của tiệm giặt
> Southern Star Coin Laundry (của Mợ, North York, Toronto). Website đang chạy ở
> https://southernstarlaundry.com. Mã nguồn nằm trên GitHub
> (`iphaminh/laundry-service-website`), tự lên mạng qua Vercel mỗi khi đẩy code
> lên nhánh `main`. Bất kỳ AI nào (Claude, ChatGPT, Gemini) muốn làm tiếp thì đọc
> file `AGENTS.md` trong repo trước, rồi đọc các ghi chú dưới đây. Muốn mở một AI
> mới, copy đoạn trong [[10 Prompt for a new AI]] rồi dán vào.

This folder is a snapshot of everything done on the website from the start until
**21 Dec 2026**, written so that any AI assistant (Claude, ChatGPT/Codex, Gemini)
or person can continue without losing context.

**The live source of truth is `AGENTS.md` in the repo.** Read it first, then
these notes for background. Its Status, Open items and Session log are updated at
the end of every work session; these notes are a snapshot of 21 Dec 2026. If the
two disagree, `AGENTS.md` wins.

## The project in five lines

- **Site:** https://southernstarlaundry.com (a laundromat and dry cleaner in North York, Toronto).
- **Code:** GitHub `iphaminh/laundry-service-website` (public). Plain HTML, one CSS file, one JS file. No framework, no build step, no backend.
- **Hosting:** Vercel project `sscoinlaundry`. Every push to `main` goes live in about a minute; other branches get a preview link.
- **Domains:** `southernstarlaundry.com` (main) and `.ca`, bought by MT at Porkbun; DNS is at Porkbun.
- **Rule number one:** business facts (prices, hours, services) come only from MT, the shop owner. Never invent them.

## Notes in this folder

1. [[01 Project overview]]: what the site is, who is who, how the files fit together.
2. [[02 Accounts, tools and access]]: every account and tool, who logs in, and what an AI can and cannot reach.
3. [[03 Business facts]]: the confirmed facts (prices, hours, services).
4. [[04 Work history A to Z]]: everything that happened, in order, from Aug 2024 to today.
5. [[05 Design decisions]]: why the site looks the way it does (and what was rejected).
6. [[06 Domains, hosting and email]]: domains, DNS, redirects, the info@ email plan.
7. [[07 SEO and AI search]]: how Google and AI assistants are fed, and the sync script.
8. [[08 How to make changes]]: step-by-step runbook with a worked example.
9. [[09 Open items and next steps]]: what is waiting, and on whom.
10. [[10 Prompt for a new AI]]: a copy-paste prompt to start ChatGPT, Gemini or another AI.
11. [[11 Session log archive]]: the detailed log of Oct 7 to Nov 2, 2026 (newer entries are in `AGENTS.md`).

## Where these notes live

- In the repo, folder `handoff/` (kept off the live website by `.vercelignore`).
- In the site owner's Notion, page "Southern Star Coin Laundry: Website handoff".
- In Obsidian: copy the `handoff/` folder into your vault, or open a copy of it as a vault. (Opening the repo's own `handoff/` folder also works; the repo's `.gitignore` keeps Obsidian's `.obsidian/` settings folder out of git.)
