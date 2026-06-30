# Troubleshooting Guide

## 🔍 Overview

This comprehensive troubleshooting guide helps resolve common issues with Boorie. Issues are organized by category with step-by-step solutions, based on Boorie's actual architecture (Electron + React + TypeScript + Prisma/SQLite + Python/WNTR).

## 📦 Known Past Issues (Fixed)

These were real bugs found and fixed in past releases. They're documented here in case you're running an older build, or to help recognize the symptoms if something similar resurfaces.

### Projects Not Showing in the Chat Project Selector

#### **Symptoms**
- The Chat project selector and the Projects dashboard show "No projects available" even though projects exist in the database.

#### **Cause**
Both views load projects through the single `hydraulic:list-projects` IPC handler in `electron/handlers/hydraulic.handler.ts`. That handler used to call `JSON.parse()` directly on each project's `location`/`regulations` JSON columns. If **any single project** in the database had a malformed or empty value in one of those columns, the `.map()` over all projects threw, and the *entire* list silently came back empty — even though most projects were fine.

#### **Fix**
Fixed by parsing those fields defensively (a `safeJsonParse` helper with a fallback value) instead of a raw `JSON.parse()`, so one corrupt project record no longer hides every other project. If you still see this on an old build, update to a current release.

### Wisdom Center Documents Stuck on "Not Indexed"

#### **Symptoms**
- Uploaded or catalog documents in the Unified Wisdom Center stay permanently marked "Not Indexed" with no visible error.

#### **Cause**
Document indexing generates embeddings (via Ollama or OpenAI) before creating the knowledge entry. In a past version, the Ollama fallback URL in `backend/services/embedding.service.ts` and `backend/services/aiProvider.service.ts` was hardcoded to a developer's LAN IP instead of `http://localhost:11434`. On any other machine without an explicit override, every embedding call failed silently, and the document was created with zero indexed chunks instead of surfacing an error.

#### **Fix**
The default Ollama URL is now `http://localhost:11434`, configurable via the `OLLAMA_BASE_URL` environment variable if Ollama runs elsewhere (e.g. another machine on your network). `ragService.addDocument()` now throws an error instead of silently creating a chunkless document when embedding generation fails for every chunk, so a failure surfaces clearly in the UI.

If you still see "Not Indexed":
1. Confirm Ollama is running locally: `ollama serve`
2. Confirm it's reachable at the configured `OLLAMA_BASE_URL` (default `http://localhost:11434`)
3. As an alternative, configure an OpenAI API key as the embedding provider in the Wisdom Center's embedding configuration panel

## 🚀 Application Issues

### 1. Application Won't Start

#### **Symptoms**
- Application crashes on startup
- Error messages during launch
- Window doesn't appear

#### **Solutions**

**Check System Requirements**
```bash
# Verify Node.js version (Boorie requires Node.js 18+)
node --version

# Check available memory
free -h  # Linux
vm_stat  # macOS
```

**Inspect the Application Logs**
Boorie uses `electron-log` for the main process. By default it writes to the OS-specific log location for the app (`productName: Boorie`):
```bash
# macOS
tail -f ~/Library/Logs/Boorie/main.log

# Windows (PowerShell)
Get-Content "$env:USERPROFILE\AppData\Roaming\Boorie\logs\main.log" -Wait

# Linux
tail -f ~/.config/Boorie/logs/main.log
```
Note: there is no separate `renderer.log` or `wntr.log` file. Frontend (`src/utils/logger.ts`) and backend (`backend/utils/logger.ts`) loggers only gate `console.*` output — check the Electron main process console / DevTools console for renderer and WNTR-related errors.

**Run in Debug Mode**
```bash
# Enable verbose logging and open DevTools automatically
NODE_ENV=development npm run dev
```
Use Chrome DevTools (View → Toggle Developer Tools, or the keyboard shortcut) to inspect renderer-side errors.

**Reset Local Preferences**
User preferences (theme, language, auto-save, etc.) are persisted by Zustand in the renderer's `localStorage` under the key `preferences-store`, plus selected settings in the app's `settings` database table — there is no `~/.boorie/config.json` file to delete. To reset:
```javascript
// In DevTools console (Cmd/Ctrl+Shift+I)
localStorage.removeItem('preferences-store');
location.reload();
```

**Reinstall from the Latest Release**
If the local installation itself looks corrupted, download a fresh installer from the official releases page:
[https://github.com/Boorie-AI/boorie_cliente/releases](https://github.com/Boorie-AI/boorie_cliente/releases)

### 2. Performance Issues

#### **Symptoms**
- Slow application response
- High CPU/memory usage
- Freezing during operations

#### **Solutions**

**Monitor Resource Usage**
```bash
# Check process resources
ps aux | grep -i boorie
top -p $(pgrep -i boorie)

# On Windows
tasklist | findstr boorie
```

**Reduce Concurrent Operations**
Boorie does not currently expose a `performance` settings JSON. In practice, performance issues are usually caused by:
- Running a hydraulic simulation on a very large EPANET network while several AI chat conversations are also active.
- Hardware acceleration interacting badly with the GPU driver — see "Window Display Issues" below.
- A bloated local SQLite database (see "Database Issues").

If the app feels sluggish, close unused conversations/projects and avoid running multiple WNTR simulations in parallel.

**Clear Temporary Files**
```bash
# Clean temp files created during WNTR simulations
rm -rf /tmp/wntr-*

# Vacuum the local SQLite database directly with the sqlite3 CLI
# (there is no npm run db:vacuum script)
sqlite3 prisma/hydraulic.db "VACUUM;"
```

### 3. Window Display Issues

#### **Symptoms**
- Blank/white screen
- Missing UI elements
- Scaling problems
- Crashes with exit code 11 (segmentation fault)

#### **Solutions**

**Disable Hardware Acceleration**
This is a real, documented environment variable read directly in `electron/main.ts`:
```bash
# macOS/Linux
ENABLE_HARDWARE_ACCELERATION=false npm run dev

# Or set it permanently in .env
echo "ENABLE_HARDWARE_ACCELERATION=false" >> .env
```
A blank window, WebGL/Mapbox rendering issues, or a crash with **exit code 11** are commonly caused by hardware acceleration conflicting with the GPU driver — disabling it is the first thing to try.

**Restart the App**
Boorie does not persist window position/size in `localStorage`; there is no `window-state` key to clear. If the window looks broken, fully quit and relaunch the app (on macOS, make sure the process isn't still running in the background via Activity Monitor).

**Check Display Settings**
```bash
# Verify display configuration
xrandr  # Linux
system_profiler SPDisplaysDataType  # macOS
```

## 🤖 AI Provider Issues

### 1. API Connection Failures

#### **Symptoms**
- "Failed to connect to AI provider"
- Timeout errors
- Authentication failures

#### **Solutions**

**Verify API Keys Directly Against the Provider**
```bash
# Test OpenAI connection
curl -H "Authorization: Bearer sk-your-key" \
  https://api.openai.com/v1/models

# Test Anthropic connection
curl -H "x-api-key: sk-ant-your-key" -H "anthropic-version: 2023-06-01" \
  https://api.anthropic.com/v1/models
```

**Check Network Connectivity**
```bash
# Test internet connection
ping api.openai.com
nslookup api.anthropic.com

# Check proxy settings, if your network requires one
curl -I --proxy http://proxy:8080 https://api.openai.com
```

**Re-enter the API Key in Boorie**
API keys are stored encrypted in the local database (see CLAUDE.md "Security"), configured per provider in the AI configuration UI (`useAIConfigStore`). There is no `ai.timeout` / `ai.proxy` JSON configuration file — if a key was entered incorrectly or rotated on the provider's side, remove and re-add it from the AI provider settings panel rather than editing a config file by hand.

### 2. Poor Response Quality

#### **Symptoms**
- Irrelevant answers
- Calculation errors
- Incomplete responses

#### **Solutions**

**Optimize Prompts**
```typescript
// Provide more context
const prompt = `
As a hydraulic engineer working on a water distribution system in Mexico:
- Network has 150 nodes and 200 pipes
- Design pressure: 20-50 m
- Flow rates: 50-300 L/s
- Following NOM-127-SSA1 standards

Question: ${userQuestion}
`;
```

**Adjust Model Parameters**
Model parameters (temperature, max tokens, etc.) depend on the selected provider/model and are set in the AI provider configuration, not in a standalone JSON file. Lower temperature values generally produce more deterministic, calculation-friendly answers; higher values favor exploratory/creative responses.

**Switch Models**
If a model consistently produces poor results for hydraulic calculations, switch to a different provider/model from the AI configuration panel rather than tweaking sampling parameters indefinitely — some models are simply weaker at multi-step numeric reasoning.

### 3. Rate Limiting Issues

#### **Symptoms**
- "Rate limit exceeded" errors
- Slow response times
- Request rejections

#### **Solutions**

Boorie does not currently implement an internal request queue or automatic multi-provider failover — rate limiting is enforced by the AI provider itself (OpenAI, Anthropic, Google, OpenRouter, Ollama), not by Boorie.

**Check the Provider's Own Rate Limits**
- OpenAI: check usage/limits in the OpenAI dashboard.
- Anthropic: check your organization's rate limit tier in the Anthropic Console.
- OpenRouter: check the per-model rate limit shown on the model's page.

**Work Around It Manually**
- Switch to a different configured provider/model from the AI settings panel while the rate limit resets.
- Space out large batch operations (e.g., document indexing for the Wisdom Center) instead of running them back-to-back.
- For local/offline use without provider rate limits, configure an Ollama model — see [AI Integration](AI-Integration.md).

## 🐍 Python/WNTR Issues

### 1. Python Environment Problems

#### **Symptoms**
- "Python not found" errors
- Import errors for WNTR
- Crashes with `EXC_BAD_ACCESS (SIGKILL (Code Signature Invalid))` on macOS

#### **Cause**

On macOS, using the system Python with compiled scientific libraries (NumPy, SciPy, WNTR) can trigger code-signing crashes. This is a known issue documented in `docs/WNTR_PYTHON_SETUP.md`.

#### **Solutions**

**Run the Automated Setup**
```bash
./setup-python-wntr.sh
```
This creates a dedicated virtual environment at `venv-wntr/`, installs `numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0`, and updates `PYTHON_PATH` in `.env` automatically.

**Verify the Installation**
```bash
# Per CLAUDE.md / docs/WNTR_PYTHON_SETUP.md
./check-python-wntr.js

# Or manually
source venv-wntr/bin/activate
python -c "import wntr; print(wntr.__version__)"
pip list | grep -E "(numpy|scipy|pandas|networkx|wntr)"
```

**Recreate the Virtual Environment Manually**
```bash
rm -rf venv-wntr
python3 -m venv venv-wntr
source venv-wntr/bin/activate
pip install --upgrade pip
pip install numpy scipy pandas networkx matplotlib wntr

# Point Boorie at it
echo "PYTHON_PATH=$(pwd)/venv-wntr/bin/python3" >> .env
```

**Never point `PYTHON_PATH` at system Python on macOS** — it is the root cause of the code-signing crash described above. Prefer a Homebrew, pyenv, or venv-based Python.

### 2. WNTR Simulation Failures

#### **Symptoms**
- Simulation timeouts
- Convergence errors
- Memory errors
- IPC timeout errors in Boorie when running large networks

#### **Solutions**

**Validate the Network File First**
```python
import wntr

try:
    wn = wntr.network.WaterNetworkModel('network.inp')
    print(f"Nodes: {len(wn.junction_name_list)}")
    print(f"Pipes: {len(wn.pipe_name_list)}")
except Exception as e:
    print(f"Network error: {e}")
```

**Adjust Solver Settings**
```python
wn.options.time.duration = 24 * 3600  # 24 hours
wn.options.time.hydraulic_timestep = 3600  # 1 hour
wn.options.hydraulic.accuracy = 0.001
wn.options.hydraulic.trials = 100
wn.options.hydraulic.checkfreq = 2
```

**IPC Timeout on Large Networks**: WNTR runs as a Python child process communicating with the Electron main process over IPC. Very large networks (thousands of nodes/pipes) can exceed the default operation timeout — if you see a timeout error rather than a WNTR/Python error, the simulation itself may simply need more time, not a configuration fix. Try simplifying the network first (see below) to confirm the workflow completes, then scale back up.

**Simplify Large Networks for Faster Iteration**
```python
def simplify_network(wn, min_diameter=100):
    """Remove small pipes to reduce complexity for testing"""
    pipes_to_remove = [
        pipe_name for pipe_name in wn.pipe_name_list
        if wn.get_link(pipe_name).diameter * 1000 < min_diameter  # mm
    ]
    for pipe_name in pipes_to_remove:
        wn.remove_link(pipe_name)
    return wn
```

### 3. Memory and Performance Issues

#### **Symptoms**
- Out of memory errors
- Slow simulation times
- Process crashes during simulation

#### **Solutions**

**Tune Python Memory/Threading**
```bash
export PYTHONMALLOC=malloc
export OMP_NUM_THREADS=4
```

**Reduce Network Complexity Before Simulating**
```python
def reduce_network_complexity(wn):
    """Identify candidates to simplify before running a heavy simulation"""
    small_demands = []
    for junction_name in wn.junction_name_list:
        junction = wn.get_node(junction_name)
        total_demand = sum(d.base_value for d in junction.demand_timeseries_list)
        if total_demand < 0.001:
            small_demands.append(junction_name)

    short_pipes = [
        pipe_name for pipe_name in wn.pipe_name_list
        if wn.get_link(pipe_name).length < 10
    ]
    return small_demands, short_pipes
```

**Run Multiple Scenarios in Parallel (outside Boorie)**
```python
import multiprocessing as mp

def run_parallel_simulation(networks):
    """Run multiple networks in parallel using WNTR directly"""
    with mp.Pool(processes=mp.cpu_count()) as pool:
        results = pool.map(simulate_network, networks)
    return results
```
This is a standalone WNTR scripting pattern for batch analysis outside the app — Boorie's IPC bridge currently runs one WNTR operation at a time per request.

## 💾 Database Issues

Boorie uses **SQLite** via Prisma (`prisma/schema.prisma` → `provider = "sqlite"`), not PostgreSQL. In development the database file lives at `prisma/hydraulic.db` (or the legacy `prisma/xavi9.db` for older installs); in a packaged build it lives under the OS user-data directory, e.g. `~/Library/Application Support/Boorie/hydraulic.db` on macOS.

### 1. Database Connection / Lock Failures

#### **Symptoms**
- "Database locked" errors
- Connection timeouts
- Corruption warnings

#### **Solutions**

**Check the Database File**
```bash
# Development path
ls -la prisma/hydraulic.db
sqlite3 prisma/hydraulic.db ".tables"
sqlite3 prisma/hydraulic.db "PRAGMA integrity_check;"
```

**Fix Database Locks**
```bash
# Find and stop the process holding the lock
lsof prisma/hydraulic.db
kill -9 <PID>

# Remove WAL/SHM lock files (safe once no process holds the DB open)
rm -f prisma/hydraulic.db-wal
rm -f prisma/hydraulic.db-shm
```

**Repair the Database**
```bash
# Always back up first
cp prisma/hydraulic.db prisma/hydraulic.db.backup

# Vacuum with the sqlite3 CLI directly
sqlite3 prisma/hydraulic.db "VACUUM;"

# As a last resort, reset the schema (destroys data)
npx prisma db push --force-reset
npm run db:generate
```

### 2. Migration / Schema Failures

#### **Symptoms**
- Schema mismatch errors
- Migration conflicts
- Data loss warnings

#### **Solutions**

**Reset the Schema (Development Only)**
```bash
# Back up the file first — there is no npm run db:backup script,
# a plain file copy is the safest option for SQLite
cp prisma/hydraulic.db prisma/hydraulic.db.backup

npx prisma db push --force-reset
npm run db:generate
```

**Manual Inspection**
```sql
-- Check current schema
.schema

-- Add a missing column
ALTER TABLE HydraulicProject ADD COLUMN new_field TEXT;
-- SQLite has limited ALTER TABLE support; some changes require
-- recreating the table and copying data over.
```

**Standard Workflow for Schema Changes**: edit `prisma/schema.prisma`, then run `npm run db:generate` (regenerate the Prisma client) and `npm run db:push` (apply to the dev database) or `npm run db:migrate` (create a tracked migration).

### 3. Slow Queries / Disk Usage

#### **Symptoms**
- Slow queries
- High disk usage
- Memory leaks

#### **Solutions**

**Add Indexes / Inspect Query Plans**
```sql
CREATE INDEX idx_project_created ON HydraulicProject(createdAt);
CREATE INDEX idx_calculation_project ON HydraulicCalculation(projectId);

EXPLAIN QUERY PLAN SELECT * FROM HydraulicProject WHERE userId = ?;
```

**Clean Old Data**
```sql
DELETE FROM HydraulicCalculation
WHERE createdAt < datetime('now', '-30 days');

VACUUM;
```

## 🗂️ File Import/Export Issues

### 1. EPANET File Problems

#### **Symptoms**
- Parse errors
- Missing data
- Format incompatibility

#### **Solutions**

**Validate File Format**
```bash
file network.inp
head -n 10 network.inp
grep -E "\[(JUNCTIONS|PIPES|RESERVOIRS)\]" network.inp
```

**Fix Common Encoding/Formatting Issues (standalone script)**
```python
def fix_epanet_file(filename):
    """Fix common EPANET file issues before importing into Boorie"""
    with open(filename, 'r') as f:
        content = f.read()

    content = content.replace('\r\n', '\n')

    lines = content.split('\n')
    fixed_lines = []
    in_section = False
    for line in lines:
        if line.startswith('[') and line.endswith(']'):
            in_section = True
            fixed_lines.append(line)
        elif in_section and line.strip() == '':
            continue
        else:
            fixed_lines.append(line)

    with open(filename + '.fixed', 'w') as f:
        f.write('\n'.join(fixed_lines))
```

**Add Missing Coordinates**
```python
def add_coordinates(wn):
    """Add coordinates to nodes without them, using WNTR + networkx"""
    import networkx as nx

    G = wn.get_graph()
    pos = nx.spring_layout(G, k=1000, iterations=50)

    for node_name in wn.junction_name_list:
        node = wn.get_node(node_name)
        if node.coordinates is None or node.coordinates == (0, 0):
            if node_name in pos:
                node.coordinates = pos[node_name]
```

### 2. Export Problems

#### **Symptoms**
- Incomplete or missing exported data
- Format errors

#### **What Boorie Actually Exports**
The confirmed export paths in the app are IPC channels handled in `electron/handlers/wntr.handler.ts`:
- **Export to JSON**: serializes the loaded network model (nodes, links, results) to a `.json` file.
- **Save as EPANET (`.inp`)**: writes the current network back out in EPANET format.

There is no built-in CSV export pipeline. If a JSON or `.inp` export looks incomplete, first confirm the simulation actually finished successfully (check for WNTR errors in the logs described under "Application Issues" above) before assuming the export step itself is broken — a partial/failed simulation will produce a partial export.

**Validate an Exported File**
```bash
# JSON export
python -c "import json; json.load(open('export.json'))" && echo "Valid JSON"

# .inp export
grep -E "\[(JUNCTIONS|PIPES|RESERVOIRS)\]" exported_network.inp
```

## 🌐 Network and Connectivity

### 1. Internet Connection Issues

#### **Symptoms**
- API timeouts
- Update failures
- Sync problems

#### **Solutions**

**Test Connectivity**
```bash
ping 8.8.8.8
nslookup google.com

curl -I https://api.openai.com
curl -I https://api.anthropic.com
```

**Configure a Proxy at the OS/Network Level**
Boorie does not expose its own in-app proxy settings UI; if your network requires a proxy, configure it at the OS level (or via `HTTPS_PROXY`/`HTTP_PROXY` environment variables before launching the app) so that both Electron and the underlying Node.js HTTP client pick it up.

### 2. Firewall Issues

#### **Symptoms**
- Blocked connections
- Port access denied
- SSL/TLS errors

#### **Solutions**

**Check Required Ports/Hosts**
```bash
# AI Provider APIs (HTTPS)
443 - api.openai.com, api.anthropic.com, generativelanguage.googleapis.com, openrouter.ai

# Local Ollama (if used)
11434 - localhost

# Mapbox (network visualization)
443 - api.mapbox.com
```

**Configure Firewall Rules**
```bash
# Linux (iptables)
sudo iptables -A OUTPUT -p tcp --dport 443 -j ACCEPT

# macOS (pfctl)
echo "pass out proto tcp from any to any port 443" | sudo pfctl -f -

# Windows (netsh)
netsh advfirewall firewall add rule name="Boorie HTTPS" dir=out action=allow protocol=TCP localport=443
```

## 🔧 Development Issues

### 1. Build Failures

#### **Symptoms**
- Compilation errors
- Missing dependencies
- Module resolution errors after building

#### **Solutions**

**Clean Build Environment**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
rm -rf dist dist-electron

npm install
```

**Fix Module Resolution Errors**
Per CLAUDE.md, module resolution errors in the compiled Electron output are best fixed by re-running the project's dedicated build scripts rather than invoking `tsc`/`vite build` directly, since they handle import path correction:
```bash
./build-electron-proper.sh
# or, for a full pipeline rebuild
./build-complete.sh
```

**Check TypeScript Configuration**
```bash
npx tsc --noEmit
npm run db:generate  # regenerate Prisma types after schema changes
```

**`vis-network` Peer Dependency Warnings**: `npm install` may print peer dependency warnings related to `vis-network`. These are expected and documented in CLAUDE.md — they do not indicate a broken install and can be safely ignored.

### 2. Hot Reload Issues

#### **Symptoms**
- Changes not reflected
- Development server crashes
- Memory leaks during long dev sessions

#### **Solutions**

**Restart the Development Server**
```bash
pkill -f "vite|electron"
rm -rf .vite/
npm run dev
```

**Run Frontend/Electron Separately to Isolate the Problem**
```bash
# Terminal 1
npm run dev:vite

# Terminal 2 (after Vite is up on http://localhost:3000)
npm run dev:electron
```

## 📋 Diagnostic Tools

### 1. Application Logs
```bash
# macOS
tail -f ~/Library/Logs/Boorie/main.log

# Windows (PowerShell)
Get-Content "$env:USERPROFILE\AppData\Roaming\Boorie\logs\main.log" -Wait

# Linux
tail -f ~/.config/Boorie/logs/main.log
```

### 2. Debug Mode

```bash
# Run the dev environment with verbose Node/Electron logging
NODE_ENV=development npm run dev
```
Then open Chrome DevTools in the renderer window to inspect console output, and watch the terminal running `npm run dev:electron` for main-process errors.

### 3. WNTR/Python Environment Check
```bash
./check-python-wntr.js
```

## 🆘 Getting Help

### 1. Self-Help Resources
- 📚 [Documentation Wiki Home](Home.md)
- 🎯 [Quick Start Guide](Quick-Start.md)
- 🌐 Product website: [https://www.boorie.es/](https://www.boorie.es/)

### 2. Community Support
- 🐛 [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues) — bug reports and tracked problems
- 💬 [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions) — questions and community help

These are currently the only official support channels — there is no Discord server or support email address associated with this project.

### 3. Reporting Bugs

When reporting issues, include:

```
**Environment:**
- OS: [macOS/Windows/Linux version]
- Boorie Version: [e.g. 1.4.2 — check Settings or package.json]
- Node.js: [version]
- Python: [version, if Python/WNTR-related]

**Issue Description:**
[Clear description of the problem]

**Steps to Reproduce:**
1. [First step]
2. [Second step]
3. [Third step]

**Expected Behavior:**
[What should happen]

**Actual Behavior:**
[What actually happens]

**Logs:**
[Relevant entries from ~/Library/Logs/Boorie/main.log (macOS) or the
equivalent path for your OS]

**Screenshots:**
[If applicable]
```

---

**Remember**: Most issues can be resolved by following these troubleshooting steps. If problems persist, open a [GitHub Issue](https://github.com/Boorie-AI/boorie_cliente/issues) or start a [GitHub Discussion](https://github.com/Boorie-AI/boorie_cliente/discussions) — the project does not currently offer a dedicated support team or chat channel.
