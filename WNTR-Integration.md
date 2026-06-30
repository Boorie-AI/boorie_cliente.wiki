# WNTR Integration - Water Network Analysis

## Overview

Boorie integrates the Water Network Tool for Resilience (WNTR) to provide water distribution system analysis directly inside the desktop app. WNTR runs as a local Python child process; Boorie's Electron main process talks to it over stdin/stdout using a simple JSON protocol. This lets hydraulic engineers load EPANET `.inp` files, run hydraulic and water-quality simulations, analyze network topology, and assess resilience without leaving the application.

## What is WNTR?

[WNTR](https://wntr.readthedocs.io/) is a Python package developed by Sandia National Laboratories and the US EPA for analyzing the resilience of water distribution networks. Boorie uses it for:
- Hydraulic simulation (via the WNTR simulator)
- Network topology and connectivity analysis
- Component criticality and resilience scoring
- Failure/scenario simulation (pipe breaks, pump failures, power outages, tank damage)
- Water quality analysis (age, trace, chemical)

## Features

### Hydraulic Analysis
- **Single-point simulations**: Solve the network once and inspect steady-state pressures, flows, and heads
- **Extended period simulations**: Step through the simulation duration and return a full time series per node/link
- **Demand-driven and pressure-driven analysis**: Configurable via `simulation_type: 'demand_driven' | 'pressure_driven'` and PDA parameters (`required_pressure`, `minimum_pressure`, `pressure_exponent`)
- **Darcy-Weisbach auto-conversion**: If an `.inp` file uses the D-W headloss formula, Boorie approximates equivalent Hazen-Williams C values so the simulation can run on the WNTR simulator (EPANET's native D-W solver is intentionally not used — see below)

### Water Quality Analysis
- **Water age**: Track how long water has been in the system at each node
- **Source tracing**: Identify the contribution of a source node to downstream locations
- **Chemical injection**: Model contaminant propagation from a configurable injection point, start/end time, and concentration

### Network Connectivity / Topology
- **Basic graph metrics**: Node/edge counts, density, average and max/min degree
- **Connectivity**: Connected components, average clustering coefficient, average path length, diameter
- **Centrality**: Betweenness, closeness, and degree centrality, with the most critical node per measure highlighted

### Resilience & Criticality Assessment
- **Component criticality**: Per-node and per-link criticality scoring (`low` / `medium` / `high`) based on multiple factors
- **Resilience metrics**: Topographic (algebraic connectivity, meshedness coefficient), hydraulic (pressure/demand satisfaction, flow reliability), and economic (estimated replacement cost, efficiency) scores rolled up into an overall classification (`critical` to `excellent`)
- **Vulnerability scenarios**: Simulate the failure of specific nodes/links and compare results against the baseline
- **Comprehensive reports**: Generate simulation, topology, criticality, resilience, or fully combined reports from the analyzed data

## Installation and Setup

### Why a separate Python environment?

On macOS, running compiled scientific libraries (NumPy, SciPy, WNTR) under the system Python can trigger code-signing crashes (`EXC_BAD_ACCESS`, `Code Signature Invalid`). Boorie avoids this by using a Python installation outside of `/usr/bin` or Apple's Command Line Tools path — typically a Homebrew install or a dedicated virtual environment.

### Automatic detection

Boorie does **not** require manual environment activation to run. At startup, the Electron main process (`backend/services/hydraulic/pythonDetector.ts`) automatically looks for a working Python with WNTR installed, in this order:
1. The `PYTHON_PATH` environment variable, if set
2. A `venv-wntr/bin/python3` (or `venv-wntr\Scripts\python.exe` on Windows) folder inside the app directory
3. Platform-specific common locations: Homebrew (`/opt/homebrew/bin/python3`, `/usr/local/bin/python3`), pyenv shims, Miniconda/Anaconda, and (on Windows) the official python.org installer paths

Each candidate is verified by attempting `import wntr; import numpy` before it is accepted, and the result is cached for the session. You can check the detected status from inside the app via the `wntr:check-python` IPC call, which reports whether Python was found, whether WNTR is available, the detected version, and platform-specific install instructions if something is missing.

### Manual setup

If automatic detection doesn't find a suitable interpreter:

```bash
# macOS (Homebrew)
brew install python@3.11
pip3 install wntr

# Or create a dedicated virtual environment
python3 -m venv venv-wntr
source venv-wntr/bin/activate
pip install numpy scipy pandas networkx matplotlib wntr
```

Then point Boorie at it by setting `PYTHON_PATH` in your `.env` file:

```env
PYTHON_PATH=/path/to/boorie_cliente/venv-wntr/bin/python3
```

Restart Boorie after changing `PYTHON_PATH` (the detected path is cached for the app session).

### Verification

From inside the running app, open the hydraulic/WNTR panel — it surfaces the Python/WNTR status (found/missing, version, install instructions) via the `wntr:check-python` IPC handler. From a terminal, you can verify the interpreter directly:

```bash
python3 -c "import wntr, numpy; print(wntr.__version__)"
```

## Architecture

### Python Service Layer (`backend/services/hydraulic/wntrService.py`)

The core service wraps `wntr.network.WaterNetworkModel` and exposes a small CLI used by the Electron main process:

```python
class WNTRService:
    def __init__(self):
        self.current_model = None
        self.model_path = None
        self.temp_file_path = None

    def load_inp_file(self, file_path: str) -> Dict[str, Any]:
        """Load an EPANET .inp file, extracting nodes, links, options,
        patterns, curves, and (when detectable) coordinate system info."""

    def run_simulation(self, simulation_type: str = 'single') -> Dict[str, Any]:
        """Run a hydraulic simulation via wntr.sim.WNTRSimulator.
        simulation_type is 'single' (one timestep) or 'extended' (full time series)."""

    def analyze_network(self) -> Dict[str, Any]:
        """Topology (bridges), hydraulic stats, demand analysis, and
        pump/energy analysis for the currently loaded model."""

    def export_to_json(self, output_path: str) -> Dict[str, Any]:
        """Dump nodes, links, options, patterns, and curves to a JSON file."""
```

It is invoked from the command line as `python wntrService.py <load|simulate|analyze> <inp_file_path>`, printing a single JSON object to stdout.

Two notable implementation details:
- **`_preprocess_inp_file`** quietly fixes invalid `[BACKDROP] UNITS` values (defaulting to `METERS`) before WNTR parses the file, since some EPANET exports include non-standard values that would otherwise raise an error.
- **Only `wntr.sim.WNTRSimulator` is used**, never the EPANET binary simulator — this sidesteps the same macOS code-signing problem that affects NumPy/SciPy. As a side effect, the WNTR simulator works most reliably with the Hazen-Williams headloss formula, so Darcy-Weisbach roughness values are approximated to equivalent H-W C values before running.

### TypeScript Service Layer

Three TypeScript services wrap the Python layer for different purposes, all spawning the same kind of child process and parsing JSON from stdout:

| Service | File | Responsibility |
|---|---|---|
| `WNTRWrapper` | `backend/services/hydraulic/wntrWrapper.ts` | Low-level load / simulate / analyze / export, matching `wntrService.py` 1:1 |
| `WNTRSimulationService` | `backend/services/hydraulic/simulationService.ts` | `runHydraulicSimulation`, `runWaterQualitySimulation`, `runScenarioSimulation` with richer config (demand/pressure-driven, water quality type, failure scenarios) |
| `WNTRAnalysisService` | `backend/services/hydraulic/analysisService.ts` | `analyzeNetworkTopology`, `analyzeComponentCriticality`, `calculateResilienceMetrics`, `analyzeNetworkVulnerability` |
| `WNTRReportService` | `backend/services/hydraulic/reportService.ts` | `generateSimulationReport`, `generateAnalysisReport`, `generateScenarioReport`, `generateResilienceReport`, `generateComprehensiveReport` |

### IPC Handler Layer (`electron/handlers/wntr.handler.ts`)

`setupWNTRHandlers()` registers the IPC channels exposed to the renderer:

- `wntr:check-python` — Python/WNTR availability status
- `wntr:load-inp-file` — open a file picker and load the selected `.inp`
- `wntr:load-inp-from-path` — load a known file path directly
- `wntr:save-inp-file` — save raw `.inp` content via a save dialog
- `wntr:run-simulation` — single/extended simulation on the currently loaded file
- `wntr:run-hydraulic-simulation`, `wntr:run-water-quality-simulation`, `wntr:run-scenario-simulation` — richer simulation variants backed by `WNTRSimulationService`
- `wntr:analyze-network` — basic topology/demand/energy analysis
- `wntr:analyze-network-topology`, `wntr:analyze-component-criticality`, `wntr:calculate-resilience-metrics` — backed by `WNTRAnalysisService`
- `wntr:export-json` — export the loaded network to a JSON file
- `wntr:generate-simulation-report`, `wntr:generate-analysis-report`, `wntr:generate-comprehensive-report` — backed by `WNTRReportService`

All handlers that operate on "the current network" read it from `global.currentWNTRFile`, which is set by `wntr:load-inp-file`/`wntr:load-inp-from-path`. Before launching a simulation, `wntr:run-simulation` also runs an execution-rail check through `guardrailsWrapper.validateExecution('wntr.runSimulation', …)`; if the guardrail rejects the request, the handler returns `{ success: false, blockedBy: 'guardrail:execution', error }` without ever spawning Python.

These are exposed to the renderer via `window.electronAPI.wntr` in `electron/preload.ts` (e.g. `checkPython`, `loadINPFile`, `loadINPFromPath`, `runSimulation`, `runHydraulicSimulation`, `analyzeNetwork`, `analyzeNetworkTopology`, `calculateResilienceMetrics`, `exportJSON`, the report generators, etc.).

## Usage Examples

### Loading a Network

```typescript
// src/stores/wntrStore.ts (simplified)
const loadNetworkFile = async (filePath?: string) => {
  try {
    const result = filePath
      ? await window.electronAPI.wntr.loadINPFromPath(filePath)
      : await window.electronAPI.wntr.loadINPFile() // opens a native file picker

    if (result.success) {
      setNetworkData(result.data)
      trackWNTRAnalysis('network_load', true, result.data.name)
    } else {
      throw new Error(result.error)
    }
  } catch (error) {
    trackWNTRAnalysis('network_load', false, undefined, (error as Error).message)
  }
}
```

### Running a Hydraulic Simulation

```typescript
const runHydraulicAnalysis = async () => {
  const result = await window.electronAPI.wntr.runSimulation({ simulationType: 'extended' })

  if (result.success) {
    // result.data = { node_results, link_results, timestamps }
    setSimulationResults(result.data)
    trackWNTRAnalysis('hydraulic_simulation', true, networkName)
  } else if (result.blockedBy === 'guardrail:execution') {
    // Request was rejected before any Python process was spawned
    showWarning(result.error)
  } else {
    trackWNTRAnalysis('hydraulic_simulation', false, networkName, result.error)
  }
}
```

### Network Topology and Resilience

```typescript
const analyzeNetwork = async () => {
  const topology = await window.electronAPI.wntr.analyzeNetworkTopology({})
  const resilience = await window.electronAPI.wntr.calculateResilienceMetrics({})

  if (topology.success && resilience.success) {
    console.log('Connected components:', topology.data.connectivity.connected_components)
    console.log('Most critical node (betweenness):', topology.data.centrality.most_critical_betweenness)
    console.log('Overall resilience:', resilience.data.overall.classification)
  }
}
```

## Data Structures

### Loaded Network (`load_inp_file` result, `result.data`)

```typescript
interface WNTRNetworkInfo {
  name: string
  summary: {
    junctions: number; tanks: number; reservoirs: number
    pipes: number; pumps: number; valves: number
    patterns: number; curves: number
  }
  nodes: WNTRNode[]   // junctions, tanks, reservoirs (discriminated by `type`)
  links: WNTRLink[]   // pipes, pumps, valves (discriminated by `type`)
  options: { time: any; hydraulic: any; quality: any; solver: any }
  patterns: Record<string, number[]>
  curves: Record<string, { curve_type: string; points: [number, number][] }>
  coordinate_system?: {
    type: 'geographic' | 'projected' | 'unknown'
    bounds: Record<string, number> | null
    epsg?: string          // e.g. EPSG:32618 for UTM Zone 18N
    possible_utm_zone?: string
    region_hint?: string   // heuristic guess, e.g. "Colombia Caribbean (Cartagena, Barranquilla)"
  }
}

interface WNTRNode {
  id: string
  label: string
  type: 'junction' | 'tank' | 'reservoir'
  x: number
  y: number
  elevation?: number      // junction, tank
  demand?: number         // junction (base demand)
  pattern?: string | null // junction demand pattern, reservoir head pattern
  init_level?: number     // tank
  min_level?: number      // tank
  max_level?: number      // tank
  diameter?: number       // tank
  total_head?: number     // reservoir
}

interface WNTRLink {
  id: string
  label: string
  type: 'pipe' | 'pump' | 'valve'
  from: string
  to: string
  length?: number; diameter?: number; roughness?: number; status?: string   // pipe
  pump_type?: 'HEAD' | 'POWER'; pump_curve?: string; power?: number; speed?: number // pump
  valve_type?: string; setting?: number                                    // valve
}
```

`coordinate_system` is a best-effort heuristic: Boorie scans the `[COORDINATES]` and `[MAP]` sections of the `.inp` file and, for projected coordinates within typical UTM easting ranges, guesses a likely UTM zone/EPSG code for Mexico, Central America, and Colombia (used to suggest a reasonable Mapbox projection — it is not a substitute for an explicit CRS in the file).

### Simulation Results (`run_simulation` result, `result.data`)

```typescript
interface SimulationResults {
  // 'single': one entry per node/link. 'extended': arrays, one value per timestamp.
  node_results: Record<string, { pressure: number | number[]; head: number | number[]; demand: number | number[] }>
  link_results: Record<string, { flowrate: number | number[]; velocity: number | number[]; headloss?: number | number[] }>
  timestamps: number[] // [0] for 'single', one entry per report timestep for 'extended'
}
```

### Topology / Resilience (`analyzeNetworkTopology`, `calculateResilienceMetrics`)

```typescript
interface TopologyMetrics {
  basic_metrics: { nodes: number; edges: number; density: number; average_degree: number; max_degree: number; min_degree: number }
  connectivity: { is_connected: boolean; connected_components: number; average_clustering: number; average_path_length: number | null; diameter: number | null }
  centrality: {
    most_critical_betweenness: string | null
    most_critical_closeness: string | null
    most_critical_degree: string | null
    betweenness_scores: Record<string, number>
    closeness_scores: Record<string, number>
    degree_scores: Record<string, number>
  }
}

interface ResilienceMetrics {
  topographic: { algebraic_connectivity: number; average_degree: number; link_density: number; meshedness_coefficient: number; score: number }
  hydraulic?: { pressure_satisfaction: number; demand_satisfaction: number; flow_reliability: number; score: number }
  economic: { estimated_replacement_cost: number; economic_efficiency: number; score: number }
  overall: { score: number; classification: 'critical' | 'poor' | 'fair' | 'good' | 'excellent' }
}
```

## Visualization Integration

### Network Visualization (vis-network)

```typescript
const createNetworkVisualization = (networkData: WNTRNetworkInfo) => {
  const nodes = networkData.nodes.map(node => ({
    id: node.id,
    label: node.label,
    x: node.x,
    y: node.y,
    color: getNodeColor(node.type),
    size: getNodeSize(node.demand)
  }))

  const edges = networkData.links.map(link => ({
    id: link.id,
    from: link.from,
    to: link.to,
    width: getPipeWidth(link.diameter),
    color: getPipeColor(link.type)
  }))

  return { nodes, edges }
}
```

### Geographic Visualization (Mapbox)

```typescript
const addNetworkToMap = (map: mapboxgl.Map, networkData: WNTRNetworkInfo) => {
  map.addSource('junctions', {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: networkData.nodes
        .filter(n => n.type === 'junction')
        .map(node => ({
          type: 'Feature',
          geometry: { type: 'Point', coordinates: [node.x, node.y] },
          properties: { id: node.id, elevation: node.elevation, demand: node.demand }
        }))
    }
  })

  map.addSource('pipes', {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: networkData.links
        .filter(l => l.type === 'pipe')
        .map(link => ({
          type: 'Feature',
          geometry: {
            type: 'LineString',
            coordinates: [getNodeCoordinates(link.from), getNodeCoordinates(link.to)]
          },
          properties: { id: link.id, diameter: link.diameter, roughness: link.roughness }
        }))
    }
  })
}
```

Note: when `coordinate_system.type` is `'geographic'`, node `x`/`y` are already usable as `[lon, lat]`. When it is `'projected'` (e.g. UTM), reproject before placing points on a Mapbox map.

## Communication Protocol and Error Handling

### Process model

Each operation spawns a fresh `python wntrService.py <command> <args>` child process via Node's `child_process.spawn`; there is no long-lived Python server, so consecutive calls (e.g. `runSimulation`, which loads the file and then simulates) spawn the interpreter more than once. The process communicates a single JSON object over stdout — stderr is reserved for logs/warnings and is not parsed as data.

```typescript
// backend/services/hydraulic/wntrWrapper.ts (simplified)
private async runPythonScript(command: string, args: string[]): Promise<any> {
  return new Promise((resolve, reject) => {
    const pythonProcess = spawn(this.pythonPath, [this.scriptPath, command, ...args], {
      env: { ...process.env, PYTHONPATH: path.dirname(this.scriptPath), DYLD_LIBRARY_PATH: '', PYTHONUNBUFFERED: '1' },
      stdio: ['pipe', 'pipe', 'pipe']
    })

    let stdout = ''
    pythonProcess.stdout.on('data', d => { stdout += d.toString() })
    pythonProcess.on('close', code => {
      if (code === 0) {
        try { resolve(JSON.parse(stdout)) }
        catch { reject(new Error(`Failed to parse Python output: ${stdout}`)) }
      } else if (code === -9) {
        reject(new Error('Python was terminated by the system (macOS code signing issue). Install Python via Homebrew and reconfigure PYTHON_PATH.'))
      } else {
        reject(new Error(`Python error: ${/* most relevant stderr line */ ''}`))
      }
    })
    pythonProcess.on('error', error => {
      // ENOENT -> Python not found, EACCES -> permission denied, etc.
    })
  })
}
```

`DYLD_LIBRARY_PATH` is explicitly cleared to avoid library conflicts that can also trigger macOS code-signing failures.

Specific exit/error conditions are translated into actionable, user-facing messages rather than raw stack traces:

- **Exit code `-9`** — process killed by the OS, almost always the macOS code-signing issue → suggests `brew install python@3.11` and reconfiguring `PYTHON_PATH`
- **Exit code `9009`** (Windows) — the Microsoft Store Python alias intercepted the call → points the user at disabling "App execution aliases" for `python.exe`
- **`ModuleNotFoundError` mentioning `wntr` in stderr** → suggests `pip install wntr`
- **`ENOENT`** spawning the process → Python isn't installed; platform-specific install instructions
- **`EACCES`** → permission denied on the Python executable

On the Python side, `load_inp_file` catches exceptions and rewrites common low-level errors into clearer messages — e.g. an invalid `[BACKDROP] UNITS` value, a non-EPANET file format, or a missing file — while still returning the original exception text under `details` for debugging. Every public method (`load_inp_file`, `run_simulation`, `analyze_network`, `export_to_json`) returns `{ success: false, error: str(e) }` on failure rather than raising, so the TypeScript layer never has to special-case a Python exception versus an explicit failure result.

On the IPC side, `wntr:run-simulation` adds an extra layer in front of Python: a guardrails execution-rail check (`guardrailsWrapper.validateExecution`) that can reject a request before any process is spawned, returning `{ success: false, blockedBy: 'guardrail:execution', error }`.

## Best Practices

### File Management
- Always resolve to absolute file paths before calling `loadINPFromPath` (mirrors what `wntr:load-inp-file`'s native dialog already returns)
- Check `wntr:check-python` status before attempting to load a network, so the UI can surface install instructions instead of a raw spawn failure
- Treat `[BACKDROP] UNITS` and coordinate-system detection as best-effort; verify on a known network before trusting the suggested UTM zone

### Performance
- Each IPC call to `wntr:run-simulation`/`wntr:analyze-network`/etc. spawns a Python process and blocks until it exits — there is no built-in progress streaming, so the renderer should show an indeterminate loading state rather than a percentage for long extended-period simulations on large networks
- `findPythonPath()` caches the resolved interpreter for the app session; if you change `PYTHON_PATH` at runtime, restart the app (or call `resetPythonPathCache()` if working inside the main process)

### Error Handling
- Distinguish guardrail rejections (`blockedBy === 'guardrail:execution'`) from genuine WNTR/Python failures in the UI — the former is an intentional block, not a bug
- Surface the friendly error messages produced by `wntrWrapper.ts`/`wntrService.py` directly to the user; they already include the fix (e.g. "run `pip install wntr`")

## Testing

There is no formal automated test framework wired into this project's `package.json`. Hydraulic/WNTR functionality is verified with ad-hoc scripts at the repository root following the `test-*.js`, `debug-*.js`, and `check-*.js` naming conventions, plus sample EPANET files under `test-files/`. When adding new WNTR functionality, follow the same pattern: a small standalone script that loads a known `.inp` file and asserts on the JSON result.

## See Also

- [WNTR Documentation](https://wntr.readthedocs.io/) (external)
- [Architecture Overview](Architecture-Overview.md)
- [Engineering Calculations](Engineering-Calculations.md)
- [Installation Guide](Installation-Guide.md)
- [Troubleshooting](Troubleshooting.md)
- [Configuration](Configuration.md)
