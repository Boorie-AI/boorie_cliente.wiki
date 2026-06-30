# Integració d'Analítiques Microsoft Clarity

## Visió General

Boorie integra [Microsoft Clarity](https://clarity.microsoft.com/) per a analítiques de comportament de l'usuari, monitoratge de rendiment i seguiment d'errors. Aquesta integració proporciona perspectives sobre com els enginyers hidràulics interactuen amb l'aplicació i ajuda a prioritzar millores de l'experiència d'usuari.

La integració és opcional: si no es configura cap `VITE_CLARITY_PROJECT_ID` o es desactiva explícitament, l'aplicació funciona amb normalitat sense cap script extern carregat.

## Característiques

### Analítiques de Comportament de l'Usuari
- **Gravacions de sessió**: gravacions visuals de sessions d'usuari (servei natiu de Clarity)
- **Mapes de calor**: visualització de comportament de clics i desplaçament
- **Identificació d'usuari i etiquetes de sessió**: associació d'esdeveniments a un usuari o context concret
- **Esdeveniments personalitzats**: seguiment d'accions específiques de l'aplicació

### Monitoratge i Seguiment d'Errors
- **Errors JavaScript**: captura automàtica d'errors no gestionats (`window.onerror`)
- **Promeses no gestionades**: captura de `unhandledrejection`
- **Esdeveniments d'error personalitzats**: informe manual d'errors des de components o serveis

### Seguiment Hidràulic Especialitzat
- **Càlculs hidràulics**: ús de fórmules de càlcul (Hazen-Williams, Darcy-Weisbach, etc.)
- **Anàlisi WNTR**: ús de les anàlisis de topologia, criticitat i resiliència de xarxa
- **Operacions d'arxius**: càrrega, desat, importació i exportació d'arxius EPANET (.inp) i altres
- **Xat i ús de funcionalitats**: missatges de xat, navegació entre vistes i ús de funcionalitats (calculadora, WNTR, RAG, projectes, configuració)

## Configuració

### Variables d'Entorn

Configura-ho al teu arxiu `.env` (vegeu `.env.example`):

```env
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true
```

| Variable | Obligatòria | Valor per defecte | Descripció |
|---|---|---|---|
| `VITE_CLARITY_PROJECT_ID` | No | `ts4zpakpjj` | ID del projecte de Microsoft Clarity |
| `VITE_CLARITY_ENABLED` | No | `true` | Activa o desactiva la càrrega de l'script de Clarity |

> Si vols desactivar completament les analítiques, estableix `VITE_CLARITY_ENABLED=false`.

### Política de Seguretat de Contingut

L'aplicació defineix la CSP a `index.html`, que ha d'incloure `https://www.clarity.ms` tant a `script-src` com a `connect-src` perquè els scripts de Clarity es puguin carregar i puguin enviar dades:

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'unsafe-inline' 'unsafe-eval' blob: https://www.clarity.ms;
  connect-src 'self' https: http://localhost:* https://api.mapbox.com
    https://*.tiles.mapbox.com https://events.mapbox.com https://www.clarity.ms;
  ...
">
```

## Detalls d'Implementació

### Servei Principal

La classe `ClarityService` (`src/services/clarity.ts`) encapsula la inicialització i l'enviament d'esdeveniments a Clarity:

```typescript
// src/services/clarity.ts
class ClarityService {
  private isInitialized = false;
  private isElectron = false;

  async initialize(): Promise<void>
  trackEvent(eventName: string, properties?: Record<string, any>): void
  identify(userId: string): void
  setSessionTag(key: string, value: string): void
  getSessionUrl(): string | null
  isReady(): boolean
}
```

Quan s'inicialitza, el servei injecta dinàmicament l'script `https://www.clarity.ms/tag/{projectId}` i exposa `window.clarity` com a punt d'entrada per enviar esdeveniments.

### Integració React

#### Proveïdor de Context
```typescript
// src/components/ClarityProvider.tsx
export function ClarityProvider({ children }: ClarityProviderProps) {
  // Inicialitza el servei i exposa trackEvent, setUserId,
  // setSessionTag i getSessionUrl via context
}

export function useClarity(): ClarityContextType
```

#### Hook de Seguiment Especialitzat
```typescript
// src/hooks/useClarityTracking.ts
export function useClarityTracking() {
  // Funcions de seguiment especialitzades per a diferents característiques
}
```

### Esdeveniments de Seguiment

El hook `useClarityTracking` exposa, entre d'altres, les funcions següents (signatures reals del codi):

#### Xat
```typescript
const trackChatMessage = (
  messageType: 'user' | 'assistant',
  model?: string
) => {
  trackEvent('chat_message_sent', {
    message_type: messageType,
    model_used: model,
    timestamp: new Date().toISOString()
  });
};

const trackConversationStarted = (model?: string) => { /* ... */ };
```

#### Càlculs Hidràulics
```typescript
const trackHydraulicCalculation = (
  formulaId: string,
  formulaName: string,
  category: string,
  success: boolean,
  errorMessage?: string
) => {
  trackEvent('hydraulic_calculation', {
    formula_id: formulaId,
    formula_name: formulaName,
    category,
    success,
    error_message: errorMessage,
    timestamp: new Date().toISOString()
  });
};
```

#### Anàlisi WNTR
```typescript
const trackWNTRAnalysis = (
  analysisType: 'topology' | 'criticality' | 'resilience',
  success: boolean,
  networkName?: string,
  errorMessage?: string
) => {
  trackEvent('wntr_analysis', {
    analysis_type: analysisType,
    success,
    network_name: networkName,
    error_message: errorMessage,
    timestamp: new Date().toISOString()
  });
};
```

#### Operacions d'Arxius
```typescript
const trackFileOperation = (
  operation: 'load' | 'save' | 'export' | 'import',
  fileType: 'inp' | 'json' | 'pdf' | 'csv',
  success: boolean,
  errorMessage?: string
) => {
  trackEvent('file_operation', {
    operation,
    file_type: fileType,
    success,
    error_message: errorMessage,
    timestamp: new Date().toISOString()
  });
};
```

#### Altres Funcions Disponibles
El hook també inclou `trackNavigation(fromView, toView)`, `trackFeatureUsage(feature, action, details?)` (per a `calculator`, `wntr`, `chat`, `rag`, `projects`, `settings`), `trackError(errorType, errorMessage, context?)`, `trackPerformance(operation, duration, success)`, `trackUserSession(sessionType, duration?)` i `trackSettingsChange(setting, oldValue, newValue)`.

### Seguiment d'Errors

#### Manejador Global d'Errors
```typescript
// src/components/GlobalErrorTracker.tsx
export function GlobalErrorTracker() {
  const { trackEvent, isReady } = useClarity();

  useEffect(() => {
    const handleError = (event: ErrorEvent) => {
      if (isReady) {
        trackEvent('error_occurred', {
          error_type: 'javascript',
          error_message: event.message,
          filename: event.filename,
          lineno: event.lineno,
          colno: event.colno,
          stack: event.error?.stack,
          source: 'global_error_handler'
        });
      }
    };

    const handleUnhandledRejection = (event: PromiseRejectionEvent) => {
      const reason = event.reason;
      if (isReady) {
        trackEvent('error_occurred', {
          error_type: 'javascript',
          error_message: reason instanceof Error ? reason.message : String(reason),
          type: 'unhandled_promise_rejection',
          reason: String(reason),
          stack: reason instanceof Error ? reason.stack : undefined,
          source: 'global_rejection_handler'
        });
      }
    };

    window.addEventListener('error', handleError);
    window.addEventListener('unhandledrejection', handleUnhandledRejection);

    return () => {
      window.removeEventListener('error', handleError);
      window.removeEventListener('unhandledrejection', handleUnhandledRejection);
    };
  }, [trackEvent, isReady]);

  return null;
}
```

## Privacitat de Dades

### Recopilació de Dades
- **Sense PII intencional**: l'aplicació no envia explícitament dades d'identificació personal als esdeveniments propis (noms, correus, etc.)
- **Consentiment**: les analítiques es poden desactivar completament establint `VITE_CLARITY_ENABLED=false`
- Com a servei extern, Microsoft Clarity aplica la seva pròpia política de privacitat i retenció de dades; consulta la [documentació oficial de Clarity](https://learn.microsoft.com/en-us/clarity/) per als detalls de tractament de dades de gravacions de sessió i mapes de calor.

### Tipus de Dades Recopilades
- Patrons d'ús de l'aplicació (navegació, ús de funcionalitats)
- Esdeveniments de càlculs hidràulics i anàlisi WNTR (tipus, èxit/error, sense dades sensibles del projecte)
- Errors JavaScript i rebutjos de promeses no gestionats
- Interaccions d'interfície d'usuari capturades pel propi Clarity (gravacions, mapes de calor)

## Depuració i Desenvolupament

### Panell de Depuració
El component `src/components/ClarityDebugPanel.tsx` proporciona una interfície per provar la integració de Clarity durant el desenvolupament, disparant esdeveniments d'exemple.

### Esdeveniments de Prova
```typescript
// Exemple d'ús conjunt de les funcions de seguiment
const testAllTracking = () => {
  trackHydraulicCalculation('hazen-williams', 'Hazen-Williams', 'pipe-sizing', true);
  trackWNTRAnalysis('topology', true, 'network.inp');
  trackChatMessage('user', 'gpt-4o');
  trackFileOperation('load', 'inp', true);
};
```

## Consideracions de Rendiment

- L'script de Clarity es carrega de forma asíncrona i no bloqueja l'inici de l'aplicació.
- Si la inicialització falla (per exemple per CSP massa restrictiva o sense connexió), el servei degrada de forma silenciosa: `trackEvent` i la resta de mètodes simplement no fan res si `isInitialized` és `false` o `window.clarity` no existeix.

## Solució de Problemes

### Problemes Comuns

1. **Scripts bloquejats per CSP**
   - Assegura't que la CSP a `index.html` inclou `https://www.clarity.ms` tant a `script-src` com a `connect-src`.
   - Revisa la consola del navegador (DevTools) per a violacions de CSP.

2. **Els esdeveniments no apareixen al dashboard de Clarity**
   - Verifica `VITE_CLARITY_PROJECT_ID` i `VITE_CLARITY_ENABLED` a `.env`.
   - Comprova la connectivitat de xarxa i que `window.clarity` existeixi a la consola del navegador.
   - Recorda que Clarity pot trigar uns minuts a mostrar dades noves al dashboard.

3. **Vull desactivar les analítiques completament**
   - Estableix `VITE_CLARITY_ENABLED=false` a `.env` i reinicia l'aplicació.

### Passos de Depuració

1. Verifica les variables d'entorn (`VITE_CLARITY_PROJECT_ID`, `VITE_CLARITY_ENABLED`).
2. Verifica la configuració CSP a `index.html`.
3. Monitora la consola del navegador per a errors d'inicialització.
4. Prova amb el panell de depuració (`ClarityDebugPanel`).

## Millors Pràctiques

### Nomenclatura d'Esdeveniments
- Usa convencions de nomenclatura consistents (`snake_case`, com a la resta del codi).
- Inclou context rellevant a les propietats de l'esdeveniment.

### Propietats Personalitzades
- Inclou metadades significatives (tipus, èxit/error, marca de temps).
- Evita incloure informació sensible del projecte o de l'usuari.

### Rendiment
- Segueix només esdeveniments significatius per a l'anàlisi d'ús.
- Evita una freqüència excessiva d'esdeveniments.

## Veure També

- [Documentació Microsoft Clarity](https://learn.microsoft.com/en-us/clarity/)
- [Integració WNTR](Integracio-WNTR-CA.md)
- [Integració amb IA](Integracio-IA-CA.md)
- [Configuració](Configuracio-CA.md)
