# Setup and Development

## Prerequisites
- Node.js 18+ and npm
- Python 3.8+ with pip
- Git
- PostgreSQL (for `DATABASE_URL`)

## Install

```bash
git clone https://github.com/Boorie-AI/boorie_cliente.git
cd boorie_cliente
npm install
./setup-python-wntr.sh        # creates venv-wntr/ and configures PYTHON_PATH
cp .env.example .env          # then edit .env
npm run db:generate
npm run db:push
npm run dev
```

## Environment Variables

Required (see `.env.example`):
- `DATABASE_URL` — PostgreSQL connection string (`postgresql://user:pass@localhost:5432/dbname`)
- `VITE_MAPBOX_ACCESS_TOKEN` — Mapbox token for network visualization (https://account.mapbox.com/)

Optional:
- `VITE_DEFAULT_MAP_LNG` / `VITE_DEFAULT_MAP_LAT` / `VITE_DEFAULT_MAP_ZOOM` — default map view (defaults: -70.9, 42.35, 9)
- `VITE_CLARITY_PROJECT_ID` / `VITE_CLARITY_ENABLED` — Microsoft Clarity analytics
- `PYTHON_PATH` — Python executable with WNTR installed (auto-configured by setup script)
- `ENABLE_HARDWARE_ACCELERATION` — default true
- `OLLAMA_BASE_URL` — base URL for a local Ollama instance used for chat and embeddings (defaults to `http://localhost:11434`; set this explicitly if Ollama runs on another host)
- `MS_CLIENT_ID`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` — OAuth (optional)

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

- `./setup-python-wntr.sh` — creates `venv-wntr/`, installs numpy/scipy/pandas/networkx/matplotlib/wntr, updates `.env`
- `./activate-wntr.sh`, `./run-with-wntr.sh`, `./check-python-wntr.js`
- On macOS, system Python causes code-signing crashes with NumPy/SciPy — always use the virtual environment.

## Testing

No formal test framework is configured. Use `test-files/` (EPANET `.inp` files and results) plus the manual `test-*.js`, `debug-*.js`, `check-*.js` scripts in the repo root for verification.
