# Setup and Development

> Quick command reference for contributors. For full install instructions (system requirements, downloading binaries, first-run wizard) see [Installation-Guide](Installation-Guide) and [Quick-Start](Quick-Start).

## Prerequisites
- Node.js 18+ and npm
- Python 3.10-3.13 (only needed to run WNTR/Guardrails features — the in-app Setup Wizard can auto-install everything into `venv-wntr/`, no manual Python setup required)
- Git

## Install

```bash
git clone https://github.com/Boorie-AI/boorie_cliente.git
cd boorie_cliente
npm install
cp .env.example .env          # then edit .env
npm run db:generate
npm run db:push
npm run dev
```

Python/WNTR setup happens automatically the first time you run the app (Setup Wizard, see [WNTR-Python-Setup](WNTR-Python-Setup)) — there's no longer a standalone `setup-python-wntr.sh` script to run manually.

## Environment Variables

Required (see `.env.example`):
- `DATABASE_URL` — SQLite file path via Prisma (`provider = "sqlite"` in `prisma/schema.prisma`), e.g. `file:./dev.db` — **not** a PostgreSQL connection string despite the example in `.env.example` looking like one.
- `VITE_MAPBOX_ACCESS_TOKEN` — Mapbox token for network visualization (https://account.mapbox.com/)

Optional:
- `VITE_DEFAULT_MAP_LNG` / `VITE_DEFAULT_MAP_LAT` / `VITE_DEFAULT_MAP_ZOOM` — default map view (defaults: -70.9, 42.35, 9)
- `VITE_CLARITY_PROJECT_ID` / `VITE_CLARITY_ENABLED` — Microsoft Clarity analytics
- `PYTHON_PATH` — only needed if you manage your own Python environment instead of letting the Setup Wizard create `venv-wntr/`
- `ENABLE_HARDWARE_ACCELERATION` — default true
- `OLLAMA_BASE_URL` — base URL for a local Ollama instance used for chat and embeddings (defaults to `http://localhost:11434`; set this explicitly if Ollama runs on another host)
- `MS_CLIENT_ID`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` — OAuth (optional, see [Authentication](Authentication))

## Common Commands

| Command | Description |
|---|---|
| `npm run dev` | Start Vite + Electron dev environment |
| `npm run dev:vite` | Frontend only (http://localhost:3000) |
| `npm run dev:electron` | Electron only (requires Vite running) |
| `npm run build` | Build frontend + Electron |
| `npm run build:app` / `npm run dist` | Create distributable packages (DMG/NSIS/AppImage) |
| `npm run lint` / `npm run lint:fix` | ESLint |
| `npm run typecheck` | TypeScript checking |
| `npm run db:generate` | Regenerate Prisma client after schema changes |
| `npm run db:push` | Push schema changes to the database |
| `npm run db:migrate` | Run migrations |

## Python / WNTR

Handled automatically by the in-app Setup Wizard (`electron/handlers/setup.handler.ts`), which detects Python, creates `venv-wntr/`, and installs numpy/scipy/pandas/networkx/wntr plus the Guardrails/RAG stack (milvus-lite, nemoguardrails, langchain-ollama). See [WNTR-Python-Setup](WNTR-Python-Setup) for the full flow and manual setup instructions. On macOS, system Python causes code-signing crashes with compiled scientific libraries — always use the virtual environment.

## Testing

No formal test framework is configured. Use `test-files/` (EPANET `.inp` files and results) plus the manual `test-*.js`, `debug-*.js`, `check-*.js` scripts in the repo root for verification.
