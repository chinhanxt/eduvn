# Common brief — P3 teacher features (EDUVN)
Repo /home/chinhan/projects/eduvn, branch `p2-outer`. Work from repo root. Read `AGENTS.md`, the plan `docs/superpowers/plans/2026-11-05-p3-teacher-features.md` (conventions + your features' row), and the research file `docs/research/2026-11-05-teacher-features.md` (sections relevant to your features).

Existing code to follow (patterns, don't restructure):
- server: Fastify 5 + Drizzle (Postgres; tests use PGlite via tests/helpers/db.ts) + zod 4. Domain pure in src/domain/, service with authz in src/service.ts (you may add a sibling service file per feature area, e.g. src/services/classes.ts, wired the same way), REST in src/http/app.ts, MCP tools in src/mcp/server.ts, docx in src/export/, signed download links via src/auth/download.ts (extend DownloadClaims.kind as needed; /dl route in app.ts). Migrations: edit src/db/schema.ts then `pnpm -C server db:generate`.
- web: Vite + React 19 + react-router + oidc-client-ts in web/. Follow the existing pages/components/styles (approved design in web/mockup/index.html: very little text, Lucide SVG icons via the Icon component, dark navy sidebar, shadowed cards, Be Vietnam Pro). Vietnamese UI, decimal comma for numbers. Update the sidebar per the plan's "Sidebar sau P3".
- web smoke: web/scripts/smoke.mjs (playwright-core + installed Chrome). Extend it to visit/exercise your new pages and save /tmp/eduvn-web-<page>.png.

Quality bar: breadth first but real — each feature works end-to-end (MCP tool + REST + web page + export file). Vietnamese user-facing text with diacritics. Validation errors returned as Vietnamese lists so an AI can fix and resend. Tests: domain + service + ≥1 HTTP + ≥1 MCP test per feature.

Verification (MACHINE RULES — this machine rebooted before from parallel heavy jobs): check `free -g`; one heavy thing at a time. Run `pnpm -C server test`, `pnpm -C server typecheck`, `pnpm -C web build`. For the web smoke: `docker compose -f infra/docker-compose.yml up -d`, `pnpm -C server start` (bg, log to /tmp), `pnpm -C web dev` (bg), wait with bounded until-loops, run smoke, then stop server+vite and `docker compose -f infra/docker-compose.yml stop` (never down -v). Convert each exported file type once to PDF with `libreoffice --headless --convert-to pdf --outdir /tmp <file>` and check it renders (pdftotext).

Commits: logical commits, message ends with blank line + `Co-Authored-By: <your model name> <noreply@anthropic.com>`. Never commit server/.env. Never dispatch subagents.

Report: write to the report path in your dispatch (what built, files, commands + outputs, screenshot + exported-file paths, deviations, gaps). Reply ONLY (≤15 lines): Status, commits, test/build/smoke one-liners, screenshot/file paths, concerns.
