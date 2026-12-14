# HANDOFF — buDaoVoid portfolio

> **Read this first if you are an AI agent picking up this project.**
> Last updated: 2026-12-14 · Owner: shawnclink · Public identity: **buDaoVoid**

## 0. TL;DR

- **Local project:** `/Users/dongshawn/portfolio`
- **GitHub:** https://github.com/shawnclink/budaovoid (public, branch `main`)
- **Live:** https://budaovoid.is-a.dev (custom domain, Cloudflare Pages active)
- **Fallback:** https://budaovoid.pages.dev
- **Admin:** https://budaovoid.is-a.dev/admin/ (password in `~/portfolio/.dev.vars`, and in Cloudflare Pages secrets)
- **Stack:** Astro 5 static frontend → Cloudflare Pages + Pages Functions + D1. No React/Vue runtime on the client.
- **Content:** 8 work case studies, 8 English essays, 6 redacted Chinese originals, 6 English dramatic editions.
- **Rule 1:** Never commit `.dev.vars` or any key/token.
- **Rule 2:** Keep the author anonymous: no real name, school, city, family, health, body, sleep, or trauma content.
- **Rule 3:** Do not change any article's title, date, or the real timeline.

## 1. Where everything lives

| Thing | Location |
|---|---|
| Project folder | `/Users/dongshawn/portfolio` |
| GitHub repo | `https://github.com/shawnclink/budaovoid` |
| Live site | `https://budaovoid.is-a.dev` |
| Cloudflare Pages project | `budaovoid` |
| Cloudflare account ID | `7bc1295621b6dcca0d1d4258afc3c4f9` |
| D1 database | `budaovoid-db` · id `6644c15a-bf4c-4edf-9dbb-c183511bd794` |
| Local secrets | `/Users/dongshawn/portfolio/.dev.vars` (gitignored) |
| Cloudflare secrets | `ADMIN_PASSWORD`, `SESSION_SECRET`, `IP_SALT` (Pages project `budaovoid`) |
| Wrangler config | `~/Library/Preferences/.wrangler/config/default.toml` (may be expired; run `npx wrangler login`) |
| is-a.dev domain PR | https://github.com/is-a-dev/register/pull/58763 (merged) |
| Local private source profile | `/Users/dongshawn/personal-profile.md` (never publish) |
| Local raw archive source | `/Users/dongshawn/claude personal profile/` (never publish unredacted) |
| Local build transcript | `/Users/dongshawn/.claude/projects/-Users-dongshawn/47661fd7-d828-42e0-8f77-81b41dd71a6e.jsonl` (~17 MB, private, not in repo) |
| Older archive | `/Users/dongshawn/.claude/conversation-archive/` (raw philosophies, Telegram, extracts) |

## 2. Repository map

```
portfolio/
├─ src/
│  ├─ pages/                    routes (home, work, writing, about, now, guestbook, contact, colophon, admin, 404, rss, sitemap)
│  ├─ content/
│  │  ├─ work/                  8 case studies (markdown)
│  │  ├─ writing/               8 English essays (markdown)
│  │  ├─ originals/             6 faithful redacted Chinese originals (markdown)
│  │  └─ stories/               6 English dramatic editions (markdown)
│  ├─ components/               Header, Footer, CaseVisual, WorkRow, WritingRow, Section
│  ├─ layouts/Base.astro        HTML shell, meta/OG, theme boot, reveal, progress
│  ├─ styles/global.css         full design system
│  ├─ data/log.ts, now.ts       dated log + /now content
│  └─ lib/site.ts               site constants, date helpers
├─ functions/api/[[path]].ts    all backend endpoints (Pages Functions)
├─ public/                      _headers (CSP), robots.txt, favicon, og.png/svg
├─ archive/                     repo-only archive; NOT built into the site
│  ├─ raw-dialogues/            literal redacted transcripts
│  ├─ monologues/               Chinese dramatic drafts (source for English translations)
│  ├─ transcripts/              original DeepSeek exports + 文本.txt
│  ├─ telegram/hedwig-*.txt     anarchism/mutual-aid memo
│  ├─ vision/                   project vision document
│  └─ README.md                 archive policy
├─ schema.sql                   D1 schema
├─ wrangler.toml                Pages + D1 binding
├─ scripts/generate-assets.mjs  regenerates og.png + apple-touch-icon.png
├─ scripts/check-monologues.py  old fidelity checker; not part of build
├─ content-drafts/              early drafts, gitignored, NOT authoritative
└─ HANDOFF.md / CLAUDE.md / README.md
```

## 3. Commands

```bash
cd ~/portfolio
npm install
npm run assets                  # regenerate og.png and apple-touch-icon.png
npm run build                   # Astro static build → dist/ (38 pages)
npx wrangler pages dev dist --port 8788   # local full-stack preview (needs .dev.vars)
npm run db:local                # apply schema to local D1
npm run db:remote               # apply schema to production D1 (needs wrangler login)
npx wrangler d1 execute budaovoid-db --remote --command "SELECT COUNT(*) FROM guestbook;"
npx wrangler pages deploy dist --project-name budaovoid --branch main --commit-dirty=true
```

Git:
```bash
git status
git add -A && git commit -m "..." && git push origin main
```
Remote is HTTPS (`https://github.com/shawnclink/budaovoid.git`); SSH push hung once, use HTTPS.

If Wrangler says not authenticated (happened again on 2026-12-14):
```bash
npx wrangler login
```
It opens a browser OAuth page; `npx wrangler whoami` should show the account.

## 4. Content model

Collections are defined in `src/content.config.ts`. All content is markdown with validated frontmatter.

- `work` → 8 case studies, sorted by `order`; `featured: true` drives the home page.
- `writing` → 8 English essays; `original` is a flag/path for the 6 that have a source.
- `originals` → 6 redacted Chinese source texts (faithful 您→你 version). Route: `/writing/<essay-slug>/original/`.
- `stories` → 6 English dramatic editions. Route: `/writing/<essay-slug>/story/`.

### The six linked essays

| Essay slug | English essay title | Date | Chinese original | English story |
|---|---|---|---|---|
| `neither-fate-nor-freedom` | Neither Fate Nor Freedom | 2026-01-30 | `01-宿命论-非或是` | Dramatic edition |
| `eight-questions` | Eight Questions Without Answers | 2025-09-22 | `02-禅意八问-Special-Normal` | Dramatic edition |
| `white-night` | Motion, Cicadas, and the White Night | 2025-09-23 | `03-Motion蝉鸣-白夜行` | Dramatic edition |
| `weak-free-will` | Weak Free Will and the Social Machine | 2025-09-25 | `04-社会性相关-弱自由意志` | Dramatic edition |
| `engineering-a-life` | Engineering a Life: Systems That Survive the Operator | 2026-07-04 | `05-哲学补充-系统工程化人生` | Dramatic edition |
| `mutual-aid` | Mutual Aid Against the Machine | 2026-07-03 | `hedwig-2026-07-03` | Dramatic edition |

Other two essays (no linked original): `rashomon-cognition` (2026-08-15) and `open-sourcing-the-self` (2026-09-05).

### Three reading layers

1. `/writing/<slug>/` — English essay (short argument, the main article).
2. `/writing/<slug>/original/` — faithful redacted Chinese source. Only change from the transcript: 您→你, Telegram headers removed; no sentences added/removed.
3. `/writing/<slug>/story/` — English translation of the Chinese dramatic edition. Literary, not literal; scenes are imagined; title/date/timeline kept.

The large CTA **“Why not read the original?”** links to layer 2. A small line below it, **“Or read the dramatic edition in English ↗”**, links to layer 3. Both are local; no GitHub redirect.

### Archive layers (repo only, not built)

- `archive/raw-dialogues/` — literal redacted transcripts (the authoritative raw text).
- `archive/monologues/` — Chinese dramatic drafts (the source for the English stories). Not shown on the site; the user rejected the Chinese dramatic versions as not good enough.
- `archive/transcripts/`, `telegram/`, `vision/` — additional raw materials.
- `archive/README.md` — archive policy and what was excluded (Telegram inbox, health/family/city, AI extracts).
- `content-drafts/` — early AI drafts, possibly contain invented scenes; do not publish or use as source.

## 5. Editorial / privacy contract

- Public identity: **buDaoVoid**, anonymous. Never publish real name, school, city, family, health, body, sleep, trauma, dissociation, medication, contact details.
- Do not invent events, awards, measurements, publications, quotes, or dates. Symbolic/dramatic scenes must be framed as imagined, not memories.
- Keep titles, dates, and the real timeline intact.
- The 6 English essays were fact-checked and rewritten to remove invented scenes and misattributed AI arguments. Do not reintroduce those.
- Forked tools are **not** the author's work: `agent-reach` (Panniantong), `book-to-skill` (virgiliojr94), `claude-vision-skill` (asuojun). They are credited on `/about/` only.
- AI collaboration is disclosed on `/colophon/` and in essay source notes. Keep that honest.
- The author's private profile (`~/personal-profile.md`) is local-only; never upload it or quote sensitive sections.

## 6. Backend

All endpoints live in `functions/api/[[path]].ts`. D1 schema in `schema.sql`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | `{ok:true, service:"budaovoid-api"}` |
| GET/POST | `/api/views` | Read/increment per-path view count |
| GET/POST | `/api/guestbook` | List published notes / post a note |
| POST | `/api/contact` | Private message |
| GET | `/api/admin/session` | `{authenticated:boolean}` — no 401 noise |
| POST | `/api/admin/login` | Password login, sets `bv_admin` cookie |
| POST | `/api/admin/logout` | Clear cookie |
| GET | `/api/admin/overview` | Stats, guestbook, messages, pages |
| POST/DELETE | `/api/admin/guestbook/:id` | Publish/hide/delete a note |
| POST/DELETE | `/api/admin/messages/:id` | Mark read/delete a message |

Tables: `guestbook`, `messages`, `page_views`, `rate_limits`.

Security:
- Admin session = `exp.hmac(exp, SESSION_SECRET)`, HttpOnly, SameSite=Strict, Secure on HTTPS, 12h.
- Admin mutations require same-origin `Origin` header.
- Rate limits in D1: guestbook 3/10min, contact 3/hour, login 8/15min per IP hash.
- IPs are salted+hashed (`IP_SALT`); raw IPs and user-visible identifiers are never stored.
- Guestbook auto-publishes unless it has >2 links or script/iframe tags → `pending`.
- Payload limit 20 KB; text limits 60/1000/4000; website must be http(s).
- Production data state (2026-12-14): guestbook empty, messages empty, page_views has ~59 test-era views (test noise; clear with `DELETE FROM page_views; DELETE FROM rate_limits;` once Wrangler is logged in).

## 7. Design system

- Warm paper `#f6f3ea`, ink `#191a18`, accent terracotta `#b4462a`; dark mode is a manual toggle (`localStorage.theme`), default light.
- Fonts (self-hosted via Fontsource): **Newsreader** (serif), **Inter** (sans), **JetBrains Mono** (metadata).
- Chinese original pages use `Songti SC` / `Noto Serif SC` stack and `lang="zh-Hans"`.
- Vertical line is the site's mark: truth perpendicular to time. Brand mark is a vertical line crossed by a horizontal tick.
- The large original CTA is 48.8px Newsreader, italic `original` in terracotta, thin rules, large arrow. It was iterated: dark banner → uppercase link → large editorial CTA. Do not turn it back into a block.
- Hover/reveal/progress are minimal; content is never hidden by reveal (transform only).
- CSP in `public/_headers` allows self + inline only. Fonts are bundled.

## 8. Deployment / domain

- Cloudflare Pages project `budaovoid`, production branch `main`. Direct upload.
- `wrangler.toml` binds `DB` → D1 `budaovoid-db`.
- Secrets set with `wrangler pages secret put <KEY> --project-name budaovoid`: `ADMIN_PASSWORD`, `SESSION_SECRET`, `IP_SALT`.
- Custom domain: `budaovoid.is-a.dev` (is-a.dev PR #58763 merged; Cloudflare Pages domain active). is-a.dev JSON: owner `shawnclink`, CNAME `budaovoid.pages.dev`, proxied true.
- **Known caveat:** the is-a.dev Cloudflare zone injects a Cloudflare Web Analytics beacon. The site's CSP blocks it, so it does not run, but the request is still made. This is documented on `/colophon/` and in the case study. If the author buys a domain they control, remove the caveat.
- The repo is public; the is-a.dev owner field exposes GitHub username `shawnclink`. This is deliberate (the blog already uses that handle); legal identity is not published.
- No GitHub Actions deploy workflow. Deploy is manual from this folder.

## 9. Development history (why it looks like this)

1. **Audit:** read `~/personal-profile.md`, `~/claude personal profile/`, `~/blog`, owned project repos, and the live blog (`shawnclink.github.io`). Chose anonymity (buDaoVoid), Cloudflare (China-friendly; Vercel default domain is unreliable), English primary, engineering + selected essays.
2. **Site build:** Astro static, hand-written CSS, warm-paper/terracotta system, Newsreader/Inter/JetBrains Mono. 8 work cases, 8 essays. Content was drafted from local sources and fact-checked; invented scenes and AI-attributed arguments were cut. Essays were rewritten to be grounded.
3. **Backend:** Cloudflare Pages Functions + D1; guestbook, private contact, views, admin; tested locally with `wrangler pages dev`.
4. **GitHub:** public repo `shawnclink/budaovoid`; Dobby key removed from current `server.py` (read `DEEPSEEK_API_KEY` from env; user revoked the exposed key).
5. **Domain:** is-a.dev PR #58763 merged; Cloudflare Pages custom domain active. Found and documented the is-a.dev beacon issue.
6. **Archive:** redacted originals added under `archive/`; then the six monologues were rewritten dramatically (Chinese) for the CTA. The user rejected the Chinese dramatic versions as not good enough.
7. **Final content structure:** faithful redacted originals were extracted from git (`922453e`) into `src/content/originals/` and put on the site; the dramatic Chinese versions stayed in `archive/monologues/` as translation source; six English dramatic editions were created in `src/content/stories/`; the CTA now goes to the local original, with a secondary link to the English dramatic edition.

Key user feedback:
- Anonymous, no health/family/school/city.
- "Tairanhe.com" was a structural reference only; do not copy its visuals.
- CTA must be big, serif, luxury, before the body, not a dark block.
- Chinese dramatic versions: rejected. English versions: allowed. English essays: keep.
- Titles, dates, timeline unchanged across all versions.

## 10. Known issues / unfinished

- Wrangler OAuth on this machine expired by 2026-12-14; run `npx wrangler login` before DB/deploy commands.
- Production `page_views` has ~59 test views; clear when logged in.
- English story translations have minor editor notes (e.g., `eight-questions` asks "the eighth question?" without numbering the eighth cleanly; `weak-free-will` adds some atmospheric lines; `mutual-aid` and others are literary translations, not line-by-line). `white-night` was translated manually. Review before a print edition.
- `scripts/check-monologues.py` was written for the earlier faithful phase; it no longer describes the current dramatic `archive/monologues/` and is not used by the site.
- No automated deploy workflow; no tests beyond manual Playwright scripts (gitignored local scripts).
- `content-drafts/` is stale/ignored; never publish.
- Dobby key was removed from current `server.py` but remains in its git history; the user said it was revoked. Do not add it anywhere.

## 11. First 15 minutes for the next AI

1. Read `HANDOFF.md`, `README.md`, `CLAUDE.md`, and `git log --oneline -12`.
2. `cd ~/portfolio && npm install && npm run build`.
3. If you need backend/deploy: `npx wrangler login`, `npx wrangler whoami`, then `npm run db:remote` only if schema changed.
4. Start local preview: `npx wrangler pages dev dist --port 8788` (needs `.dev.vars`).
5. Check the three layers for one slug: `/writing/neither-fate-nor-freedom/`, `/original/`, `/story/`.
6. Do not edit `.dev.vars` or commit it; do not add personal/health content; do not rename titles/dates.
7. Before any deploy: build, test local, then `npx wrangler pages deploy dist --project-name budaovoid --branch main --commit-dirty=true`; push the same changes to GitHub.
8. If the task is content, edit the markdown in `src/content/*`; if it is design, `src/styles/global.css`; if it is backend, `functions/api/[[path]].ts` + `schema.sql`.

## 12. Do not do

- Do not publish `~/personal-profile.md`, the unredacted `~/claude personal profile/` folder, or this local transcript.
- Do not put `archive/` into `public/` or `src/pages/`.
- Do not call the fork tools the author's own work.
- Do not turn the original CTA back into a dark banner or a tiny uppercase link.
- Do not change the six essay titles, dates, or the timeline to make a scene work.
- Do not invent new biography, quotes, awards, measurements, or "facts" from the dramatic stories.
- Do not delete `archive/raw-dialogues/`; it is the literal provenance for the site originals.
