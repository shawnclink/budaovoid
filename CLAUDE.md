# CLAUDE.md — buDaoVoid portfolio

**Read `HANDOFF.md` before changing anything.** It is the complete project handoff: paths, Cloudflare/D1 IDs, content model, design rules, history, known issues, and the next-AI checklist.

Quick facts:
- Local: `/Users/dongshawn/portfolio`
- GitHub: `https://github.com/shawnclink/budaovoid` (public, `main`)
- Live: `https://budaovoid.is-a.dev` · fallback `https://budaovoid.pages.dev`
- Admin: `/admin/`; password lives in `.dev.vars` and Cloudflare Pages secrets. Never commit `.dev.vars`.
- Stack: Astro 5 static + Cloudflare Pages Functions + D1 (`budaovoid-db`).

Non-negotiables:
- Keep the author anonymous: **buDaoVoid**. No real name, school, city, family, health, body, sleep, trauma.
- Never change essay titles, dates, or the real timeline.
- Three layers per linked essay: English essay `/writing/<slug>/` → Chinese redacted original `/original/` → English dramatic edition `/story/`.
- `archive/` is repo-only and never built. `content-drafts/` is stale and ignored.
- `agent-reach`, `book-to-skill`, `claude-vision-skill` are forks — credit, don't claim.
- No invented facts, awards, quotes, measurements, or fake memories; symbolic scenes must be framed as imagined.
- CTA "Why not read the original?" is a large serif editorial link (48.8px), not a dark banner. Keep it.
- Before deploy: `npm run build`; deploy with `npx wrangler pages deploy dist --project-name budaovoid --branch main --commit-dirty=true`. Push to GitHub too.
- Wrangler login may be expired; run `npx wrangler login`. Do not commit secrets or the private transcript.
