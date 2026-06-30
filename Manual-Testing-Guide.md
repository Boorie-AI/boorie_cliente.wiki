# Manual Testing Guide — WNTR Viewer

Boorie has no automated test framework configured (`npm test` is not set up). Verification relies on the EPANET sample files in `test-files/` plus the manual `test-*.js` / `debug-*.js` / `check-*.js` scripts in the repo root. This guide covers manual visual testing of the WNTR network viewer.

## Available Test Files (`test-files/`)

| File | Description |
|---|---|
| `simple-network.inp` | Simple network with cartesian coordinates (4 nodes, 1 tank, 1 reservoir, range 0-300). Good for basic checks. |
| `utm-network.inp` | UTM-coordinate network (6 nodes, 1 tank, 1 reservoir, 1 pump). Exercises UTM→lat/lon conversion. |
| `mexico-city-network.inp` | Geographic-coordinate network with nodes at real Mexico City locations (Polanco, Condesa, etc.). Renders on the real map. |
| `TK-Lomas.inp` / `TK_Lomas2.inp`, `Net1v3.inp`, `SoloChamiseroMedioConPatronComercial-07p1*.inp` | Additional real-world / EPANET sample networks for broader coverage. |

## Steps

### 1. Load a file
1. Open Boorie.
2. Go to the **WNTR** section in the sidebar.
3. Click **Load INP File** and pick one of the test files.
4. Confirm the network summary appears in the left panel.

### 2. Map rendering
- **Geographic coordinates** (`mexico-city-network.inp`): the network should render over the Mexico City map, with nodes at their correct locations.
- **UTM coordinates** (`utm-network.inp`): click **Center on Network** if it doesn't auto-center; verify the UTM→geographic conversion looks right.
- **Simple/cartesian coordinates** (`simple-network.inp`): renders at a default location — use zoom to inspect.

### 3. Run a simulation
1. Click **Run Simulation**.
2. Wait for it to complete (loading indicator).
3. Confirm the time-control bar appears.

### 4. Animation controls
- **Play/Pause** — start/stop animation
- **Reset** — return to time 0
- **Slider** — scrub manually
- **Speed** — 0.5x / 1x / 2x / 4x

### 5. Visualization parameters
Switch between:
- **Pressure** / **Head** (nodes)
- **Flow Rate** / **Velocity** (pipes)

### 6. Interaction
- Click nodes/pipes to select them.
- Bottom panel shows time-series charts for the selection.
- Check the legend's color scale and toggle element labels.

### 7. Expected colors
- Blue → low values, Green → medium-low, Yellow → medium-high, Red → high values.
- Reservoirs: green (`#10B981`). Tanks: red (`#EF4444`). Active pumps render with a thicker line.

## Expected Results by File

- **`mexico-city-network.inp`**: network visible over the CDMX map; pressures roughly 20-100 m; flows vary with the daily demand pattern; `PRV1` valve reduces downstream pressure.
- **`utm-network.inp`**: correct UTM coordinate conversion; active pump increases pressure; demand pattern visible in the animation.
- **`simple-network.inp`**: basic visualization works; pressure gradient from the reservoir; tank fill/drain visible over the 24h animation.

## Common Issues

| Symptom | Likely cause / fix |
|---|---|
| Nothing renders on the map | Check `VITE_MAPBOX_ACCESS_TOKEN` is set in `.env`; click **Center on Network**; check the DevTools console (F12). |
| Network doesn't appear after loading | Check the coordinates in the `.inp` file are valid; try a different test file; check the network summary panel for parse errors. |
| Simulation fails | Validate the `.inp` file; check the error message; retry with a simpler file (`simple-network.inp`). |
| Charts don't appear | Select an element first; wait for the simulation to fully complete before expecting time-series data. |

See also: [WNTR-Integration](WNTR-Integration), [Troubleshooting](Troubleshooting).
