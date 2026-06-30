# Troubleshooting

## Python / WNTR
- On macOS, system Python causes code-signing crashes with NumPy/SciPy. Run `./setup-python-wntr.sh` to create a proper virtual environment, or manually set `PYTHON_PATH` in `.env` to a non-system Python with WNTR installed.
- See `docs/WNTR_PYTHON_SETUP.md` for detailed steps.

## vis-network warnings
Expected, caused by peer dependency conflicts — not an error.

## Database connection
Ensure the PostgreSQL connection string in `DATABASE_URL` and DB permissions are correct. Run `npm run db:generate` after any `prisma/schema.prisma` change, and `npm run db:push` to apply it.

## IPC timeout on large WNTR operations
Increase the relevant timeout when working with large network files.

## Module resolution errors after build
Run `./build-electron-proper.sh` or `./build-complete.sh` to fix import paths in the compiled output.

## Segmentation faults (exit code 11)
Usually hardware acceleration or native modules. Set `ENABLE_HARDWARE_ACCELERATION=false` to rule it out.

## Projects not showing in the Chat project selector
Both the Chat project selector and the Projects dashboard load projects through the single `hydraulic:list-projects` IPC handler. That handler used to call `JSON.parse()` directly on each project's `location`/`regulations` JSON columns; if **any single project** in the database had a malformed/empty value there, the whole `.map()` threw and the entire list silently came back empty ("No projects available"), even though projects existed. Fixed by parsing those fields defensively (`safeJsonParse` with a fallback) in `electron/handlers/hydraulic.handler.ts`, so one corrupt project no longer hides every other project.

## Wisdom Center documents stuck on "Not Indexed"
Document indexing generates embeddings via Ollama or OpenAI before creating the knowledge entry. The Ollama fallback URLs were hardcoded to a developer's LAN IP (`http://192.168.1.13:11434`) instead of `http://localhost:11434` in `backend/services/embedding.service.ts` and `backend/services/aiProvider.service.ts`. On any machine without an explicit `OLLAMA_BASE_URL` override, every embedding call failed (timeout/connection refused), and the code silently created the document with zero indexed chunks instead of failing loudly — leaving it permanently "Not Indexed" with no visible error.
  - Fix: default Ollama URL is now `http://localhost:11434` (override with `OLLAMA_BASE_URL` if Ollama runs elsewhere), and `ragService.addDocument()` now throws instead of creating a chunkless document when embedding generation fails for every chunk, so the upload surfaces a clear error in the UI.
  - If you still see "Not Indexed": confirm Ollama is running locally (`ollama serve`) and reachable at the configured `OLLAMA_BASE_URL`, or configure an OpenAI API key as an alternative embedding provider.

## Debug Mode
Set `NODE_ENV=development` for verbose logging. Use Chrome DevTools for the renderer and the Electron main-process console for backend errors.
