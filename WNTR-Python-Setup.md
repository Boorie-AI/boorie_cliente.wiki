# WNTR / Python Environment Setup

Boorie's hydraulic network analysis (EPANET simulation, WNTR-based calculations, and the Guardrails/RAG stack) runs through a Python child process. This page explains why a dedicated Python environment is needed, how Boorie sets it up automatically, and how to fix it manually if the automated flow fails.

## The Problem

On macOS, using the system Python (e.g. `/usr/bin/python3` or the Command Line Tools Python) with compiled scientific libraries like NumPy, SciPy, and WNTR can trigger code-signing crashes. Symptoms look like:

```
Exception Type: EXC_BAD_ACCESS (SIGKILL (Code Signature Invalid))
Termination Reason: Namespace CODESIGNING, Code 2, Invalid Page
```

The fix is to never run these libraries with the OS-provided Python — always use an isolated virtual environment.

## Automatic Setup (Current Approach)

As of the current codebase, Boorie no longer ships standalone shell scripts (`setup-python-wntr.sh`, `check-python-wntr.js`, etc. were removed in the v1.2.0 release). Instead, the **Electron main process sets up the Python environment for you** via `electron/handlers/setup.handler.ts`, registered automatically on app startup (`initializeApplication()` in `electron/main.ts`).

This handler:

1. **Locates a system Python 3.10 – 3.13** by probing common install locations (Homebrew paths on macOS, `python`/`python3`/`py` on Windows, `/usr/bin/python3` on Linux).
2. **Creates `venv-wntr/`** with `python -m venv` — in development this lives at the repo root (reused if it already exists), in a packaged build it's created inside the Electron `userData` directory (which is writable, unlike the installed app bundle).
3. **Installs every required package** into that venv via `pip install --upgrade`, streaming progress back to the renderer over the `setup:progress` IPC event. The current package list (`REQUIRED_PACKAGES` in `setup.handler.ts`) is:
   - `numpy>=1.20`
   - `scipy>=1.7`
   - `pandas>=1.3`
   - `networkx>=2.6`
   - `wntr>=0.5.0`
   - `milvus-lite>=2.5.1` (vector store for the Wisdom Center / agentic RAG)
   - `langchain-ollama>=0.2.0`
   - `langchain-nvidia-ai-endpoints>=0.3.0`
   - `nemoguardrails>=0.10.0` (AI guardrails)
4. **Verifies** each package actually imports after installation.

This is exposed to the renderer as two IPC calls (see `electron/preload.ts`):

- `window.electronAPI.setup.status()` → returns `{ ready, pythonPath, pythonVersion, venvPath, missing, message }`
- `window.electronAPI.setup.install()` → runs the install flow described above and reports progress via `setup.onProgress(callback)`

In practice this means: on first run (or whenever dependencies are missing/broken), Boorie can repair its own Python environment without the user touching a terminal. If you are building UI for this, the relevant Settings area is referred to internally as "Guardrails" setup.

## Manual Setup

If you prefer (or need) to set up the environment yourself — for example while developing without running the full Electron app — you can replicate what the setup handler does:

1. **Install Python 3.10–3.13** (avoid relying on the macOS system Python for scientific packages):
   - Homebrew: `brew install python@3.11`
   - pyenv: `pyenv install 3.11.0`
   - Or python.org / Miniconda/Anaconda

2. **Create a virtual environment named `venv-wntr` at the repository root**:
   ```bash
   python3 -m venv venv-wntr
   source venv-wntr/bin/activate   # Windows: venv-wntr\Scripts\activate
   ```

3. **Install the required packages**:
   ```bash
   pip install --upgrade pip
   pip install "numpy>=1.20" "scipy>=1.7" "pandas>=1.3" "networkx>=2.6" "wntr>=0.5.0"
   # Optional, only needed for the Guardrails / agentic RAG stack:
   pip install "milvus-lite>=2.5.1" "langchain-ollama>=0.2.0" "langchain-nvidia-ai-endpoints>=0.3.0" "nemoguardrails>=0.10.0"
   ```

4. **Point Boorie at this interpreter**, either by leaving it at the default location (`venv-wntr/` in the repo root, auto-detected) or by setting it explicitly in `.env`:
   ```env
   PYTHON_PATH=/absolute/path/to/venv-wntr/bin/python3
   ```

## How Python Path Detection Works

Hydraulic calculation code (`backend/services/hydraulic/wntrWrapper.ts` and other WNTR services) resolves the Python interpreter through the shared `findPythonPath()` utility in `backend/services/hydraulic/pythonDetector.ts`, in this order:

1. **`PYTHON_PATH` environment variable**, if set — always wins.
2. **`venv-wntr/` next to the running app** (`<cwd>/venv-wntr/bin/python3` on macOS/Linux, `<cwd>/venv-wntr/Scripts/python.exe` on Windows) — this is the venv created by the automatic setup flow described above.
3. **Platform-specific fallback search**, checking common locations:
   - **macOS**: `/opt/homebrew/bin/python3`, `/usr/local/bin/python3`, pyenv shims, Miniconda/Anaconda installs, and a few personal venv conventions.
   - **Windows**: `venv`/`.venv` folders, the Python.org per-user install paths (`Python39`–`Python313`), Anaconda/Miniconda, Chocolatey installs, pyenv-win shims, finally `python` on `PATH` (explicitly rejecting the Microsoft Store alias).
   - **Linux**: local venvs, `/usr/bin/python3`, `/usr/local/bin/python3`, pyenv/conda installs.
4. Each candidate is validated by actually trying to `import wntr` and `import numpy` (`testPythonHasWntr`) before being accepted; on Windows, candidates are also checked to be a "real" interpreter and not the Microsoft Store redirect stub.

The result is cached for the app session (`resetPythonPathCache()` exists to force re-detection, e.g. right after the in-app installer finishes).

A related helper, `getPythonStatus()`, builds a user-facing status report (`pythonFound`, `wntrAvailable`, `pythonVersion`, and platform-specific install instructions) that the UI can use to explain what's missing.

### Environment Variables

- `PYTHON_PATH` — absolute path to the Python executable with WNTR installed. Takes priority over auto-detection.
- `PYTHONPATH` / `PYTHONUNBUFFERED` — set internally by the wrapper when spawning the Python process; you normally don't need to set these yourself.

### Code Signing Mitigation (macOS)

When spawning the Python process, the wrapper:
- Avoids the system Python entirely
- Clears `DYLD_LIBRARY_PATH` to prevent native library conflicts
- Uses safe `spawn` options to avoid forking issues that trigger code-signing failures

## Troubleshooting

### "Python process was killed (SIGKILL)"
You're likely using the system Python with a code-signing conflict. Let Boorie repair the environment (Settings → the Python/Guardrails setup flow, which calls `setup:install`), or recreate `venv-wntr/` manually as shown above.

### "No module named 'wntr'"
The detected Python environment doesn't have WNTR installed.
1. Activate the correct environment (`venv-wntr` at the repo root, or whatever `PYTHON_PATH` points to)
2. Run `pip install wntr`
3. If needed, update `PYTHON_PATH` in `.env` to the venv interpreter

### "Failed to spawn Python process"
`PYTHON_PATH` is incorrect, or no Python executable could be found at the resolved path.
1. Check `PYTHON_PATH` in `.env`, if set
2. Confirm the path points to a real Python 3 executable (`python3 --version`)
3. If nothing is configured and auto-detection failed, install Python from python.org (Windows/Linux) or Homebrew (macOS) and restart Boorie — the in-app setup flow will pick it up

### No compatible Python (3.10 – 3.13) found
Install Python 3.10 – 3.13 system-wide so the in-app setup wizard has something to build the venv from, then restart Boorie.

## Development Tips

- Always use a virtual environment for these packages — never install WNTR/NumPy/SciPy into the system Python on macOS
- Keep `.env`'s `PYTHON_PATH` pointed at a working interpreter if you maintain a non-default environment
- The `venv-wntr/` directory is git-ignored; each machine builds its own

## Additional Resources

- [WNTR Documentation](https://wntr.readthedocs.io/)
- [Python Virtual Environments](https://docs.python.org/3/tutorial/venv.html)
- [macOS Code Signing](https://developer.apple.com/documentation/security/code_signing_services)
