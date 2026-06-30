# Architecture

## Tech Stack
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS + Zustand + Radix UI
- **Backend**: Electron 28 + TypeScript + Prisma ORM + PostgreSQL
- **IPC**: Secure, context-isolated communication via the preload script
- **Hydraulics**: Python WNTR integration (child process, JSON protocol)
- **Visualization**: vis-network (network diagrams), Mapbox (geographic views)

## Project Structure
```
boorie_cliente/
├── backend/              # Backend business logic (JS/TS)
│   ├── models/
│   └── services/
│       └── hydraulic/    # wntrService.py, wntrWrapper.ts, ragService.ts, calculationEngine.ts
├── electron/              # Electron main process
│   ├── handlers/          # IPC handlers by domain (hydraulic, wntr, document/wisdom, ...)
│   └── services/          # Auth, security
├── src/                   # React frontend
│   ├── components/
│   │   ├── hydraulic/
│   │   └── wisdom/        # Unified Wisdom Center
│   ├── services/
│   └── stores/            # Zustand stores
├── prisma/                # schema.prisma + migrations
├── rag-knowledge/         # hydraulics / regulations / best-practices source docs
└── test-files/            # EPANET .inp files and results
```

## Key Patterns

1. **IPC**: all renderer↔main communication goes through handlers in `electron/handlers/`, exposed type-safely via `window.electronAPI` in the preload script. Never expose sensitive operations directly to the renderer.
2. **State**: one Zustand store per domain — `useAuthStore`, `useChatStore`, `useAIConfigStore`, `usePreferencesStore`, `useAppStore`, `useProjectStore`, `useWNTRStore`.
3. **Service layer**: frontend services (`src/services/`) handle UI-side logic; backend services (`backend/services/`) handle business logic, kept separate.
4. **Database**: PostgreSQL via Prisma (`prisma/schema.prisma`). Core models: `Conversation`, `Message`, `AIProvider`; hydraulic models: `HydraulicProject`, `HydraulicCalculation`, `ProjectDocument`, `HydraulicKnowledge`, etc. Binary targets cover native/darwin-arm64/darwin/windows/debian-openssl-3.0.x/linux-musl.
5. **AI integration**: multi-provider (OpenAI, Anthropic, Google, OpenRouter, Ollama) with an agentic RAG layer for hydraulic-domain context.
6. **WNTR**: `wntrService.py` wraps EPANET file operations and simulations; results are returned as JSON to the TypeScript side via `wntrWrapper.ts`.

## Entry Points
- Main process: `electron/main.ts`
- Preload: `electron/preload.ts`
- Renderer: `src/main.tsx`
- IPC handlers index: `electron/handlers/index.ts`
- Database service: `backend/services/database.service.ts`
- Agentic RAG: `electron/handlers/agenticRAG.handler.ts`
- Network Repository: `electron/handlers/networkRepository.handler.ts`
- Wisdom Center UI: `src/components/wisdom/UnifiedWisdomPanel.tsx`

## Unified Wisdom Center

Centralized knowledge management: unifies uploaded documents with the pre-indexed hydraulic catalog (regulations by region, best practices, formulas). Supports semantic RAG search (Shift+Enter), simple text search, category/region filters, PDF/TXT/DOC upload, and on-demand catalog indexing. Embeddings support both OpenAI and Ollama providers, with Ollama auto-detected when configured (`OLLAMA_BASE_URL`, default `http://localhost:11434`).

Relevant IPC channels: `wisdom:upload`, `wisdom:search`, `wisdom:list`, `wisdom:getCatalog`, `wisdom:indexFromCatalog`.

## Path Aliases
`@/components/*`, `@/services/*`, `@/stores/*`, `@/types/*`, `@/utils/*` → `src/...` (configured in both tsconfig and Vite).
