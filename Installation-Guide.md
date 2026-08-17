# Installation Guide

## 📦 System Requirements

### Minimum Requirements
- **RAM**: 4 GB minimum, 8 GB recommended
- **Storage**: 2 GB free space minimum
- **Network**: Internet connection for AI providers and updates

### Platform-Specific Requirements

#### 🍎 macOS
- **Architecture**: Apple Silicon (ARM64 — M1/M2/M3/M4). The published installer targets `arm64`; an Intel build is not currently published on the [releases page](https://github.com/Boorie-AI/boorie_cliente/releases).
- **Additional**: Xcode Command Line Tools (only required if you build from source)

#### 🪟 Windows
- **Version**: Windows 10 or later
- **Architecture**: x64 (64-bit)
- **Additional**: Microsoft Visual C++ Redistributable (only required if you build from source)

#### 🐧 Linux
- **Format**: AppImage (x64) — runs on most modern distributions without installation
- **Architecture**: x64 (64-bit)
- **Dependencies**: glibc, GTK 3.0+, the usual Electron/Chromium runtime libraries (see [Troubleshooting](#-troubleshooting) below)

### Python Requirements (for WNTR and the AI guardrails stack)
- **Python**: 3.10, 3.11, 3.12, or 3.13 (detected automatically — see [Python Environment Setup](#-python-environment-setup))
- **Packages installed automatically**: `numpy`, `scipy`, `pandas`, `networkx`, `wntr`, `milvus-lite`, `langchain-ollama`, `langchain-nvidia-ai-endpoints`, `nemoguardrails`

You do **not** need to install Python yourself before running the pre-built installers — Boorie detects a system Python 3.10 – 3.13 and sets up an isolated virtual environment for you on first launch (details below). Python is only a hard prerequisite if you plan to **build from source**.

## 🚀 Quick Installation

### Option 1: Download Pre-built Binaries (Recommended)

The current source on `main` is **v1.4.2**; the latest release with downloadable installers is **v1.4.1**.

1. **Visit the Releases Page**
   - Go to: [GitHub Releases](https://github.com/Boorie-AI/boorie_cliente/releases)
   - Download the installer for your platform from the table below, or grab the latest one directly from the releases page

| Platform | Architecture | Download |
|----------|-------------|----------|
| 🍎 macOS | ARM64 (M1/M2/M3) | [Boorie-1.4.1-arm64.dmg](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1-arm64.dmg) |
| 🪟 Windows | x64 | [Boorie Setup 1.4.1.exe](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie.Setup.1.4.1.exe) |
| 🐧 Linux | x64 | [Boorie-1.4.1.AppImage](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1.AppImage) |

2. **Install for Your Platform**

   #### macOS Installation
   ```bash
   # Download and install
   curl -L -o Boorie.dmg https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1-arm64.dmg
   open Boorie.dmg
   # Drag Boorie.app to the Applications folder, then eject the disk image
   ```

   #### Linux Installation
   ```bash
   # Download the AppImage
   wget https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1.AppImage

   # Make it executable and run it directly (no installation step needed)
   chmod +x Boorie-1.4.1.AppImage
   ./Boorie-1.4.1.AppImage
   ```

   #### Windows Installation
   ```powershell
   # Download the installer from the releases page (or via PowerShell):
   Invoke-WebRequest -Uri "https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie.Setup.1.4.1.exe" -OutFile "Boorie-Setup-1.4.1.exe"

   # Run the NSIS installer and follow the setup wizard
   .\Boorie-Setup-1.4.1.exe
   ```

### Option 2: Build from Source

1. **Prerequisites**
   - Node.js 18+ and npm
   - Python 3.10 – 3.13 with pip (only required to satisfy WNTR/guardrails dependencies — the in-app setup wizard will install the packages for you)
   - Git

2. **Clone Repository**
   ```bash
   git clone https://github.com/Boorie-AI/boorie_cliente.git
   cd boorie_cliente
   ```

3. **Install Dependencies**
   ```bash
   npm install
   ```
   This also runs `prisma generate` automatically via the `postinstall` script.

4. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration (see Configuration below)
   ```

5. **Initialize the Database**
   ```bash
   npm run db:generate
   npm run db:push
   ```

6. **Run in Development Mode** (recommended for a first test)
   ```bash
   npm run dev
   ```

7. **Or Build and Package for Distribution**
   ```bash
   npm run build      # Build frontend (Vite) + Electron main process (tsc)
   npm run dist        # Build everything and package with electron-builder
   # npm run build:app can be used on its own to re-package without rebuilding
   ```

   Python/WNTR setup does **not** need a separate script — see the next section.

## 🐍 Python Environment Setup

Older versions of this guide referenced standalone shell scripts (`setup-python-wntr.sh`, `activate-wntr.sh`, `run-with-wntr.sh`, `check-python-wntr.js`). **Those scripts were removed from the repository** and replaced by an in-app **Setup Wizard** — there is nothing to run manually from a terminal in the common case.

### Automatic Setup (default, no terminal needed)

On every app start, `electron/handlers/setup.handler.ts` checks whether the required Python packages are present:

1. It looks for a system Python 3.10 – 3.13 (checking common locations such as Homebrew, `/usr/bin/python3`, the Microsoft Store/`AppData` Python on Windows, etc.).
2. It creates (or reuses) an isolated virtual environment:
   - In a source checkout, it reuses the repo's own `venv-wntr/` folder if present.
   - In an installed/packaged app, it creates `venv-wntr/` inside the OS-specific Electron `userData` directory (writable after installation, unlike the app bundle itself).
3. If any required package is missing, the frontend (`src/App.tsx`) shows the **Setup Wizard** (`src/components/setup/SetupWizard.tsx`) as a full-screen step before you can use the chat. Click **"Instalar dependencias"** ("Install dependencies") and the wizard installs the missing packages one by one, streaming live progress.
4. You can skip the guardrails-related packages ("Continuar sin guardrails") and use core hydraulic features without the AI safety/guardrails stack, but WNTR itself still requires `numpy`, `scipy`, `pandas`, `networkx`, and `wntr` to be installed.

If setup ever needs to be re-run (e.g. after a Python upgrade or a broken `venv-wntr`), open **Settings → Guardrails** inside Boorie and trigger the install again — no terminal required.

### Manual / Advanced Setup

If you prefer to manage your own Python environment (or are scripting a CI/headless build), you can still do it manually and point Boorie at it:

```bash
# Create a virtual environment
python3 -m venv venv-wntr

# Activate it
source venv-wntr/bin/activate        # macOS/Linux
venv-wntr\Scripts\activate           # Windows

# Install the same packages the Setup Wizard installs
pip install --upgrade pip
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 wntr>=0.5.0
pip install milvus-lite>=2.5.1 langchain-ollama>=0.2.0
pip install langchain-nvidia-ai-endpoints>=0.3.0 nemoguardrails>=0.10.0
```

Then tell Boorie where to find it by setting `PYTHON_PATH` in `.env`:

```bash
echo "PYTHON_PATH=$(which python)" >> .env
```

`backend/services/hydraulic/pythonDetector.ts` reads `PYTHON_PATH` first and falls back to scanning common Homebrew/system/conda locations only if it isn't set — this is the same logic used by `wntrWrapper.ts` to spawn the WNTR Python process at runtime, independent of the Setup Wizard.

> **Why a virtual environment at all?** On macOS, system Python combined with compiled scientific libraries (NumPy/SciPy/WNTR) can trigger code-signing crashes (`EXC_BAD_ACCESS … CODESIGNING`). An isolated `venv-wntr/` avoids this.

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root (or copy `.env.example`):

```env
# Database (Required)
# Boorie uses SQLite via Prisma — this is a local file path, not a server connection string.
DATABASE_URL="file:./prisma/hydraulic.db"

# Mapbox Configuration (Required for network visualization)
# Get your access token from https://account.mapbox.com/
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here

# Optional: default map center
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# Microsoft Clarity Analytics (Optional)
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true

# Python Configuration (Optional)
# Leave unset to let the in-app Setup Wizard auto-detect/create venv-wntr/.
# Only set this if you manage your own Python environment (see above).
# PYTHON_PATH=/path/to/your/venv-wntr/bin/python

# Performance (Optional)
ENABLE_HARDWARE_ACCELERATION=true
```

AI provider API keys (OpenAI, Anthropic, Google, OpenRouter) and OAuth credentials are **not** configured via `.env` — they are entered and encrypted from inside the app (Settings → AI Providers / Authentication), not as plain environment variables.

### Database Initialization

```bash
# Generate the Prisma client
npm run db:generate

# Push the schema to the local SQLite database
npm run db:push

# (Production-style migrations, if you maintain a migration history)
npm run db:migrate
```

## 🧪 Verification

### Test Installation

1. **Launch Boorie**
   ```bash
   # Development mode
   npm run dev

   # Production build (after npm run dist)
   # electron-builder writes output under dist-electron/ (exact subfolder depends on platform/arch):
   open ./dist-electron/*/Boorie.app            # macOS
   ./dist-electron/Boorie-*.AppImage             # Linux
   # Windows: run the generated "Boorie Setup *.exe" from dist-electron/, then launch from the Start Menu
   ```

2. **Confirm the Python/WNTR Setup Wizard Completes**
   - On first launch, the Setup Wizard should detect Python and finish installing packages without errors.
   - If it reports "No se encontró un Python compatible (3.10 – 3.13)", install Python from [python.org](https://www.python.org/) (or `brew install python@3.11` on macOS) and relaunch.

3. **Test WNTR Integration**
   - Open a hydraulic/network project in the app and import one of the sample EPANET files bundled in `test-files/` (e.g. `Net1v3.inp` or `simple-network.inp`) to confirm the bundled WNTR engine can load and simulate a network.

4. **Test Core Features**
   - ✅ Application launches successfully
   - ✅ Setup Wizard completes (or you explicitly skipped guardrails)
   - ✅ AI providers can be configured in Settings
   - ✅ EPANET files can be imported
   - ✅ Network visualization works
   - ✅ Projects can be created

5. **(Source checkouts) Run the automated test suite**
   ```bash
   npm run test           # Vitest, single run
   npm run test:watch     # Watch mode
   npm run test:coverage  # With coverage report
   ```

### Common Verification Issues

#### Python/WNTR Issues
```bash
# Check Python version (Boorie requires 3.9+)
python3 --version

# Check WNTR installation inside the venv Boorie created
venv-wntr/bin/python -c "import wntr; print(wntr.__version__)"   # macOS/Linux
venv-wntr\Scripts\python -c "import wntr; print(wntr.__version__)"  # Windows

# Reinstall if needed
venv-wntr/bin/python -m pip install --upgrade --force-reinstall wntr
```
If the venv is corrupted, the simplest fix is usually to delete it and re-run the Setup Wizard from **Settings → Guardrails**:
```bash
rm -rf venv-wntr   # or the venv-wntr/ under your OS's userData dir for an installed app
```

#### Node.js Issues
```bash
# Check Node.js version (18+ required)
node --version
npm --version

# Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## 🛠️ Development Environment

### Additional Setup for Contributors

1. **Editor/IDE tooling** — ESLint and TypeScript are already project dependencies (`npm install` is enough); you don't need to install them globally. Use your editor's ESLint/TypeScript integration:
   - **VS Code**: Install the ESLint and Prisma extensions
   - **WebStorm**: Enable the bundled TypeScript and ESLint integrations
   - **Vim/Neovim**: Set up an LSP client (e.g. `typescript-language-server`) pointed at the project's `tsconfig.json`

2. **Verify code quality before committing**
   ```bash
   npm run lint
   npm run typecheck
   ```

### Build Scripts

```bash
# Development
npm run dev              # Start full dev environment (Vite + Electron, scripts/dev-runner.js)
npm run dev:vite         # Frontend only (http://localhost:3000)
npm run dev:electron     # Electron only (expects Vite already running on :3000)

# Building
npm run build            # Build frontend (Vite) + Electron main process (tsc)
npm run build:vite       # Build frontend only
npm run build:electron   # Compile Electron main process + run electron-builder

# Distribution
npm run build:app        # electron-builder packaging only (no rebuild)
npm run dist              # Full build + package (DMG / NSIS / AppImage)

# Quality
npm run lint              # ESLint
npm run lint:fix          # ESLint with auto-fix
npm run typecheck         # TypeScript type checking (tsc --noEmit)

# Tests
npm run test               # Vitest
npm run test:watch
npm run test:coverage
```

## 🚨 Troubleshooting

### Common Installation Issues

#### Issue: npm install fails
```bash
# Solution 1: Clear cache
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Solution 2: Use the default public registry
npm install --registry https://registry.npmjs.org/
```

#### Issue: Python/WNTR not detected
```bash
# Solution: Verify there's a Python 3.10 – 3.13 on PATH
which python3
python3 --version

# If you're managing Python manually, point Boorie at it explicitly
echo "PYTHON_PATH=$(which python3)" >> .env
```
Otherwise, let the in-app Setup Wizard handle it — most "not found" issues are resolved by installing Python from [python.org](https://www.python.org/) and relaunching Boorie.

#### Issue: Electron fails to start (built from source)
```bash
# Rebuild native modules against Electron's Node/ABI version
npx electron-rebuild
```

#### Issue: Build fails on Windows
```powershell
# Install the C++ build toolchain via Visual Studio Build Tools
# (the old "windows-build-tools" npm package is deprecated and unmaintained — do not use it)
# Download: Visual Studio Installer -> "Desktop development with C++" workload
```

### Platform-Specific Issues

#### macOS
- **Gatekeeper/quarantine**: if macOS refuses to open the app ("can't be opened because it is from an unidentified developer"), remove the quarantine attribute: `xattr -d com.apple.quarantine /Applications/Boorie.app`
- **Permissions**: grant any requested accessibility/file-access permissions in System Settings → Privacy & Security
- **Build from source**: requires Xcode Command Line Tools (`xcode-select --install`)

#### Linux
- **Missing libraries** for the AppImage's bundled Electron/Chromium runtime:
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libgtk-3-0 libgbm1 libnss3 libasound2

  # Fedora/RHEL
  sudo dnf install gtk3 libXrandr libXdamage nss alsa-lib
  ```
- If the AppImage won't launch, make sure it's executable (`chmod +x Boorie-1.4.1.AppImage`) and that `libfuse2` is installed (required by many AppImages on newer distros).

#### Windows
- **Antivirus/SmartScreen**: unsigned or newly-released installers can be flagged; add an exception or click "More info → Run anyway" if you trust the source
- **Permissions**: run the installer as administrator if you hit permission errors writing to `Program Files`
- **Build from source**: requires the Visual C++ Redistributable and, for native module compilation, the Visual Studio C++ build tools described above

### Getting Help

1. **Check Documentation**
   - [Wiki Home](Home.md)
   - [Troubleshooting](Troubleshooting.md)
   - [Quick Start](Quick-Start.md)

2. **Search or Open Issues**
   - [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
   - [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)

3. **Product Information**
   - Official site: [boorie.es](https://www.boorie.es/)

## 🔄 Updates

### Automatic Updates
Boorie includes an auto-updater (`electron-updater`) that checks for new versions:
- Updates are downloaded in the background
- You're notified when an update is available
- Updates can be installed with one click

### Manual Updates
1. Download the latest installer from [Releases](https://github.com/Boorie-AI/boorie_cliente/releases)
2. Install over your existing installation (macOS/Windows) or replace the AppImage file (Linux)
3. Restart Boorie

### Development Updates
```bash
# Update to the latest main branch
git pull origin main
npm install
npm run db:generate
npm run build
```

---

**Next Steps**: After successful installation, proceed to [Quick Start](Quick-Start.md) to begin using Boorie.
