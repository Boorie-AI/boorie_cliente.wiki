# Architecture Overview

## System Architecture

Boorie is built as a modern Electron application with a React frontend, TypeScript backend, and Python integration for hydraulic analysis. The architecture is designed for scalability, maintainability, and specialized hydraulic engineering workflows.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface                       │
│               (React + TypeScript)                      │
└─────────────────────┬───────────────────────────────────┘
                      │
                      │ IPC Communication
                      │
┌─────────────────────▼───────────────────────────────────┐
│                Electron Main Process                    │
│               (TypeScript + Node.js)                    │
├─────────────────────┬───────────────────────────────────┤
│                     │                                   │
│   ┌─────────────────▼────────┐  ┌─────────────────────┐ │
│   │    Backend Services      │  │    Python Services  │ │
│   │  (Database, AI, Chat)    │  │   (WNTR, Analysis)  │ │
│   └──────────────────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend Layer
- **React 18** (`^18.2.0`): Modern UI library with hooks and concurrent features
- **TypeScript** (`^5.3.3`): Type safety and enhanced developer experience
- **Vite** (`^8.0.16`): Fast build tool and development server
- **TailwindCSS** (`^3.4.1`): Utility-first CSS framework
- **Zustand** (`^4.5.0`): Lightweight state management
- **Radix UI**: Accessible component primitives (dialog, dropdown-menu, collapsible, progress, label, etc.)
- **Framer Motion** (`^11.0.3`): Animation library

### Backend Layer
- **Electron** (`^42.3.3`): Cross-platform desktop framework
- **Node.js**: JavaScript runtime for backend services
- **TypeScript**: Backend type safety and consistency
- **Prisma ORM** (`@prisma/client@6.12.0`): Database toolkit and query builder
- **SQLite**: Embedded, file-based database for local storage (`prisma/schema.prisma` → `provider = "sqlite"`)

> Note: some older internal docs and `.env.example` files reference PostgreSQL-style connection strings. The database actually used by the app is SQLite — there is no PostgreSQL server involved. Prisma's client is generated with multiple `binaryTargets` (`native`, `darwin-arm64`, `darwin`, `windows`, `debian-openssl-3.0.x`, `linux-musl`) to support cross-platform packaging.

### Integration Layer
- **Python**: Hydraulic analysis and WNTR integration, run as a child process from `backend/services/hydraulic/wntrWrapper.ts`. CI (`.github/workflows/ci.yml`) builds and tests against Python 3.11.
- **WNTR** (`>=0.5.0`): Water Network Tool for Resilience
- **NumPy / SciPy / pandas / NetworkX** (`numpy>=1.20`, `scipy>=1.7`, `pandas>=1.3`, `networkx>=2.6`): Scientific computing and graph libraries used by WNTR
- **Matplotlib** (`>=3.4`): Plotting and visualization
- On macOS, the system Python is avoided in favor of a dedicated virtual environment (`venv-wntr/`) to prevent code-signing crashes with NumPy/SciPy native extensions.

### External Services
- **AI Providers**: OpenAI, Anthropic, Google, OpenRouter, Ollama
- **Analytics**: Microsoft Clarity for usage tracking
- **Maps**: Mapbox (`mapbox-gl`) for geographic visualization
- **Visualization**: vis-network for hydraulic network diagrams

## Detailed Architecture

### Frontend Architecture

```
src/
├── components/                 # React components
│   ├── ui/                    # Reusable UI primitives (button, card, badge, alert...)
│   ├── chat/                  # Chat interface (ChatArea, MessageBubble, ModelSelector...)
│   ├── hydraulic/             # Engineering-specific components (calculator, WNTR viewers/maps)
│   ├── wisdom/                # Unified Wisdom Center (RAG search, document catalog, vector graph)
│   ├── settings/               # Settings panels (AI config, guardrails, system prompt)
│   ├── setup/                  # First-run setup wizard
│   ├── common/                  # Shared widgets (e.g. VisNetworkGraph)
│   ├── CustomTopBar.tsx        # Frameless window top bar / window controls
│   ├── ClarityProvider.tsx     # Microsoft Clarity context provider
│   ├── GlobalErrorTracker.tsx  # Global JS error tracking (hooks into Clarity)
│   └── Onboarding.tsx
├── services/                   # Frontend services
│   ├── ai/                    # AI provider client (providers.ts)
│   ├── auth/                  # OAuth client helpers (google.client.ts, microsoft.client.ts)
│   ├── chat/                  # Per-provider chat clients (openai.ts, anthropic.ts, google.ts, openrouter.ts)
│   ├── hydraulic/              # hydraulicService.ts
│   ├── database/               # Renderer-side database access wrapper
│   ├── clarity.ts              # Analytics service
│   └── errorAlertService.ts    # Critical error pattern detection / desktop alerts
├── stores/                     # Zustand state management
│   ├── authStore.ts           # Authentication state
│   ├── chatStore.ts           # Chat conversations
│   ├── appStore.ts            # General application state, hydraulic projects
│   ├── aiConfigStore.ts       # AI provider/model configuration
│   ├── projectStore.ts        # Project management state
│   ├── wntrStore.ts           # WNTR operations and network analysis state
│   └── preferencesStore.ts    # User preferences (theme, language)
├── types/                      # TypeScript definitions
│   ├── declarations.d.ts      # Ambient/module declarations
│   ├── hydraulic.ts           # Engineering types
│   └── project.ts             # Project types
└── hooks/                      # Custom React hooks
    ├── useClarityTracking.ts
    ├── useGlobalErrorTracking.ts
    └── useOnClickOutside.ts
```

### Backend Architecture

```
backend/
├── models/
│   └── index.ts                 # Shared TypeScript interfaces (IConversation, IMessage, IAIProvider, IAIModel...)
├── services/                    # Business logic services
│   ├── database.service.ts      # Database operations (Prisma)
│   ├── conversation.service.ts  # Chat/conversation management
│   ├── aiProvider.service.ts    # AI provider integration
│   ├── embedding.service.ts     # Embedding generation (OpenAI/Ollama)
│   ├── langChainRAG.service.ts  # LangChain-based RAG pipeline
│   ├── milvus.service.ts        # Vector store integration
│   ├── guardrails/              # Guardrails Python service + TS wrapper
│   ├── index.ts                 # ServiceContainer composition root
│   └── hydraulic/               # Engineering services
│       ├── contextProcessor.ts     # Context processing
│       ├── calculationEngine.ts    # Formula-based calculations
│       ├── calculatorWrapper.ts    # Python calculator bridge
│       ├── ragService.ts           # Knowledge retrieval
│       ├── hybridSearch.ts         # Keyword + semantic search
│       ├── networkRepository.ts    # Saved network/project data access
│       ├── analysisService.ts      # Network topology/connectivity analysis
│       ├── simulationService.ts    # Hydraulic/water-quality simulation orchestration
│       ├── reportService.ts        # Report generation
│       ├── agentic/                # Agentic RAG (agenticRAGService.ts, nodes, stateManager.ts)
│       ├── wntrService.py          # Python WNTR wrapper
│       ├── wntr_analysis_service.py
│       ├── wntr_simulation_service.py
│       ├── hydraulicCalculator.py
│       └── wntrWrapper.ts          # TypeScript ↔ Python interface
└── utils/
    ├── logger.ts                # Centralized, environment-gated logger (debug/info dev-only)
    └── validation.ts            # Input validation
```

> `backend/utils/logger.ts` is a small custom logger built on `console.*`, gated by `NODE_ENV`; it is not based on a third-party logging library — there is no `winston` dependency in `package.json`.

### Electron Architecture

```
electron/
├── main.ts               # Main process entry point (frameless BrowserWindow, menus, lifecycle)
├── preload.ts             # Preload script — exposes window.electronAPI via contextBridge
├── handlers/              # IPC handlers, registered from index.ts
│   ├── index.ts                    # Handler registration
│   ├── auth.handler.ts             # OAuth flows
│   ├── chat.handler.ts             # Chat operations
│   ├── conversation.handler.ts     # Conversation CRUD
│   ├── database.handler.ts         # Generic database operations
│   ├── aiProvider.handler.ts       # AI provider/model management
│   ├── hydraulic.handler.ts        # Engineering calculations
│   ├── wntr.handler.ts             # WNTR operations
│   ├── networkRepository.handler.ts # Saved network/project repository
│   ├── agenticRAG.handler.ts       # Agentic RAG orchestration
│   ├── document.handler.ts         # Document upload/processing (Wisdom Center)
│   ├── guardrails.handler.ts       # Guardrails checks
│   ├── milvus.handler.ts           # Vector store operations
│   └── setup.handler.ts            # First-run setup wizard
└── services/
    ├── auth/                       # google.auth.service.ts, microsoft.auth.service.ts,
    │                                #   oauth.callback.server.ts, oauth.window.manager.ts,
    │                                #   token.refresh.service.ts
    └── security/
        └── token.security.service.ts  # Token encryption via Electron's safeStorage
```

> There is no single `electron/services/authService.ts` or `windowManager.ts` file — OAuth is split across several focused services under `electron/services/auth/`, and the frameless window (`frame: false`) is created and managed directly in `electron/main.ts`.

## Data Flow Architecture

### 1. User Interface Layer
```typescript
// React Component
function HydraulicCalculator() {
  const { performCalculation } = useHydraulicCalculations();
  const { trackEvent } = useClarity();

  const handleCalculation = async (params) => {
    try {
      const result = await performCalculation(params);
      trackEvent('calculation_success', { type: params.type });
      return result;
    } catch (error) {
      trackEvent('calculation_error', { error: error.message });
      throw error;
    }
  };
}
```

### 2. State Management Layer
```typescript
// Zustand Store (src/stores/appStore.ts)
export const useAppStore = create<AppState>((set, get) => ({
  hydraulicProjects: [],
  currentProject: null,

  loadProject: async (projectId: string) => {
    const project = await window.electronAPI.database.getProject(projectId);
    set({ currentProject: project });
  },

  updateProject: async (project: HydraulicProject) => {
    await window.electronAPI.database.updateProject(project);
    set({ currentProject: project });
  }
}));
```

### 3. IPC Communication Layer
```typescript
// Preload Script (electron/preload.ts)
// Real channel naming mixes two conventions depending on the domain:
// hyphenated for generic database ops ('db-get-conversations') and
// colon-namespaced for hydraulic ops ('hydraulic:calculate').
const electronAPI = {
  database: {
    getConversations: () => ipcRenderer.invoke('db-get-conversations'),
    saveConversation: (data: any) => ipcRenderer.invoke('db-save-conversation', data)
  },
  hydraulic: {
    calculate: (formulaId: string, inputs: any) =>
      ipcRenderer.invoke('hydraulic:calculate', formulaId, inputs),
    getFormulas: () => ipcRenderer.invoke('hydraulic:get-formulas')
  }
};

contextBridge.exposeInMainWorld('electronAPI', electronAPI);
```

### 4. Handler Layer
```typescript
// IPC Handler (electron/handlers/hydraulic.handler.ts)
export class HydraulicHandler {
  private contextProcessor: HydraulicContextProcessor;
  private calculationEngine: HydraulicCalculationEngine;
  private ragService: HydraulicRAGService;

  constructor(private services: ServiceContainer) {
    this.contextProcessor = new HydraulicContextProcessor();
    this.calculationEngine = new HydraulicCalculationEngine();
    this.ragService = new HydraulicRAGService(services.database.prisma);

    this.registerHandlers();
  }

  private registerHandlers() {
    appLogger.info('Registering hydraulic IPC handlers');
    // ipcMain.handle('hydraulic:calculate', ...), etc.
  }
}
```

### 5. Service Layer
```typescript
// Backend Service (backend/services/hydraulic/calculatorWrapper.ts)
export class HydraulicCalculatorWrapper {
  private pythonPath: string;
  private scriptPath: string;

  async calculate(params: CalculationParams): Promise<CalculationResult> {
    const command = [
      this.scriptPath,
      '--type', params.type,
      '--params', JSON.stringify(params.values)
    ];

    const result = await this.executePythonScript(command);

    if (!result.success) {
      throw new Error(result.error);
    }

    return result.data;
  }

  private async executePythonScript(command: string[]): Promise<any> {
    return new Promise((resolve, reject) => {
      const process = spawn(this.pythonPath, command);
      // Handle process execution...
    });
  }
}
```

### 6. Database Layer
```typescript
// Database Service (backend/services/database.service.ts)
export class DatabaseService {
  private prisma: PrismaClient;

  async getProject(id: string): Promise<HydraulicProject> {
    return await this.prisma.hydraulicProject.findUnique({
      where: { id },
      include: {
        calculations: true,
        documents: true,
        networkData: true
      }
    });
  }

  async updateProject(project: HydraulicProject): Promise<HydraulicProject> {
    return await this.prisma.hydraulicProject.update({
      where: { id: project.id },
      data: {
        name: project.name,
        description: project.description,
        updatedAt: new Date()
      }
    });
  }
}
```

## Security Architecture

### Process Isolation
```typescript
// Context Isolation in Electron
const preloadScript = {
  // Safe API exposure
  electronAPI: {
    // Only expose necessary methods
    database: {
      getProject: (id: string) => ipcRenderer.invoke('db:getProject', id)
    }
  }
};

// No direct Node.js access in renderer
// No eval() or unsafe code execution
// Strict Content Security Policy
```

### Token Encryption

Authentication tokens are encrypted using Electron's built-in `safeStorage` API (OS-level keychain/credential vault), not a custom AES implementation:

```typescript
// Token Security Service (electron/services/security/token.security.service.ts)
import { safeStorage } from 'electron';

export class TokenSecurityService {
  private isEncryptionAvailable: boolean;

  constructor() {
    // Requires the user to be logged into the OS session
    this.isEncryptionAvailable = safeStorage.isEncryptionAvailable();

    if (!this.isEncryptionAvailable) {
      this.logger.warn('OS-level encryption not available, tokens will be stored with basic encoding');
    }
  }

  // encrypt/decrypt wrap safeStorage.encryptString / safeStorage.decryptString
}
```

### Authentication Architecture
```typescript
// OAuth Services (electron/services/auth/)
// Split per-provider: google.auth.service.ts, microsoft.auth.service.ts,
// plus oauth.callback.server.ts (local callback HTTP server),
// oauth.window.manager.ts (browser window for the consent screen),
// and token.refresh.service.ts (refresh-token rotation).
export class GoogleAuthService {
  async authenticate(): Promise<AuthResult> {
    const authUrl = this.buildAuthUrl();

    // Open external browser
    shell.openExternal(authUrl);

    // Wait for the local OAuth callback server
    const authCode = await this.waitForCallback();

    // Exchange code for tokens
    const tokens = await this.exchangeCodeForTokens(authCode);

    // Store encrypted tokens via TokenSecurityService
    await this.storeTokensSecurely(tokens);

    return { success: true, user: tokens.user };
  }
}
```

## Performance Architecture

### Lazy Loading
```typescript
// Component Lazy Loading
const HydraulicCalculator = lazy(() => import('./components/hydraulic/HydraulicCalculator'));
const WNTRAdvancedVisualizerPanel = lazy(() => import('./components/hydraulic/WNTRAdvancedVisualizerPanel'));

// Route-based code splitting
const AppRoutes = () => (
  <Suspense fallback={<LoadingSpinner />}>
    <Routes>
      <Route path="/hydraulic" element={<HydraulicCalculator />} />
      <Route path="/wntr" element={<WNTRAdvancedVisualizerPanel />} />
    </Routes>
  </Suspense>
);
```

### Caching Strategy

A multi-level (memory + disk) caching pattern is a reasonable approach for expensive RAG/embedding lookups and simulation results:

```typescript
export class CacheManager {
  private memoryCache = new Map<string, any>();
  private diskCache = new Map<string, string>();

  async get<T>(key: string): Promise<T | null> {
    if (this.memoryCache.has(key)) {
      return this.memoryCache.get(key);
    }

    if (this.diskCache.has(key)) {
      const data = await this.readFromDisk(this.diskCache.get(key)!);
      this.memoryCache.set(key, data);
      return data;
    }

    return null;
  }

  async set<T>(key: string, value: T, ttl?: number): Promise<void> {
    this.memoryCache.set(key, value);

    const filePath = await this.writeToDisk(key, value);
    this.diskCache.set(key, filePath);

    if (ttl) {
      setTimeout(() => this.delete(key), ttl);
    }
  }
}
```

### Background Processing

Long-running WNTR simulations and large network parsing are dispatched to the Python child process (via `wntrWrapper.ts`) rather than blocking the Electron main process. A `worker_threads`-based pattern (shown below) is a viable approach for CPU-heavy pure-JS/TS work, though it is not currently used in the codebase — today the heavy lifting is offloaded to the Python subprocess:

```typescript
import { Worker, isMainThread, parentPort } from 'worker_threads';

if (isMainThread) {
  export class BackgroundProcessor {
    private workers: Worker[] = [];

    async processLargeNetwork(networkData: any): Promise<any> {
      return new Promise((resolve, reject) => {
        const worker = new Worker(__filename);

        worker.postMessage({ type: 'PROCESS_NETWORK', data: networkData });

        worker.on('message', (result) => {
          if (result.success) {
            resolve(result.data);
          } else {
            reject(new Error(result.error));
          }
          worker.terminate();
        });
      });
    }
  }
} else {
  parentPort?.on('message', async (message) => {
    try {
      if (message.type === 'PROCESS_NETWORK') {
        const result = await processNetworkData(message.data);
        parentPort?.postMessage({ success: true, data: result });
      }
    } catch (error) {
      parentPort?.postMessage({ success: false, error: error.message });
    }
  });
}
```

## Scalability Considerations

### Modular Design
- **Feature-based modules**: Each major feature is self-contained
- **Service container**: `backend/services/index.ts` composes all backend services and is injected into IPC handlers
- **Plugin-style calculations**: New formulas register into `calculationEngine.ts` without touching the IPC layer
- **Interface-driven**: Shared TypeScript interfaces in `backend/models/index.ts` and `src/types/` define contracts between layers

### Database Notes (SQLite)

The application database is **SQLite**, accessed exclusively through Prisma. This keeps the desktop app fully self-contained (no external DB server), but it also means patterns common to server-grade RDBMS — such as native table partitioning — are not applicable. Typical optimizations used instead:

```sql
-- Indexes, supported by SQLite
CREATE INDEX idx_hydraulic_projects_user_id ON HydraulicProject(userId);
CREATE INDEX idx_calculations_project_id ON HydraulicCalculation(projectId);
CREATE INDEX idx_documents_project_id ON ProjectDocument(projectId);
```

For datasets that outgrow a single SQLite file, the recommended path is archiving/exporting older records rather than partitioning, since SQLite has no native `PARTITION OF` equivalent.

### Memory Management
```typescript
// Memory optimization strategies
export class MemoryManager {
  private readonly MAX_MEMORY_USAGE = 512 * 1024 * 1024; // 512MB

  async processLargeFile(filePath: string): Promise<void> {
    const stream = fs.createReadStream(filePath, { highWaterMark: 64 * 1024 });

    for await (const chunk of stream) {
      await this.processChunk(chunk);

      const usage = process.memoryUsage();
      if (usage.heapUsed > this.MAX_MEMORY_USAGE) {
        if (global.gc) {
          global.gc();
        }

        await this.sleep(100);
      }
    }
  }
}
```

## Error Handling Architecture

### Global Error Tracking

The actual implementation is a hook-based tracker wired into the Clarity analytics context (`src/components/GlobalErrorTracker.tsx` + `src/components/ClarityProvider.tsx`), rather than a class-based React error boundary:

```typescript
// src/components/GlobalErrorTracker.tsx
export function GlobalErrorTracker() {
  const { trackEvent, isReady } = useClarity();

  useEffect(() => {
    const handleError = (event: ErrorEvent) => {
      if (isReady) {
        trackEvent('js_error', {
          message: event.message,
          filename: event.filename,
          lineno: event.lineno
        });
      }
    };

    window.addEventListener('error', handleError);
    return () => window.removeEventListener('error', handleError);
  }, [isReady]);

  return null;
}
```

Critical, repeated errors are additionally tracked by `src/services/errorAlertService.ts`, which stores error metrics and can trigger desktop notifications for patterns that look critical.

### Service Error Handling
```typescript
// Service-level error handling
export abstract class BaseService {
  protected logger: Logger;

  protected async executeWithErrorHandling<T>(
    operation: () => Promise<T>,
    context: string
  ): Promise<Result<T>> {
    try {
      const result = await operation();
      return { success: true, data: result };
    } catch (error) {
      this.logger.error(`${context} failed`, { error });

      const errorType = this.classifyError(error);

      if (errorType === 'CRITICAL') {
        await this.reportCriticalError(error, context);
      }

      return {
        success: false,
        error: error.message,
        errorType,
        retryable: this.isRetryableError(error)
      };
    }
  }
}
```

## Logging

`backend/utils/logger.ts` implements a small, dependency-free logger (no `winston` or similar package). It formats messages with a timestamp, level, and service name, and gates `debug`/`info` output to development builds while always emitting `warn`/`error`:

```typescript
// backend/utils/logger.ts
const isDev = process.env.NODE_ENV !== 'production';

export enum LogLevel {
  ERROR = 'error',
  WARN = 'warn',
  INFO = 'info',
  DEBUG = 'debug',
}

class Logger {
  constructor(private serviceName: string) {}

  private format(level: LogLevel, message: string): string {
    return `[${new Date().toISOString()}] [${level.toUpperCase()}] [${this.serviceName}] ${message}`;
  }

  error(message: string, errorOrData?: unknown): void {
    console.error('❌', this.format(LogLevel.ERROR, message), errorOrData);
  }
  // info/warn/debug follow the same pattern, gated by isDev where applicable
}
```

Both the frontend and backend use a logger built around this gated pattern, so verbose `debug`/`info` logs only appear in development while warnings and errors always surface — including in production builds.

## Knowledge Base Structure (`rag-knowledge/`)

The Unified Wisdom Center indexes a curated, pre-bundled knowledge base shipped with the app:

```
rag-knowledge/
├── 000-libros-Boorie/   # Core reference library
├── hydraulics/          # Technical hydraulics documentation
├── regulations/         # Regional regulations (Mexico, Colombia, Spain, etc.)
└── best-practices/      # Industry guidelines
```

These documents can be indexed on demand from the Wisdom Center UI (`wisdom:indexFromCatalog`), in addition to user-uploaded documents processed through `wisdom:upload`.

## Deployment Architecture

### Build Process
```typescript
// Build configuration (conceptual summary of package.json scripts)
export const buildConfig = {
  frontend: {
    tool: 'vite',          // npm run build:vite
    outputDir: 'dist'
  },

  backend: {
    tool: 'tsc',            // npm run build:electron-ts (tsconfig.electron.json)
    outputDir: 'dist',
    target: 'ES2022',
    module: 'CommonJS'
  },

  distribution: {
    tool: 'electron-builder', // npm run build:app / npm run dist
    appId: 'com.boorie.app',
    platforms: ['darwin', 'win32', 'linux'],
    formats: {
      darwin: 'dmg',
      win32: 'nsis',
      linux: 'AppImage'
    },
    outputDir: 'dist-electron'
  }
};
```

### CI/CD

The repository's GitHub Actions workflow (`.github/workflows/ci.yml`) runs on pushes/PRs to `main` and `develop`, with separate jobs for lint/typecheck, frontend build, WNTR/Python tests, a cross-platform Electron build matrix, and a security audit:

```yaml
name: CI - Build and Test

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

env:
  NODE_VERSION: '20'
  PYTHON_VERSION: '3.11'

jobs:
  lint-and-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: 'npm' }
      - run: npm ci --legacy-peer-deps
      - run: npm run lint
      - run: npm run typecheck

  test-python-wntr:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with: { python-version: ${{ env.PYTHON_VERSION }} }
      - run: pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0

  build-electron:
    needs: [lint-and-typecheck, test-frontend]
    strategy:
      matrix:
        os: [macos-latest, ubuntu-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ env.NODE_VERSION }}, cache: 'npm' }
      - uses: actions/setup-python@v4
        with: { python-version: ${{ env.PYTHON_VERSION }} }
      - run: npm ci --legacy-peer-deps
      - run: npm run db:generate
      - run: npm run build:vite && npm run build:electron-ts
      - run: npx electron-builder --mac --publish never
        if: matrix.os == 'macos-latest'
      - run: npx electron-builder --linux --publish never
        if: matrix.os == 'ubuntu-latest'
      - run: npx electron-builder --win --publish never
        if: matrix.os == 'windows-latest'

  security-audit:
    runs-on: ubuntu-latest
    continue-on-error: true
    steps:
      - uses: actions/checkout@v4
      - run: npm audit --audit-level=moderate
```

Release builds with installers (DMG/NSIS/AppImage) are published as [GitHub Releases](https://github.com/Boorie-AI/boorie_cliente/releases). The current codebase is at version 1.4.2; the latest release with downloadable installers is v1.4.1.

## Related Pages

- [WNTR Integration](WNTR-Integration.md)
- [Engineering Calculations](Engineering-Calculations.md)
- [Configuration](Configuration.md)
- [Installation Guide](Installation-Guide.md)

## Additional Resources

- Product site: [boorie.es](https://www.boorie.es/)
- Source code: [github.com/Boorie-AI/boorie_cliente](https://github.com/Boorie-AI/boorie_cliente)
- Issues: [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
- Discussions: [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)
- License: MIT (see `package.json`)

This architecture provides a solid foundation for a complex desktop application with specialized engineering capabilities, while maintaining good separation of concerns, security, and scalability.
