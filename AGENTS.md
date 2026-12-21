# AGENTS.md — SmartStock CRM

Compact, verified guidance for agents working in this repo.

## Repo shape (3 services)
- `Backend/` — Spring Boot 4.0.2 (Java 21, Maven wrapper) + MongoDB + Spring Mail. Entrypoint: `Backend/src/main/java/com/kaushik/SmartStock/SmartStockApplication.java`.
- `Frontend/` — Vite + React 18 + TypeScript + Tailwind/shadcn. Entrypoint: `Frontend/src/main.tsx` / `App.tsx`; API client in `Frontend/src/lib/api.ts`; `@` alias -> `Frontend/src`.
- `Analytics-Service/` — FastAPI (Uvicorn) + PyMongo + Pandas/scikit-learn. Entrypoint: `Analytics-Service/app/main.py`; routes/services under `app/`.
- Root helpers: `run.sh`, `run.bat`, `seed_backend.py`, `netlify.toml` (Netlify builds `Frontend`, publishes `dist`).

## Commands (run from repo root unless noted)
| Task | Command |
|---|---|
| Start all (Linux/macOS) | `./run.sh` (uses `~/python-venv` for Analytics; stops all on Ctrl+C) |
| Start all (Windows) | `run.bat` (starts separate cmd windows; Analytics uses global `uvicorn`, no venv) |
| Backend dev | `cd Backend && ./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`) |
| Backend tests | `cd Backend && ./mvnw test` (single: `./mvnw test -Dtest=SmartStockApplicationTests`) |
| Frontend dev | `cd Frontend && npm run dev` (Vite port `5173`, host `::`) |
| Frontend lint / build | `cd Frontend && npm run lint` / `npm run build` |
| Frontend tests | `cd Frontend && npm test` (single file: `npx vitest run src/test/example.test.ts`) |
| Analytics dev | `cd Analytics-Service && uvicorn app.main:app --port 8000 --reload` (install: `pip install -r requirements.txt`) |
| Seed demo data | `python seed_backend.py` (backend must be running). Options: `--sales 250`, `--base-url ...`, `--dry-run` |

## Env/config (trust code over README)
- Backend reads config from `spring.config.import=optional:file:.env[.properties],optional:file:Backend/.env[.properties]` (`Backend/src/main/resources/application.properties`). Key vars: `SPRING_MONGODB_URI`, `SPRING_MAIL_HOST/PORT/USERNAME/PASSWORD`.
- Analytics reads `Analytics-Service/.env` (`load_dotenv()` in `app/database.py` and `app/services/trending_service.py`). Requires `MONGO_URI`; also requires `SERP_API_KEY` (trending service raises at import/startup if missing). Trending fetches SerpAPI and caches in Mongo collection `trending_cache`.
- Frontend optional env: `VITE_API_BASE_URL` (default `http://localhost:8080`), `VITE_ANALYTICS_BASE_URL` (default `http://localhost:8000`).
- MongoDB must be reachable by both Backend and Analytics.

## Behavior/quirks to preserve
- CORS is hand-configured (not default): Backend allows localhost/127.0.0.1/private LAN + `https://*.netlify.app` (`Backend/src/main/java/com/kaushik/SmartStock/CORSconfig.java`); Analytics allows localhost/private LAN + `*.netlify.app` (`Analytics-Service/app/main.py`). Keep them aligned when changing origins.
- API surface is split: business CRUD/search under Backend `/api/*`; analytics under Analytics `/analytics/*` and `/api/trending/*` (see `Frontend/src/lib/api.ts` for the canonical client contract).
- Seed script (`seed_backend.py`) posts through the Backend API and dedupes by phone/name; safe to re-run.
- Frontend ESLint disables `@typescript-eslint/no-unused-vars` (`Frontend/eslint.config.js`); Vitest globals enabled (`Frontend/vitest.config.ts`, jsdom, setup `src/test/setup.ts`).
- Tests are minimal today: Backend has `SmartStockApplicationTests` (contextLoads) only; Frontend has `src/test/example.test.ts` only; Analytics has no test suite.
- Demo auth is frontend-only (`Frontend/src/lib/auth.tsx`): admin `admin@smartstock.com` / `admin123`; customer login matches an existing customer phone number.
- Uncommitted local changes may exist (check `git status`) — do not revert unrelated work.
