# Visió General de l'Arquitectura

## Arquitectura del Sistema

Boorie està construït com una aplicació Electron moderna amb un frontend React, un backend TypeScript i integració Python per a anàlisi hidràulica. L'arquitectura està dissenyada per a escalabilitat, mantenibilitat i fluxos de treball especialitzats d'enginyeria hidràulica.

## Arquitectura d'Alt Nivell

```
┌─────────────────────────────────────────────────────────┐
│                 Interfície d'Usuari                       │
│               (React + TypeScript)                        │
└─────────────────────┬───────────────────────────────────┘
                      │
                      │ Comunicació IPC
                      │
┌─────────────────────▼───────────────────────────────────┐
│             Procés Principal Electron                     │
│               (TypeScript + Node.js)                      │
├─────────────────────┬───────────────────────────────────┤
│                     │                                    │
│   ┌─────────────────▼────────┐  ┌──────────────────────┐│
│   │   Serveis Backend        │  │  Serveis Python       ││
│   │  (BD, AI, Xat)           │  │  (WNTR, Anàlisi)     ││
│   └──────────────────────────┘  └──────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

## Pila Tecnològica

### Capa Frontend
- **React 18** (^18.2.0): Biblioteca UI moderna amb hooks i característiques concurrents
- **TypeScript** (^5.3.3): Seguretat de tipus i experiència de desenvolupador millorada
- **Vite** (^8.0.16): Eina de compilació ràpida i servidor de desenvolupament
- **TailwindCSS** (^3.4.1): Framework CSS basat en utilitats
- **Zustand** (^4.5.0): Gestió d'estat lleugera
- **Radix UI**: Primitius de components accessibles
- **Framer Motion**: Biblioteca d'animacions
- **i18next** (^25.2.1): Internacionalització (anglès, espanyol, català)

### Capa Backend
- **Electron** (^42.3.3): Framework d'escriptori multiplataforma
- **Node.js**: Runtime JavaScript per a serveis backend
- **TypeScript**: Seguretat de tipus i consistència al backend
- **Prisma ORM** (6.12.0): Kit d'eines de base de dades i constructor de consultes
- **SQLite**: Base de dades embeguda per a emmagatzematge local. La connexió es configura amb la variable `DATABASE_URL` a `.env`, normalment com a ruta a un fitxer local (p. ex. `file:./dev.db`)

### Capa d'Integració
- **Python 3.10 – 3.13**: Anàlisi hidràulica i integració WNTR
- **WNTR** (>=0.5.0): Water Network Tool for Resilience
- **NumPy/SciPy/pandas/networkx**: Biblioteques de computació científica
- **Matplotlib**: Gràfics i visualització

### Serveis Externs
- **Proveïdors AI**: OpenAI, Anthropic, Google, OpenRouter, Ollama
- **Analítiques**: Microsoft Clarity per a seguiment d'ús (`VITE_CLARITY_PROJECT_ID`, `VITE_CLARITY_ENABLED`)
- **Mapes**: Mapbox (mapbox-gl ^3.15.0) per a visualització geogràfica
- **Visualització de xarxes**: vis-network (^10.0.2) per a diagrames de xarxa hidràulica

## Arquitectura Detallada

### Arquitectura del Frontend

```
src/
├── components/           # Components React
│   ├── ui/              # Components UI reutilitzables
│   ├── chat/            # Components d'interfície de xat
│   ├── hydraulic/       # Components específics d'enginyeria
│   └── wisdom/          # Unified Wisdom Center (gestió de coneixement)
├── services/            # Serveis del frontend
│   ├── database/        # Interfícies de base de dades
│   ├── chat/            # Lògica de xat
│   ├── auth/            # Autenticació
│   ├── ai/              # Integració amb proveïdors AI
│   ├── hydraulic/       # Serveis d'enginyeria hidràulica
│   └── clarity.ts       # Servei d'analítiques
├── stores/              # Gestió d'estat (Zustand)
│   ├── authStore.ts         # Estat d'autenticació
│   ├── chatStore.ts         # Converses de xat
│   ├── aiConfigStore.ts     # Configuració de proveïdors AI
│   ├── appStore.ts          # Estat general de l'aplicació i projectes hidràulics
│   ├── projectStore.ts      # Estat de gestió de projectes
│   ├── wntrStore.ts         # Estat d'operacions WNTR i anàlisi de xarxa
│   └── preferencesStore.ts  # Preferències de l'usuari (tema, idioma)
├── types/               # Definicions TypeScript
└── hooks/               # Hooks React personalitzats
```

### Arquitectura del Backend

```
backend/
├── models/              # Models de dades
├── services/            # Serveis de lògica de negoci
│   ├── database.service.ts      # Operacions de base de dades
│   ├── conversation.service.ts  # Gestió de xat
│   ├── aiProvider.service.ts    # Integració AI
│   ├── embedding.service.ts     # Embeddings per a RAG
│   ├── langChainRAG.service.ts  # Pipeline RAG agèntic
│   ├── milvus.service.ts        # Cerca vectorial (Milvus)
│   ├── guardrails/              # Validació i seguretat de respostes AI
│   └── hydraulic/               # Serveis d'enginyeria hidràulica
│       ├── contextProcessor.ts
│       ├── ragService.ts
│       ├── hybridSearch.ts
│       ├── calculationEngine.ts
│       ├── calculatorWrapper.ts
│       ├── analysisService.ts
│       ├── simulationService.ts
│       ├── networkRepository.ts
│       ├── reportService.ts
│       ├── wntrService.py
│       ├── wntr_analysis_service.py
│       ├── wntr_simulation_service.py
│       └── wntrWrapper.ts
└── utils/               # Funcions utilitàries (incloent el logger)
```

### Arquitectura d'Electron

```
electron/
├── main.ts              # Punt d'entrada del procés principal
├── preload.ts           # Script preload per a IPC
├── handlers/            # Manejadors IPC, organitzats per domini
│   ├── index.ts
│   ├── auth.handler.ts
│   ├── chat.handler.ts
│   ├── conversation.handler.ts
│   ├── database.handler.ts
│   ├── document.handler.ts          # Unified Wisdom Center (wisdom:*)
│   ├── agenticRAG.handler.ts
│   ├── aiProvider.handler.ts
│   ├── guardrails.handler.ts
│   ├── hydraulic.handler.ts
│   ├── milvus.handler.ts
│   ├── networkRepository.handler.ts
│   ├── setup.handler.ts
│   └── wntr.handler.ts
└── services/             # Serveis del sistema
    ├── auth/             # OAuth2 (Google, Microsoft) i gestió de tokens
    │   ├── google.auth.service.ts
    │   ├── microsoft.auth.service.ts
    │   ├── oauth.callback.server.ts
    │   ├── oauth.window.manager.ts
    │   └── token.refresh.service.ts
    └── security/
        └── token.security.service.ts   # Encriptació de tokens via safeStorage d'Electron
```

## Flux de Dades

### 1. Capa d'Interfície d'Usuari
```typescript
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

### 2. Comunicació IPC

Tota la comunicació entre el renderer i el procés principal passa per `electron/preload.ts`, que exposa una API tipada via `contextBridge`. Alguns exemples reals de canals registrats als handlers (`electron/handlers/*.ts`):

```typescript
// Exemples de canals IPC reals registrats al procés principal
ipcMain.handle('hydraulic:create-project', async (_, projectData) => { /* ... */ });
ipcMain.handle('hydraulic:get-project', async (_, projectId) => { /* ... */ });
ipcMain.handle('hydraulic:calculate', async (_, formulaId, inputs) => { /* ... */ });
ipcMain.handle('wntr:load-inp-file', async () => { /* ... */ });
ipcMain.handle('wntr:run-simulation', async (event, options) => { /* ... */ });
ipcMain.handle('db-get-setting', async (event, key) => { /* ... */ });
```

El `preload.ts` exposa aquestes crides com a mètodes de `window.electronAPI`, mantenint el `contextIsolation` actiu i sense exposar Node.js directament al renderer.

## Arquitectura de Seguretat

### Aïllament de Processos
- Aïllament de context (`contextIsolation`) habilitat
- Sense accés directe a Node.js al renderer
- Sense `eval()` ni execució de codi insegur
- Comunicació exclusivament via IPC tipat

### Encriptació de Dades

Les credencials d'autenticació (tokens OAuth de Google/Microsoft) s'encripten mitjançant `safeStorage`, l'API d'encriptació a nivell de sistema operatiu d'Electron, gestionada per `TokenSecurityService` (`electron/services/security/token.security.service.ts`):

```typescript
export class TokenSecurityService {
  private isEncryptionAvailable: boolean;

  constructor() {
    // safeStorage requereix que l'usuari hagi iniciat sessió al SO
    this.isEncryptionAvailable = safeStorage.isEncryptionAvailable();
  }

  async encryptToken(token: string): Promise<string> {
    // Encriptació via safeStorage quan està disponible,
    // amb fallback a codificació bàsica si no ho està
  }
}
```

## Arquitectura de Rendiment

### Estratègia de Caché
- Caché multinivell per a resultats de RAG i embeddings
- Invalidació en canvis de document o reindexació

### Processament en Segon Pla
- Les operacions WNTR (simulacions, anàlisi de xarxa) s'executen com a processos fill de Python, comunicats amb el procés principal d'Electron via JSON
- Indicadors de progrés per a operacions llargues (simulacions, indexació massiva de documents)

## Consideracions d'Escalabilitat

### Disseny Modular
- **Mòduls basats en característiques**: Cada característica principal (xat, hidràulica, Wisdom Center, WNTR) té els seus propis handlers, serveis i stores
- **Orientat a serveis**: Clara separació entre `backend/services/` (lògica de negoci) i `electron/handlers/` (exposició IPC)
- **Dirigit per interfícies**: Tipus compartits a `src/types/` (p. ex. `hydraulic.ts`)

### Esquema de Base de Dades
Models principals definits a `prisma/schema.prisma` (motor SQLite): `Conversation`, `Message`, `AIProvider`, `AIModel`, `Document`/`DocumentChunk` (Wisdom Center), `HydraulicProject`, `HydraulicCalculation`, `ProjectDocument`, `ProjectTeamMember`, `HydraulicKnowledge`/`KnowledgeChunk`, `HydraulicComponent`, `HydraulicNetwork`, entre d'altres.

## Arquitectura de Desplegament

```typescript
export const buildConfig = {
  frontend: { tool: 'vite', outputDir: 'dist' },
  backend: { tool: 'tsc', outputDir: 'dist-electron' },
  distribution: {
    tool: 'electron-builder',
    appId: 'com.boorie.app',
    platforms: ['darwin', 'win32', 'linux'],
    formats: { darwin: 'dmg', win32: 'nsis', linux: 'AppImage' }
  }
};
```

Aquesta arquitectura proporciona una base sòlida per a una aplicació d'escriptori complexa amb capacitats especialitzades d'enginyeria, mentre manté una bona separació de responsabilitats, seguretat i escalabilitat.

## Pàgines relacionades

- [Integració WNTR](Integracio-WNTR-CA.md)
- [Càlculs d'Enginyeria](Calculs-Enginyeria-CA.md)
- [Configuració](Configuracio-CA.md)
- [Guia d'Instal·lació](Guia-Installacio-CA.md)
