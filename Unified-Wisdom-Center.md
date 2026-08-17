# Unified Wisdom Center

## Overview

The **Unified Wisdom Center** is Boorie's consolidated knowledge management interface. It merges user-uploaded document management with Boorie's pre-indexed hydraulic-engineering catalog into a single experience for browsing, searching, and indexing the entire knowledge base.

Main component: `src/components/wisdom/UnifiedWisdomPanel.tsx`, alongside supporting components `WisdomCatalog.tsx` (the original catalog view it absorbed), `AgenticRAGSearch.tsx`, `BulkUploadDialog.tsx`, and the graph visualizers `VectorGraphViewer.tsx` / `DynamicVectorGraph.tsx`.

## Key Features

### Unified Document View
- A single list/grid that includes **all** documents — both user-uploaded files and catalog entries
- Visual distinction via badges/icons (Uploaded vs. Catalog)
- Integrated filtering and search without separate tabs

### Flexible Views
- **Grid view**: card-based layout for visual browsing
- **List view**: detailed tabular information
- Easy toggle between views

### Document Management
- Document upload with advanced PDF processing
- Metadata extraction during processing
- Selective deletion of uploaded documents
- Automatic content-based categorization
- Bulk upload of entire folders (`BulkUploadDialog.tsx`, backed by the `wisdom:bulkUploadDocuments`, `wisdom:selectFolder`, and `wisdom:getFolderStructure` IPC calls)

### Search and Filtering
- **Semantic RAG search** (Shift+Enter): AI-powered retrieval over indexed content
- **Simple text search**: real-time filtering
- **Category filters**: Sources, Hydraulics, Pumping, Networks, etc.
- **Region filters**: MX, CO, ES, and other country codes
- Search history, retrievable and clearable via the `wisdom:saveSearchHistory` / `wisdom:getSearchHistory` / `wisdom:clearSearchHistory` IPC calls

### Pre-indexed Catalog
- Hierarchical view organized by expandable technical sections
- Clear indexing status (Indexed / Not Indexed)
- On-demand indexing with a single click
- Full metadata: page count, size, topics, description

### Embedding Configuration
- Multi-provider embedding support (OpenAI, Ollama)
- Dynamic switching between embedding models (`wisdom:getEmbeddingProviders` / `wisdom:setEmbeddingProvider`)
- Automatic detection of a local Ollama instance at `localhost:11434`
- Live connection status (Available / Offline / Checking) via `wisdom:checkOllamaConnection`
- Suggested popular embedding models, with install commands shown in Settings

### Knowledge Graph & RAG Health
- Vector graph visualization of indexed content and its semantic relationships (`wisdom:getVectorGraph`, `wisdom:getVectorClusters`, rendered by `VectorGraphViewer.tsx` / `DynamicVectorGraph.tsx`)
- RAG pipeline health diagnostics via `wisdom:getRAGHealth` and `wisdom:validateIndexing`
- Tagging support: `wisdom:updateTags` / `wisdom:getAllTags`
- Document export via `wisdom:exportDocuments`

## Technical Architecture

### Main Component
`UnifiedWisdomPanel.tsx` merges the functionality that used to live in separate RAG panel and catalog components into one unified state and UI, using TypeScript interfaces for type safety throughout.

### IPC API Surface

All communication goes through Electron's secure IPC bridge (`window.electronAPI.wisdom`, defined in `electron/preload.ts`, implemented in `electron/handlers/document.handler.ts`). The real channel names (as registered with `ipcMain.handle`) are:

| Purpose | IPC channel |
|---|---|
| Upload and process a document | `wisdom:upload` |
| Semantic/RAG search | `wisdom:search` |
| List documents with filters | `wisdom:list` / `wisdom:listPaginated` |
| Delete a document | `wisdom:delete` |
| Update document metadata | `wisdom:update` |
| Re-index a single document | `wisdom:reindex` |
| Mass re-index | `wisdom:massiveReindex` |
| Read the pre-indexed catalog | `wisdom:get-catalog` |
| Index a catalog entry on demand | `wisdom:index-from-catalog` |
| Embedding provider management | `wisdom:getEmbeddingProviders`, `wisdom:setEmbeddingProvider` |
| Ollama connectivity check | `wisdom:checkOllamaConnection` |
| Vector graph / clusters | `wisdom:getVectorGraph`, `wisdom:getVectorClusters` |
| RAG health / index validation | `wisdom:getRAGHealth`, `wisdom:validateIndexing` |
| Folder-based bulk upload | `wisdom:selectFolder`, `wisdom:getFolderStructure`, `wisdom:bulkUploadDocuments` |
| Tags | `wisdom:updateTags`, `wisdom:getAllTags` |
| Search history | `wisdom:saveSearchHistory`, `wisdom:getSearchHistory`, `wisdom:clearSearchHistory` |
| Export | `wisdom:exportDocuments` |
| Database maintenance | `wisdom:cleanDatabase`, `wisdom:syncMilvus` |
| Upload progress events | `wisdom:upload-progress` (pushed from main to renderer) |

Note that the catalog endpoints use kebab-case (`wisdom:get-catalog`, `wisdom:index-from-catalog`) while most of the rest of the API uses camelCase — this is a quirk of the current implementation, not a typo.

### Error Handling
- Availability check for `window.electronAPI` before issuing calls
- Automatic retry on transient failures
- User-facing status messages throughout upload/search/index flows

## Supported Document Types

### Uploaded Documents
- **PDF**: advanced processing with content extraction
- **TXT/MD**: direct text processing
- **DOC/DOCX**: Word document support

### Pre-indexed Catalog
- Technical hydraulic engineering manuals
- Regional regulations (Mexico, Colombia, Spain, and others under `rag-knowledge/regulations/`)
- Industry best practices (`rag-knowledge/best-practices/`)
- Formula references with worked examples (`rag-knowledge/hydraulics/`)

## Use Cases

### For Hydraulic Engineers
1. Quick lookup of regional regulations
2. Semantic search for technical solutions
3. Centralized access to technical documentation
4. Project management with associated documents

### For Teams
1. Collaboration on shared documents
2. Distributed indexing of the catalog
3. Unified search across the whole knowledge base
4. Versioning and control of technical documents

## Configuration and Usage

### Navigation
- Accessible from the sidebar: **"Wisdom Center"**
- A single unified view with integrated filters
- View toggle (Grid/List) in the top-right corner

### Search
- **Simple search**: type and press Enter
- **RAG search**: Shift+Enter for semantic search
- **Filters**: category and region selectors

### Management
- **Upload documents**: "Add Document" button
- **Delete documents**: trash icon on uploaded documents
- **Index the catalog**: "Index" button on non-indexed catalog entries

### Ollama Configuration
- Automatic detection of whether Ollama is running on `localhost:11434`
- Live status indicator (Available/Offline/Checking)
- Auto-detected, filtered list of available embedding models
- Expanded configuration dropdown in Settings with model details and install commands

## Installation and Prerequisites

1. **Node.js 18+** for the development environment
2. **Python 3.10 – 3.13** with WNTR for hydraulic functionality (see the "WNTR-Python-Setup" wiki page)
3. **Electron 28** for the desktop application

### Development Commands
```bash
# Install dependencies
npm install

# Development (Vite + Electron)
npm run dev

# Full build
npm run build

# Frontend only
npm run build:vite

# Electron only
npm run build:electron
```

### Environment Variables

Boorie uses **SQLite** via Prisma (`prisma/schema.prisma` declares `provider = "sqlite"`), not PostgreSQL:

```env
DATABASE_URL="file:./dev.db"
PYTHON_PATH=/path/to/python/with/wntr
```

## Troubleshooting

### "Electron API not available"
- Make sure the Electron build ran (`npm run build:electron`) before `npm run dev`, or use the combined `npm run dev` script which builds Electron first

### Documents Don't Load
- Empty document list: check database file permissions and that `DATABASE_URL` points to a valid SQLite file

### RAG Search Doesn't Work
- Configure an embedding provider in Settings (OpenAI API key, or a running local Ollama instance)

### Empty Catalog
- Verify the `rag-knowledge/` folder structure exists and matches what the catalog reader expects

## Contributing

### File Structure
```
src/components/wisdom/
├── UnifiedWisdomPanel.tsx    # Main component
├── WisdomCatalog.tsx         # Original catalog view (now absorbed into the unified panel)
├── AgenticRAGSearch.tsx      # Agentic RAG search UI
├── BulkUploadDialog.tsx      # Folder-based bulk upload
├── VectorGraphViewer.tsx     # Knowledge graph visualization
└── DynamicVectorGraph.tsx

src/types/
└── electron.d.ts             # IPC API type definitions
```

### Extending Functionality
1. **New document types**: update the relevant TypeScript interfaces
2. **New search modes**: extend the filtering options
3. **New embedding providers**: add to the embedding configuration in Settings

---

The Unified Wisdom Center is the central place for managing Boorie's technical knowledge base — combining user documents and the pre-indexed hydraulic engineering catalog behind a single semantic search experience.
