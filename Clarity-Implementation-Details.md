# Microsoft Clarity — Implementation Details

This page supplements the "Analytics-Integration" wiki page with lower-level implementation details verified directly against the current source code: the real event catalog, the actual file inventory, the exact Content Security Policy, and two pieces of dead/unwired code worth knowing about if you're picking up this area.

## File Inventory

| File | Role |
|---|---|
| `src/services/clarity.ts` | `ClarityService` singleton — script injection, init, `trackEvent`, `setUserId`, `setSessionTag`, `getSessionUrl`, `isReady` |
| `src/components/ClarityProvider.tsx` | React context provider; `useClarity()` hook; `withClarityTracking()` HOC; `ClarityEventTracker` component |
| `src/hooks/useClarityTracking.ts` | Higher-level, Boorie-specific tracking functions (see event catalog below) |
| `src/hooks/useGlobalErrorTracking.ts` | Hook that wires `window.onerror` / `unhandledrejection` into Clarity — **see "Known Gaps" below** |
| `src/components/ClarityDebugPanel.tsx` | Dev-only floating debug panel with test buttons — **see "Known Gaps" below** |
| `src/services/errorAlertService.ts` | Separate "TECH-4" critical-error-alerting service; tracks error frequency patterns and can trigger desktop notifications; also forwards into Clarity |
| `src/main.tsx` | Wraps the app in `<ClarityProvider>` |
| `index.html` | Content Security Policy allow-listing `https://www.clarity.ms` |

## Real Event Catalog (`useClarityTracking.ts`)

The Clarity event names actually fired by Boorie's tracking hook, with their real parameter shapes, are:

| Event name | Function | Key properties |
|---|---|---|
| `chat_message_sent` | `trackChatMessage(messageType, model?)` | `message_type`, `model_used` |
| `conversation_started` | `trackConversationStarted(model?)` | `model_used` |
| `hydraulic_calculation` | `trackHydraulicCalculation(formulaId, formulaName, category, success, errorMessage?)` | `formula_id`, `formula_name`, `category`, `success`, `error_message` |
| `wntr_analysis` | `trackWNTRAnalysis(analysisType, success, networkName?, errorMessage?)` | `analysis_type` (`topology`/`criticality`/`resilience`), `success`, `network_name` |
| `file_operation` | `trackFileOperation(operation, fileType, success, errorMessage?)` | `operation` (`load`/`save`/`export`/`import`), `file_type` (`inp`/`json`/`pdf`/`csv`) |
| `navigation` | `trackNavigation(fromView, toView)` | `from_view`, `to_view` |
| `feature_usage` | `trackFeatureUsage(feature, action, details?)` | `feature` (`calculator`/`wntr`/`chat`/`rag`/`projects`/`settings`), `action` (`open`/`close`/`use`/`configure`) |
| `error_occurred` | `trackError(errorType, errorMessage, context?)` | `error_type` (`javascript`/`network`/`calculation`/`file`/`wntr`) |
| `performance_metric` | `trackPerformance(operation, duration, success)` | `operation`, `duration_ms`, `success` |
| `user_session` | `trackUserSession(sessionType, duration?)` | `session_type` (`start`/`end`), `duration_minutes` |
| `settings_changed` | `trackSettingsChange(setting, oldValue, newValue)` | `setting_name`, `old_value`, `new_value` |
| `page_view` | `withClarityTracking()` HOC | `page` — fired automatically when a component wrapped with the HOC mounts |
| *(custom)* | `trackCustomEvent(eventName, properties?)` (exposed as `trackEvent`) | always stamps `timestamp`, `app_version`, `user_agent` |

Every call is also gated on `isReady` (the value returned by `useClarity()`), so nothing is sent before Clarity has actually finished initializing.

### Session Initialization

`ClarityProvider` sets these session tags immediately after a successful `clarityService.initialize()`, and fires one startup event:

- Session tags: `app_type: "electron"`, `app_name: "boorie"`, `platform: navigator.platform`
- Event: `app_started` with `{ timestamp, version }`

### Composable Tracking Primitives

Two additional primitives are exported from `ClarityProvider.tsx` and aren't covered elsewhere:

- **`withClarityTracking(Component, pageName)`** — a higher-order component that fires a `page_view` event automatically when the wrapped component mounts.
- **`<ClarityEventTracker event="..." properties={...} trigger="click"|"hover"|"focus">`** — a wrapper component that fires a named event on a DOM interaction without any manual `useEffect`/handler wiring.

## Exact Content Security Policy

The real CSP shipped in `index.html` (not a simplified illustrative version) is:

```
default-src 'self';
script-src 'self' 'unsafe-inline' 'unsafe-eval' blob: https://www.clarity.ms;
worker-src 'self' blob:;
child-src 'self' blob:;
style-src 'self' 'unsafe-inline' https://api.mapbox.com;
img-src 'self' data: https: blob:;
connect-src 'self' https: http://localhost:* https://api.mapbox.com https://*.tiles.mapbox.com https://events.mapbox.com https://www.clarity.ms;
```

Note it also allow-lists Mapbox tile/event endpoints (`api.mapbox.com`, `*.tiles.mapbox.com`, `events.mapbox.com`) and `http://localhost:*` for local IPC/dev traffic — both are needed for Clarity's CSP entries to coexist with the rest of the app, not just analytics.

## Electron-Specific Initialization

`ClarityService.initialize()` branches on whether `window.electronAPI` is defined to decide between two script-loading strategies:

- **Web**: uses the standard Clarity snippet (inline IIFE that creates the `window.clarity` queue and injects the `<script>` tag)
- **Electron**: builds the `<script>` element manually with `async`/`defer`, attaches `onload`/`onerror` handlers, and falls back to manually constructing the `window.clarity` queue function if the script's own bootstrap didn't run before `onload` fired — this avoids relying on inline script execution timing differences inside the Electron renderer's CSP-restricted context.

## Known Gaps (Code Exists but Isn't Wired Up)

Verified against the current codebase — these two pieces exist as standalone files but are **not currently imported anywhere** in `src/main.tsx` or `src/App.tsx`:

- **`useGlobalErrorTracking()`** (`src/hooks/useGlobalErrorTracking.ts`) — would attach `window.addEventListener('error', ...)` and `unhandledrejection` listeners that forward into both `clarityService.trackEvent('error_occurred', ...)` and `errorAlertService.trackError(...)` (the latter does pattern-based critical-error detection with a 5-errors-per-minute threshold, intended to trigger desktop notifications). Right now nothing in the app calls this hook, so this global capture path is effectively inactive.
- **`ClarityDebugPanel`** (`src/components/ClarityDebugPanel.tsx`) — a development-only floating panel (self-disables via `import.meta.env.PROD`) with buttons to fire test events (`debug_test_event`, feature usage, error, performance) and a link to the Clarity dashboard. It is not currently mounted by `App.tsx`.

If you're working on analytics, wiring these back in (or removing them if intentionally deprecated) is worth doing as a small follow-up — they're functionally complete, just orphaned.

## Configuration Reference

```env
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true
```

Dashboard: `https://clarity.microsoft.com/dashboard/project/ts4zpakpjj` (also returned at runtime by `clarityService.getSessionUrl()`).
