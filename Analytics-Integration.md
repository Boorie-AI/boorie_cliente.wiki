# Microsoft Clarity Analytics Integration

## Overview

Boorie integrates [Microsoft Clarity](https://clarity.microsoft.com/) for user behavior analytics, performance monitoring, and error tracking. This is the only analytics tool used in the application — there is no Google Analytics, Segment, Mixpanel, Sentry, or similar service integrated. This page describes how the integration is actually implemented in the current codebase (v1.4.2), based on `src/services/clarity.ts`, `src/components/ClarityProvider.tsx`, `src/hooks/useClarityTracking.ts`, and related files.

## Features

### User Behavior Analytics
- **Session Recordings**: Visual recordings of user sessions (provided by Clarity itself, not custom code)
- **Heatmaps**: Click and scroll behavior visualization
- **Custom Events**: Application-specific events sent via `window.clarity("event", ...)`
- **Session Tags**: Custom key/value tags attached to a session (e.g. `app_type`, `platform`)

### Performance Monitoring
- **Custom Performance Events**: The `trackPerformance` helper in `useClarityTracking` records operation duration in milliseconds for arbitrary operations
- **Clarity Dashboard Metrics**: Page/script load and rendering metrics collected natively by the Clarity tag

### Error Tracking
- **JavaScript Errors**: Captured via a global `window.addEventListener('error', ...)` handler
- **Unhandled Promise Rejections**: Captured via `window.addEventListener('unhandledrejection', ...)`
- **Custom Error Events**: Manual error reporting via `trackError()` from `useClarityTracking`

### Specialized Hydraulic Tracking
- **Calculation Events**: Track hydraulic calculation usage (`trackHydraulicCalculation`)
- **WNTR Operations**: Monitor water network analysis runs (`trackWNTRAnalysis`)
- **File Operations**: Track file load/save/import/export actions (`trackFileOperation`)
- **Chat Interactions**: Track chat messages and conversation starts (`trackChatMessage`, `trackConversationStarted`)
- **Feature Usage / Navigation / Settings Changes**: Generic helpers for broader UI telemetry (`trackFeatureUsage`, `trackNavigation`, `trackSettingsChange`, `trackUserSession`)

## Configuration

### Environment Setup

Add the following to your `.env` file (see `.env.example`):

```env
# Microsoft Clarity Analytics (Optional)
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true
```

- `VITE_CLARITY_PROJECT_ID` — Clarity project ID. Defaults to `ts4zpakpjj` (Boorie's own Clarity project) if not overridden.
- `VITE_CLARITY_ENABLED` — Set to `false` to disable Clarity entirely. Defaults to `true`. The service reads this with a strict string comparison (`=== 'true'`), so any value other than the literal string `"true"` disables tracking.

Both variables are declared in `src/types/declarations.d.ts` on the `ImportMeta.env` interface so they are type-checked across the frontend.

If either the project ID is empty or `VITE_CLARITY_ENABLED` is not `"true"`, `ClarityService.initialize()` returns immediately without loading the Clarity script.

### Content Security Policy

The CSP is defined in `index.html` and explicitly allowlists the Clarity domain for both script loading and outbound connections:

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'unsafe-inline' 'unsafe-eval' blob: https://www.clarity.ms;
  worker-src 'self' blob:;
  child-src 'self' blob:;
  style-src 'self' 'unsafe-inline' https://api.mapbox.com;
  img-src 'self' data: https: blob:;
  connect-src 'self' https: http://localhost:* https://api.mapbox.com https://*.tiles.mapbox.com https://events.mapbox.com https://www.clarity.ms;
">
```

Note the policy also allowlists Mapbox endpoints (used by the network visualization map), which is unrelated to Clarity but lives in the same CSP block.

## Implementation Details

### Core Service

The `ClarityService` class (`src/services/clarity.ts`) handles initialization and event dispatch:

```typescript
// src/services/clarity.ts
class ClarityService {
  private config: ClarityConfig;       // { projectId, enabled }
  private isInitialized = false;
  private isElectron = false;          // detected via window.electronAPI

  async initialize(): Promise<void>
  trackEvent(eventName: string, properties?: Record<string, any>): void
  setUserId(userId: string): void
  setSessionTag(key: string, value: string): void
  getSessionUrl(): string | null
  isReady(): boolean
  getConfig(): ClarityConfig
}

export const clarityService = new ClarityService();
```

The service detects whether it is running inside Electron (`typeof window.electronAPI !== 'undefined'`) and uses a slightly different script-injection path for each environment:

- **Web** (`initializeInWeb`): uses the standard Clarity bootstrap snippet that defines `window.clarity` and injects an async `<script>` tag.
- **Electron** (`initializeInElectron`): creates the `<script>` element manually (`https://www.clarity.ms/tag/<projectId>`) and waits for `onload` before calling `window.clarity("init", projectId)`, with a manual fallback that defines `window.clarity` if the global wasn't set by the script.

`getSessionUrl()` does not return an actual Clarity session-recording URL — Clarity does not expose this via its public API. It returns a static link to the project's dashboard (`https://clarity.microsoft.com/dashboard/project/<projectId>`), intended only for convenience in the debug panel.

### React Integration

#### Provider Setup
```typescript
// src/components/ClarityProvider.tsx
export function ClarityProvider({ children }: ClarityProviderProps) {
  // Calls clarityService.initialize() on mount, exposes
  // { isReady, trackEvent, setUserId, setSessionTag, getSessionUrl }
  // via React context, and sets session tags app_type/app_name/platform
  // plus an 'app_started' event once the service is ready.
}

export function useClarity(): ClarityContextType
export function withClarityTracking<P>(Component, pageName: string)
export function ClarityEventTracker({ event, properties, children, trigger })
```

`ClarityProvider` wraps the app in `src/main.tsx`:

```typescript
// src/main.tsx
<ClarityProvider>
  <App />
</ClarityProvider>
```

#### Hook Usage
```typescript
// src/hooks/useClarityTracking.ts
export function useClarityTracking() {
  // Wraps useClarity() and exposes specialized tracking functions
  // for chat, hydraulic calculations, WNTR analysis, file operations,
  // navigation, feature usage, errors, performance and settings changes.
}
```

### Tracking Events (actual signatures)

These reflect the real function signatures in `src/hooks/useClarityTracking.ts`:

#### Hydraulic Calculations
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

`HydraulicCalculator.tsx` also fires a separate raw event (`hydraulic_calculation_started`) directly through `useClarity().trackEvent`, independent of the `useClarityTracking` helper.

#### WNTR Analysis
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

#### Chat Interactions
```typescript
const trackChatMessage = (messageType: 'user' | 'assistant', model?: string) => {
  trackEvent('chat_message_sent', {
    message_type: messageType,
    model_used: model,
    timestamp: new Date().toISOString()
  });
};

const trackConversationStarted = (model?: string) => {
  trackEvent('conversation_started', {
    model_used: model,
    timestamp: new Date().toISOString()
  });
};
```

#### File Operations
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

There is currently no dedicated `trackProjectAction` helper for create/update/delete/load project events — project management actions are not yet wired into the Clarity tracking layer. If you need this, follow the pattern of the existing specialized functions in `useClarityTracking.ts`.

### Error Tracking

Boorie has **two parallel implementations** of global error tracking, which is worth knowing if you're debugging duplicate events:

1. **`GlobalErrorTracker` component** (`src/components/GlobalErrorTracker.tsx`) — mounted in `src/App.tsx`, uses `useClarity()` from context and sends `error_occurred` events for both `window.onerror` and `unhandledrejection`.
2. **`useGlobalErrorTracking` hook** (`src/hooks/useGlobalErrorTracking.ts`) — calls `clarityService` directly (bypassing React context) and additionally reports into `errorAlertService` for in-app pattern detection/alerting, before also sending an `error_occurred` event to Clarity.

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
      // ... builds errorMessage/errorStack from event.reason ...
      if (isReady) {
        trackEvent('error_occurred', {
          error_type: 'javascript',
          error_message: errorMessage,
          type: 'unhandled_promise_rejection',
          reason: String(reason),
          stack: errorStack,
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

## Integration Points

### Main Application
`ClarityProvider` is mounted at the very top of the React tree in `src/main.tsx`:

```typescript
// src/main.tsx
ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <ClarityProvider>
      <App />
    </ClarityProvider>
  </React.StrictMode>,
)
```

`GlobalErrorTracker` is **not** in `main.tsx` — it is mounted separately inside `src/App.tsx`, where it can still access the Clarity context because `App` renders as a child of `ClarityProvider`.

### Component Integration
Several feature components call `useClarity()` (or `useClarityTracking()`) directly, including `src/components/chat/ChatLayout.tsx`, `src/components/hydraulic/HydraulicCalculator.tsx`, and `src/components/hydraulic/WNTRMainInterface.tsx`. Example pattern:

```typescript
function HydraulicCalculator() {
  const { trackEvent, isReady: clarityReady } = useClarity();

  const handleCalculate = async () => {
    if (clarityReady) {
      trackEvent('hydraulic_calculation_started', {
        formula_id: selectedFormula.id,
        formula_name: selectedFormula.name,
        category: selectedFormula.category
      });
    }
    // ... perform calculation ...
  };
}
```

## Data Privacy and Compliance

### Data Collection
- **No PII by design**: The custom event payloads sent from the application code do not include names, emails, or other directly identifying fields — only operational metadata (formula IDs, calculation success flags, error messages, durations, etc.)
- **No in-app opt-out toggle**: There is currently no settings UI in Boorie to disable analytics at runtime. The only way to disable Clarity is to set `VITE_CLARITY_ENABLED=false` in the `.env` file before building/running the application — this is a build/runtime configuration decision, not a per-user preference.
- **Clarity's own collection**: Microsoft Clarity independently collects session recordings, heatmaps, and standard telemetry per its own product behavior; review [Microsoft's Clarity documentation](https://learn.microsoft.com/en-us/clarity/) for what it collects natively and how to configure data handling at the project level in the Clarity dashboard.

### Data Retention
- Microsoft Clarity retains data according to its own retention policy, configurable from the Clarity project dashboard (not from Boorie's code).
- Session recordings can be disabled or limited from the Clarity dashboard settings for the project.

## Debug and Development

### Debug Panel
`src/components/ClarityDebugPanel.tsx` renders a floating panel (bottom-right) with buttons to fire test events, only when `import.meta.env.PROD` is falsy (i.e. development builds):

```typescript
// src/components/ClarityDebugPanel.tsx
export function ClarityDebugPanel() {
  const { isReady, getSessionUrl } = useClarity();
  const { trackEvent, trackFeatureUsage, trackError, trackPerformance } = useClarityTracking();

  if (import.meta.env.PROD) {
    return null;
  }

  // Buttons: Test Event, Test Feature, Test Error, Test Perf
  // Shows current VITE_CLARITY_PROJECT_ID and a link to the Clarity dashboard
}
```

### Testing Events
```typescript
trackEvent('debug_test_event', {
  test_type: 'manual_trigger',
  trigger_time: new Date().toISOString()
});
```

## Performance Considerations

- The Clarity tag script is loaded asynchronously (`async`/`defer`) in both the web and Electron initialization paths, so it does not block initial render.
- If `initialize()` fails (network error, CSP block, etc.) it is caught and logged via `logger.error`; the rest of the app continues to function normally — Clarity failures are non-fatal.
- All `trackEvent`/`setUserId`/`setSessionTag` calls are no-ops (with a `logger.warn`) until `clarityService.isReady()` is true, so calling them before initialization completes is safe.

## Troubleshooting

### Common Issues

1. **Scripts Blocked by CSP**
   - Confirm `index.html`'s CSP still includes `https://www.clarity.ms` in both `script-src` and `connect-src`.
   - Check the browser/DevTools console for CSP violation errors.

2. **Events Not Appearing in the Clarity Dashboard**
   - Verify `VITE_CLARITY_PROJECT_ID` and `VITE_CLARITY_ENABLED=true` are set in `.env` and that the app was rebuilt/restarted after changing them (Vite env vars are inlined at build time).
   - Confirm `clarityService.isReady()` is `true` — events fired before initialization completes are silently dropped (with a console warning).
   - Note Clarity's dashboard can take some time to surface new sessions/events; this is a Clarity-side latency, not a Boorie bug.

3. **Duplicate Error Events**
   - Because both `GlobalErrorTracker` (in `App.tsx`) and `useGlobalErrorTracking` (if also invoked somewhere) attach `window.onerror`/`unhandledrejection` listeners, double-check which one(s) are actually mounted if you see duplicate `error_occurred` events.

### Debugging Steps

1. Check `.env` for `VITE_CLARITY_PROJECT_ID` / `VITE_CLARITY_ENABLED`.
2. Verify the CSP block in `index.html`.
3. Open DevTools console and look for `Clarity not initialized` warnings or CSP violations.
4. Use `ClarityDebugPanel` (development builds only) to fire test events and check `isReady`.
5. Confirm outbound requests to `clarity.ms` succeed in the Network tab.

## Best Practices

### Event Naming
- Reuse the existing event names (`hydraulic_calculation`, `wntr_analysis`, `chat_message_sent`, `file_operation`, `error_occurred`, etc.) instead of inventing new ones for the same concept.
- Keep event names snake_case to match the existing convention.

### Custom Properties
- Avoid sending raw user input, file contents, or anything that could contain sensitive project data — only send identifiers, types, and success/failure flags, consistent with current usage.
- Always include a `timestamp` for consistency with existing tracking calls (most helpers already do this).

### Performance
- Track meaningful events only — avoid firing high-frequency events (e.g. on every keystroke).
- Guard every `trackEvent` call with the `isReady` flag, as all existing call sites do.

## See Also

- [Architecture Overview](Architecture-Overview)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Microsoft Clarity Documentation](https://learn.microsoft.com/en-us/clarity/)
