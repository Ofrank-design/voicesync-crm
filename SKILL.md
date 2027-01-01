---
name: voicesync-ops
description: >-
  Run, test, check, configure and deploy the VoiceSync CRM project (Next.js website, Express API, Supabase, voice notes turned into CRM tasks by speech to text and an AI model). Use this skill whenever the user mentions VoiceSync, voice notes to tasks, running or testing the app, any of its npm or node scripts (install:all, dev:api, dev:web, ci, e2e, staging-check, loadtest, init-env, check-secrets, audit, contrast), env files or API keys setup, Supabase migrations, Render or Vercel deployment, provider settings (OpenAI, Anthropic, Gemini, Groq, OpenRouter, NVIDIA, Hugging Face), circuit breakers, usage limits, daily allowances, or errors printed by these scripts, even if they never name a script. The agent works by calling the shell (bash) tool to run npm and node commands from the project root and reading the output. No MCP server or custom tool is involved. It never asks for or prints secret keys.
compatibility: Needs a shell tool, Node.js 22 to 24 and npm. Git is optional. Real Supabase and AI provider calls only work from the user's own machine, not from a restricted sandbox.
---

# VoiceSync CRM: how to run it

VoiceSync records a voice note, turns it into text, picks out the client, place, action, follow up date and priority with an AI model, lets the person review it, and saves it as a task on a Kanban board.

## 0. Ground rules (read first)

**Which tool you call.** One tool: the **shell (bash) tool**. Every action in this skill is a plain `npm` or `node` command run from the **project root** (the folder that contains `backend`, `frontend`, `e2e`, `scripts`, `docs` and `package.json`). Use the file viewer to read logs, `docs/` and source when a command fails. There is no MCP server, browser tool or API client to call.

**Secrets.**
- Never ask the user to paste an API key, password or token into the chat. Never print one. If output contains something key shaped, say so and redact it.
- Real keys live only in `backend/.env` and `frontend/.env.local` (git ignores them). Create them with `node scripts/init-env.mjs`, never by writing keys into a command.
- The Supabase **service_role** key is server only. The website gets only the **anon** (publishable) key.

**Where things can run.**
- In a restricted sandbox you can install, lint, type check, run all tests (`npm test`), run the real browser tests (`npm run e2e`) and the load test, because they use fake providers and an in memory database.
- You cannot reach Supabase, OpenAI, Anthropic or other providers from a sandbox. Anything that needs them (`staging-check`, real voice notes, provider tests) is for the **user's machine**: give them the exact command and ask for the output.

**Windows users.** Use Command Prompt (not PowerShell, which may block `npm.ps1`) or type `npm.cmd`. Quote paths that contain spaces. Never suggest `node --test` (it is not this project's test runner; `npm test` is).

**Do not.**
- Do not deploy the API on Vercel serverless (uploads up to 20 MB, long requests, and in memory limits need a running Node server). The website goes on Vercel with Root Directory `frontend`. The API goes on Render, Railway, Fly or a VPS with Root Directory `backend`.
- Do not use `--force` on `init-env` without asking (it overwrites the user's env files).
- Do not run `staging-check --test-providers` or `--audio` without telling the user they make small real provider calls that cost a little.
- Do not delete user accounts, drop tables or edit the user's `.env` files by hand.

## 1. What do they want? Pick the command

| The user wants to... | Run (from project root) |
|---|---|
| Install everything | `npm run install:all` |
| Create `.env` files | `node scripts/init-env.mjs` (interactive, keys hidden) |
| Start it locally | `npm run dev:api` and, in a second terminal, `npm run dev:web` |
| Check the code is healthy before anything else | `npm run typecheck` then `npm test` then `npm run lint` |
| Run the same gate as CI | `npm run ci` |
| Watch the real browser tests | `npm run e2e -- --ui` |
| Run browser tests headless | `npm run e2e` |
| Check for committed secrets | `npm run secrets` |
| Check dependencies for known vulnerabilities | `npm run audit` |
| Prove a live deployment is safe and working | `npm run staging-check -- --api URL --web URL` (user's machine) |
| See how the API copes with load | `npm run loadtest` |
| Make someone an admin | `node scripts/init-env.mjs --set ADMIN_USER_IDS=THE_UID` then restart the API |
| Something is broken in production | Read `docs/RUNBOOK.md`, then the section that matches |

## 2. Script reference

Root `package.json` scripts, in the order people need them.

| Script | What it does | Notes |
|---|---|---|
| `npm run install:all` | Installs root, `backend`, `frontend` and `e2e` dependencies | Fails with an "engine" error on the wrong Node. Needs Node 22 to 24 |
| `npm run dev:api` | Starts the API with auto restart on port 8000 | Reads `backend/.env`. Prints "Invalid server configuration" plus a list if a setting is missing or wrong |
| `npm run dev:web` | Starts the website on port 3000 | Reads `frontend/.env.local` |
| `npm run typecheck` | TypeScript checks for backend and frontend | Must print nothing |
| `npm test` | Runs backend then frontend tests | About 330 backend and 110 frontend tests. Includes the SQL migrations on a real Postgres running in WebAssembly, so the first run is slow |
| `npm run lint` | Biome lint over the whole repo | "Found N infos" is fine; errors are not |
| `npm run contrast` | Colour contrast check of the UI palette | Every line must say PASS |
| `npm run build` | Builds the API and the website | Run before deploying |
| `npm run ci` | lint, secrets, typecheck, tests, contrast, build in one go | Same steps as `.github/workflows/ci.yml` (except browser tests) |
| `npm run audit` | `npm audit` for high and critical findings in all four packages | Needs internet |
| `npm run secrets` | Runs `scripts/check-secrets.mjs` | See below |
| `npm run e2e` | Runs `e2e/run.mjs` | See below |
| `npm run staging-check` | Runs `scripts/staging-check.mjs` | See below |
| `npm run loadtest` | Runs `scripts/loadtest.mjs` | See below |

### `scripts/init-env.mjs`
Creates `backend/.env` and `frontend/.env.local` by asking for each value (hidden as typed). Writes the exact file names (no `.txt`), refuses to overwrite, and refuses to continue if the public and secret Supabase keys are swapped.
- `node scripts/init-env.mjs` asks: Supabase URL, public key, secret key, text provider number (1 is Anthropic), OpenAI key, that provider's key, model ID.
- `--force` overwrites existing files.
- `--set KEY=VALUE` changes one value in `backend/.env`. Add `--file frontend/.env.local` to change that file instead.
- A model ID has no default on purpose. The user must copy a current one from the provider's models page.

### `scripts/check-secrets.mjs`
Scans for API keys, JWT keys, private keys and real `.env` files. In a git folder it checks only files git would commit, so private ignored `.env` files are fine. Without git it scans every file and only notes `.env` files. Exit code 1 means findings. Never print a found secret; report file and line.

### `e2e/run.mjs` (`npm run e2e`)
Builds the website in a test mode, starts a **test API** (`backend/test/e2e-server.ts`: fake speech and AI, in memory data, fake microphone) and the website, runs Playwright, then stops everything. It never touches real keys or real `.env` files.
- Extra arguments pass through to Playwright: `-- --ui` (visual window), `-- -g "landing"` (tests whose name matches).
- Needs ports **3000 and 8000 free**. Stop `dev:api` and `dev:web` first.
- One time browser install: `npx --prefix e2e playwright install chromium`, or set `CHROMIUM_PATH` to a Chromium binary.
- `SKIP_BUILD=1` reuses the last website build.
- Expected: 8 passed. Screenshots land in `e2e/test-results/`.
- Test API knobs: `E2E_AI_DELAY_MS` (simulate slow providers), `E2E_STRICT_TOKENS=a,b` (accept only those tokens), `AI_MAX_CONCURRENCY`.

### `scripts/staging-check.mjs`
Runs the first run checklist against a **real deployment** and prints PASS, FAIL or skip per step. Creates one test task and deletes it. Never deletes accounts. Never prints keys, tokens or passwords.
- Flags: `--api URL` (required), `--web URL`, `--audio ./note.webm` (a real voice note through the real providers), `--test-providers` (Test connection for both steps), `--metrics-token TOKEN`.
- Sign in with two throwaway accounts through env vars: `STAGING_SUPABASE_URL`, `STAGING_SUPABASE_ANON_KEY`, `STAGING_A_EMAIL`, `STAGING_A_PASSWORD`, `STAGING_B_EMAIL`, `STAGING_B_PASSWORD`. Or pass tokens directly: `STAGING_TOKEN_A`, `STAGING_TOKEN_B`. Account A should be in `ADMIN_USER_IDS` for the admin checks.
- Checks: API live and ready, response headers, sign in required, CORS, web security headers and pages, two people recognised, safe repeat saves, **Person B cannot see or touch Person A's task**, admin routes locked, provider status without secrets, provider tests, real voice note and safe retry, metrics protected, clean up.
- Exit code 1 if any step is FAIL. Fix every FAIL before launch. The two that matter most: the person B isolation step and "API is ready: database ok".

### `scripts/loadtest.mjs`
Load test for the API layer. Flags: `--url` (default `http://localhost:8000`), `--token-prefix`, `--tasks`, `--notes`, `--concurrency`. Prints requests per second and p50, p95, p99 and max latency per endpoint. To use it locally, start the test API (`cd backend && npx tsx test/e2e-server.ts`, optionally with `E2E_AI_DELAY_MS=200`). Against a real server it needs tokens that server accepts. It measures the API, not Supabase or real AI speed.

### Other files an agent may need
- `frontend/scripts/contrast.mjs` (via `npm run contrast`).
- `e2e/fixtures/make-audio.mjs` writes the fake microphone sound (`e2e/run.mjs` calls it).
- `backend/supabase/migrations/0001_crm_tasks.sql`, `0002_app_settings.sql`, `0003_usage_events.sql`: the user runs these **in order** in the Supabase SQL Editor. They are safe to run again.
- `.env.example`: the full list of settings with comments. `docs/DEPLOYMENT.md`: go live. `docs/SECURITY.md`: protections and known gaps. `docs/RUNBOOK.md`: incident steps. `docs/PRIVACY.md`: what data goes where.

## 3. Procedures

### A. Is the project healthy? (always start here)
1. `node -v` must start with v22, v23 or v24.
2. `npm run typecheck`, `npm test`, `npm run lint`, `npm run secrets`.
3. If a test times out on a slow computer, it is the machine, not the code: the test configs already allow 30 seconds. Report only the lines that start with `FAIL` and a few lines under each.

### B. First time local setup
1. `npm run install:all`.
2. User creates a Supabase project and runs the three SQL files in order.
3. `node scripts/init-env.mjs`.
4. `npm run dev:api` (expect "listening" and the provider names) and `npm run dev:web`.
5. `curl http://localhost:8000/api/ready` should show `"status":"ok"` and `"database":"ok"` (Windows PowerShell: `curl.exe`).
6. User signs up at http://localhost:3000, confirms the email, copies their UID from Supabase Authentication, Users, then `node scripts/init-env.mjs --set ADMIN_USER_IDS=THE_UID`, restarts the API, opens Provider settings and presses Test connection for both steps.

### C. Before deploying
`npm run ci`, `npm run audit`, `npm run secrets`, `npm run e2e`. Then `git status`: no `.env` or `.env.local` may be listed. Check history with `git log --all --name-only --pretty=format: | findstr /i "\.env"` (Windows) or `... | grep -i "\.env"`: only `.env.example` may appear.

### D. Deploy
- **API (Render or similar):** Root Directory `backend`. Build `npm ci --include=dev && npm run build`. Start `npm start`. Health check `/api/ready`. It reads `PORT` automatically. Environment: `NODE_VERSION=22`, `NODE_ENV=production`, `FRONTEND_ORIGIN` (the exact https website address), `TRUST_PROXY=1`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `AUTH_MODE=supabase`, provider keys and models, `ADMIN_USER_IDS`. Production refuses a wildcard, localhost or plain http `FRONTEND_ORIGIN`.
- **Website (Vercel):** Root Directory `frontend`. Production environment: `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_SITE_URL`. These are baked in at build, so any change needs a redeploy. Never set `NEXT_PUBLIC_AUTH_MODE=local` (the build refuses it).
- **Order:** API, then website, then set the API's `FRONTEND_ORIGIN` and Supabase's Site URL and redirect URLs to the website address.
- Only the production website address passes CORS. Vercel preview URLs are blocked by design.

### E. Verify the live deployment
Give the user the `staging-check` command with their real addresses and the env var names (not values). Ask them to paste back the output. Explain each FAIL using the table below and `docs/RUNBOOK.md`. Remind them to check by eye: a real voice note, the phone layout, and a second account that cannot see the first one's tasks.

### F. Something is wrong in production
Open `docs/RUNBOOK.md`. First two minutes: `GET /api/ready`, Provider settings (circuit state, backups, usage), then search logs for the `X-Request-Id` the user quotes.

## 4. Common failures

| Symptom | Cause and fix |
|---|---|
| `Invalid server configuration` listing names | A setting is missing or wrong. Fix exactly the listed names in `backend/.env` or the host's environment |
| Browser network or CORS error | `FRONTEND_ORIGIN` does not exactly match the website address |
| 401 after sign in | Anon key or project URL on the website is from a different project. Fix and redeploy |
| `.env.txt` files | Windows added `.txt`. Rename to `.env` and `.env.local`, or use `init-env` |
| `npm.ps1 cannot be loaded` | PowerShell policy. Use Command Prompt, `npm.cmd`, or `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| `Port 3000 or 8000 is already in use` (e2e) | Stop `dev:api` and `dev:web` first |
| Vercel `ROOT_NOT_FOUND`, a "backend service" | Remove any `vercel.json` with `services`, set Root Directory to `frontend` |
| `could not find that model` | Model ID wrong for that provider. Copy a current one |
| `out of credit` or billing error | Add credit at the provider, then Test connection. A configured backup provider takes over meanwhile |
| Paused circuit ("pausing it for a moment") | Provider failing repeatedly. It retests by itself after the cooldown. Check the provider status page |
| Very slow first request on Render | Free instance was asleep. Use a paid instance for real use |
| `staging-check` FAIL on person B isolation | Stop. Do not launch. Treat as a security bug and read `docs/SECURITY.md` |

## 5. How to report back

State what you ran, the result in one line (for example "8 passed" or "2 FAIL: ..."), and the next step. Quote only the failing lines, with keys, tokens and passwords removed. If you could not run something because the sandbox cannot reach a service, say which command the user should run and what a good result looks like.
