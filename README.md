# SkillVerse AI (first release)

Next.js 16 + TypeScript + Tailwind + libSQL (Turso, or a local SQLite file for development). Bring-your-own-key AI skills platform.

## Deploy on Netlify
1. Create a free database at https://turso.tech, then get its URL and a token:
   `turso db create skillverse`, `turso db show skillverse --url`, `turso db tokens create skillverse`.
2. Push this folder to a GitHub repo and import it in Netlify (build settings come from `netlify.toml`).
3. In Netlify, Site configuration, Environment variables, add:
   `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, `SKILLVERSE_MASTER_KEY`, `SKILLVERSE_SESSION_SECRET` (the last two: 32+ random characters, e.g. `openssl rand -hex 32`).
4. Deploy. Open the site and register: the first account becomes admin. Tables and the 100 skills are created automatically on first request.

Notes: do not lose `SKILLVERSE_MASTER_KEY` (stored provider keys become unreadable). Rate limiting is in-memory per serverless instance, so it is weaker on Netlify than on a single server.
Netlify function timeouts apply to long AI runs.

## Run locally
```
npm install && npm run build && npm start     # uses ./data/skillverse.db, secrets auto-generated in ./data/.secrets
```
Plain HTTP locally: set `SKILLVERSE_INSECURE_COOKIES=1`. `npm run backup` copies the local database file.

## Works now
Accounts (bcrypt, signed httpOnly cookie sessions), roles, 100 built-in skills in 9 categories, search/filter/sort, skill pages with
permissions/history/reviews, install/enable/disable/favorite/update/uninstall, `.skillverse` export and validated import (static scan, nothing executed),
form-based Skill Builder with versioning and knowledge files, encrypted per-user provider keys (Anthropic, OpenAI, Gemini) verified against the real API before saving,
streaming runs with fallback to another tested provider, token usage tracking, rate limiting, audit log, admin panel (users, takedown/restore, security events, stats),
rule-based recommendations from interests/usage, dark/light theme, collapsible sidebar, Ctrl+K search.

## Not built (shown as "Planned" in the UI)
AI agents, marketplace publishing/moderation/reports/paid skills, visual workflow editor, executable tools/containerised workers, password change,
category management, approval queue, Postgres/Redis, antivirus scanning, cost estimates.
The library has 100 skills, not thousands. Provider calls and the remote Turso connection could not be tested here (no outbound access); everything was tested against the local file database; key verification, streaming and fallback are implemented but unverified against live APIs.
