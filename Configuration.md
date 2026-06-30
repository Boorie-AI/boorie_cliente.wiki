# Configuration Guide

## 🔧 Overview

Boorie offers extensive configuration options to customize the application for your specific hydraulic engineering workflows, regional standards, and team requirements.

> **About this page**: The JSON blocks below illustrate Boorie's configuration concepts (settings categories, calculation parameters, project templates). The `.env` variables, the database engine, and the npm/shell scripts are verified directly against the current codebase (version 1.4.2). Where a feature described in older drafts of this page could not be confirmed in the code (for example a generic config export/import API or CLI flags), it is explicitly marked as **not currently implemented** rather than presented as fact.

## ⚙️ Application Settings

### 1. General Settings

Navigate to **Settings** → **General** to configure:

#### Language and Localization
```json
{
  "language": "en",           // en, es, ca
  "dateFormat": "YYYY-MM-DD", // ISO format
  "numberFormat": "en-US",    // Locale for numbers
  "unitSystem": "metric"      // metric, imperial
}
```

#### Regional Standards
- **Mexico**: NOM standards (NOM-127-SSA1, NOM-001-CONAGUA)
- **Colombia**: RAS 2000, Decreto 1594
- **Spain**: UNE standards, CTE DB-HS
- **International**: ISO standards

#### Theme and Display
```json
{
  "theme": "light",           // light, dark, auto
  "fontSize": "medium",       // small, medium, large
  "compactMode": false,       // Reduce spacing
  "animations": true          // Enable UI animations
}
```

### 2. AI Provider Configuration

Boorie supports multiple AI providers (OpenAI, Anthropic, Google, OpenRouter, Ollama), configured from **Settings → AI Providers**. The blocks below illustrate the shape of each provider's configuration; substitute current model identifiers for your provider when configuring the app.

#### OpenAI Setup
```json
{
  "provider": "openai",
  "apiKey": "sk-your-openai-key",
  "model": "gpt-4-turbo-preview",
  "maxTokens": 4000,
  "temperature": 0.1,
  "timeout": 30000,
  "retries": 3
}
```

#### Anthropic Claude Setup
```json
{
  "provider": "anthropic",
  "apiKey": "sk-ant-your-key",
  "model": "claude-3-sonnet-20240229",
  "maxTokens": 4000,
  "temperature": 0,
  "timeout": 30000
}
```

#### Google Gemini Setup
```json
{
  "provider": "google",
  "apiKey": "your-google-key",
  "model": "gemini-pro",
  "safetySettings": "block_few",
  "generationConfig": {
    "temperature": 0.1,
    "topP": 0.8,
    "topK": 10
  }
}
```

#### OpenRouter Setup
```json
{
  "provider": "openrouter",
  "apiKey": "sk-or-your-key",
  "baseURL": "https://openrouter.ai/api/v1",
  "model": "anthropic/claude-3-sonnet",
  "temperature": 0.1
}
```

#### Ollama (Local AI) Setup
```json
{
  "provider": "ollama",
  "baseURL": "http://localhost:11434",
  "model": "llama2:7b",
  "temperature": 0.1,
  "keepAlive": "5m"
}
```

### 3. WNTR Configuration

#### Python Environment
```env
# Python executable path (optional)
PYTHON_PATH=/path/to/venv-wntr/bin/python
```

Only `PYTHON_PATH` is an environment variable actually read by Boorie for WNTR. Point it at a Python interpreter that has `wntr` installed (see `docs/WNTR_PYTHON_SETUP.md` for a manual virtual-environment setup, since on macOS the system Python causes code-signing crashes with NumPy/SciPy). Simulation behavior (timeout, memory limits, temp directory) is controlled from the **Simulation Defaults** below, not via environment variables — earlier drafts of this page listed `WNTR_TIMEOUT`, `WNTR_MAX_MEMORY`, and `WNTR_TEMP_DIR` as `.env` settings; those are not read anywhere in the codebase and have been removed to avoid confusion.

#### Simulation Defaults
```json
{
  "hydraulic": {
    "duration": 86400,          // 24 hours in seconds
    "timeStep": 3600,           // 1 hour timestep
    "solver": "PDD",            // PDD or DD
    "accuracy": 0.001,
    "trials": 100,
    "checkFreq": 2
  },
  "quality": {
    "qualityType": "CHEMICAL",
    "chemicalName": "Chlorine",
    "units": "mg/L",
    "diffusivity": 1.0,
    "tolerance": 0.01
  }
}
```

### 4. Database Configuration

Boorie uses **SQLite** as its database engine — `prisma/schema.prisma` declares `provider = "sqlite"`. The repository's `.env.example` ships with a misleading placeholder (`DATABASE_URL=postgresql://username:password@localhost:5432/dbname`); that example is incorrect/outdated and should **not** be used. The correct format is a SQLite `file:` URL:

```env
DATABASE_URL="file:./prisma/hydraulic.db"
```

If `DATABASE_URL` is omitted, `electron/main.ts` falls back automatically to a `hydraulic.db` file inside the Electron user-data directory, so the variable is technically optional — but setting it explicitly is recommended for predictable project file locations.

#### SQLite Settings (conceptual application-level config)
```json
{
  "database": {
    "path": "./prisma/hydraulic.db",
    "backupEnabled": true,
    "backupInterval": "daily",    // daily, weekly, manual
    "maxBackups": 7,
    "vacuumInterval": "weekly"
  }
}
```

#### Performance Tuning
```sql
-- SQLite optimization settings
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA cache_size = 10000;
PRAGMA temp_store = memory;
```

## 🗂️ Project Configuration

### 1. Project Templates

#### Water Distribution Template
```json
{
  "name": "Water Distribution System",
  "type": "distribution",
  "standards": ["NOM-127-SSA1"],
  "units": {
    "flow": "L/s",
    "pressure": "m",
    "diameter": "mm",
    "length": "m"
  },
  "designCriteria": {
    "minPressure": 20,          // meters
    "maxPressure": 50,          // meters
    "maxVelocity": 3.0,         // m/s
    "minVelocity": 0.3          // m/s
  }
}
```

#### Wastewater Collection Template
```json
{
  "name": "Wastewater Collection",
  "type": "collection",
  "standards": ["NOM-001-ECOL"],
  "units": {
    "flow": "L/s",
    "slope": "%",
    "diameter": "mm"
  },
  "designCriteria": {
    "minSlope": 0.5,            // %
    "maxVelocity": 5.0,         // m/s
    "minVelocity": 0.6,         // m/s
    "fillRatio": 0.75           // dimensionless
  }
}
```

### 2. Calculation Parameters

#### Pipe Flow Calculations
```json
{
  "friction": {
    "formula": "darcy-weisbach",    // darcy-weisbach, hazen-williams
    "roughness": {
      "PVC": 0.0015,               // mm
      "HDPE": 0.007,               // mm
      "Steel": 0.045,              // mm
      "Cast_Iron": 0.25            // mm
    }
  },
  "minor_losses": {
    "enabled": true,
    "fittings": {
      "elbow_90": 0.9,
      "elbow_45": 0.4,
      "tee_through": 0.6,
      "gate_valve": 0.15
    }
  }
}
```

#### Pump Configuration
```json
{
  "pumps": {
    "efficiency": {
      "minimum": 0.65,
      "target": 0.80,
      "maximum": 0.90
    },
    "operating_range": {
      "min_flow_ratio": 0.5,
      "max_flow_ratio": 1.2
    },
    "vfd_enabled": true
  }
}
```

## 🌐 Network and Security

### 1. Proxy Configuration

#### Corporate Proxy Setup
```json
{
  "proxy": {
    "enabled": true,
    "host": "proxy.company.com",
    "port": 8080,
    "username": "your-username",
    "password": "encrypted-password",
    "bypass": ["localhost", "127.0.0.1", "*.local"]
  }
}
```

#### SSL/TLS Configuration
```json
{
  "tls": {
    "rejectUnauthorized": true,
    "certificatePath": "/path/to/cert.pem",
    "keyPath": "/path/to/key.pem",
    "caPath": "/path/to/ca.pem"
  }
}
```

### 2. Security Settings

#### Authentication
```json
{
  "auth": {
    "sessionTimeout": 3600,      // seconds
    "maxLoginAttempts": 5,
    "lockoutDuration": 900,      // seconds
    "requireMFA": false,
    "passwordPolicy": {
      "minLength": 8,
      "requireUppercase": true,
      "requireLowercase": true,
      "requireNumbers": true,
      "requireSymbols": false
    }
  }
}
```

Boorie supports OAuth2 sign-in with Google and Microsoft accounts (`electron/services/auth/google.auth.service.ts` and `electron/services/auth/microsoft.auth.service.ts`). These are optional and only needed if you want account-based sign-in — see the environment variable table below.

#### Data Encryption
```json
{
  "encryption": {
    "algorithm": "AES-256-GCM",
    "keyDerivation": "PBKDF2",
    "iterations": 100000,
    "saltLength": 32
  }
}
```

## 📊 Analytics and Monitoring

### 1. Microsoft Clarity
```env
# Clarity configuration
VITE_CLARITY_PROJECT_ID=ts4zpakpjj   # default project ID shipped in .env.example
VITE_CLARITY_ENABLED=true
```

### 2. Performance Monitoring
```json
{
  "monitoring": {
    "enableMetrics": true,
    "sampleRate": 0.1,
    "logLevel": "info",        // debug, info, warn, error
    "maxLogSize": "10MB",
    "logRetention": "30d"
  }
}
```

### 3. Usage Analytics
```json
{
  "analytics": {
    "trackEvents": true,
    "trackPerformance": true,
    "trackErrors": true,
    "anonymizeData": true,
    "dataRetention": "1y"
  }
}
```

## 🗺️ Mapping Configuration

### 1. Mapbox Setup
```env
# Mapbox configuration (VITE_MAPBOX_ACCESS_TOKEN is required for network visualization)
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_token
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9
```

Get a Mapbox token from https://account.mapbox.com/. The `VITE_DEFAULT_MAP_*` variables are optional; the values shown above are the project's actual defaults.

### 2. Network Visualization
```json
{
  "visualization": {
    "defaultLayout": "spring",    // spring, hierarchical, circular
    "nodeSize": {
      "junction": 10,
      "reservoir": 15,
      "tank": 12
    },
    "edgeWidth": {
      "pipe": 2,
      "pump": 4,
      "valve": 3
    },
    "colorSchemes": {
      "pressure": ["#ff0000", "#ffff00", "#00ff00"],
      "flow": ["#0000ff", "#ffffff", "#ff0000"],
      "velocity": ["#800080", "#ff1493", "#ff6347"]
    }
  }
}
```

## 📂 File Management

### 1. Import/Export Settings
```json
{
  "files": {
    "autoBackup": true,
    "backupInterval": 300,       // seconds
    "maxFileSize": "100MB",
    "supportedFormats": [
      ".inp", ".net", ".wn",
      ".json", ".csv", ".xlsx"
    ],
    "exportFormats": [
      "epanet", "json", "csv", "pdf"
    ]
  }
}
```

### 2. Document Processing
```json
{
  "documents": {
    "ocrEnabled": true,
    "maxUploadSize": "50MB",
    "supportedTypes": [
      "pdf", "docx", "xlsx",
      "jpg", "png", "tiff"
    ],
    "ragProcessing": {
      "chunkSize": 1000,
      "overlap": 200,
      "embeddingModel": "text-embedding-ada-002"
    }
  }
}
```

Document upload and RAG indexing power the **Unified Wisdom Center** (`src/components/wisdom/UnifiedWisdomPanel.tsx`), which supports PDF, TXT, DOC, and DOCX formats and both OpenAI and Ollama embedding providers.

## 🔧 Advanced Configuration

### 1. Environment Variables

Copy `.env.example` to `.env` at the project root and fill in the values below. This table reflects the variables actually read by the application:

| Variable | Required | Default | Notes |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | SQLite connection string, e.g. `file:./prisma/hydraulic.db`. **Ignore** the `postgresql://...` example in `.env.example` — Boorie's `prisma/schema.prisma` uses `provider = "sqlite"`, not PostgreSQL. |
| `VITE_MAPBOX_ACCESS_TOKEN` | Yes | — | Mapbox token for network visualization. Get one at https://account.mapbox.com/ |
| `VITE_DEFAULT_MAP_LNG` | No | `-70.9` | Default map center longitude |
| `VITE_DEFAULT_MAP_LAT` | No | `42.35` | Default map center latitude |
| `VITE_DEFAULT_MAP_ZOOM` | No | `9` | Default map zoom level |
| `VITE_CLARITY_PROJECT_ID` | No | `ts4zpakpjj` | Microsoft Clarity analytics project ID |
| `VITE_CLARITY_ENABLED` | No | `true` | Enable/disable Clarity analytics |
| `PYTHON_PATH` | No | auto-configured | Path to a Python executable with WNTR installed. Leave unset if you used `./setup-python-wntr.sh`. |
| `ENABLE_HARDWARE_ACCELERATION` | No | `true` | Set to `false` if the app crashes or shows display issues |
| `NODE_ENV` | No | — | Standard Node environment flag, read by `backend/utils/logger.ts` for log gating |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | No | — | OAuth2 credentials for Google sign-in, read by `electron/services/auth/google.auth.service.ts`. Not present in `.env.example`; add only if you need Google login. |
| `GOOGLE_REDIRECT_URI` | No | `http://localhost:8020/auth/google/callback` | Override for the Google OAuth redirect URI |
| `MS_CLIENT_ID` | No | — | OAuth2 client ID for Microsoft sign-in, read by `electron/services/auth/microsoft.auth.service.ts` |
| `MS_AUTHORITY` | No | `https://login.microsoftonline.com/common` | Microsoft identity authority override |
| `MS_REDIRECT_URI` | No | `http://localhost:8020/auth/callback` | Override for the Microsoft OAuth redirect URI |

Complete example:

```env
# =============================================================================
# Boorie - Environment Configuration
# =============================================================================

# Database (Required)
# Boorie uses SQLite (see prisma/schema.prisma). Use a SQLite "file:" URL.
DATABASE_URL="file:./prisma/hydraulic.db"

# =============================================================================
# Mapbox Configuration (Required for network visualization)
# =============================================================================
# Get your access token from https://account.mapbox.com/
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here

# Optional: Default map center coordinates
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# =============================================================================
# Microsoft Clarity Analytics (Optional)
# =============================================================================
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true

# =============================================================================
# Python/WNTR Configuration (Optional)
# =============================================================================
# Path to a Python executable with WNTR installed (see docs/WNTR_PYTHON_SETUP.md)
# PYTHON_PATH=/path/to/python/with/wntr

# =============================================================================
# Performance Configuration (Optional)
# =============================================================================
ENABLE_HARDWARE_ACCELERATION=true

# =============================================================================
# Node environment (Optional)
# =============================================================================
NODE_ENV=production

# =============================================================================
# OAuth2 sign-in (Optional, advanced — only needed for Google/Microsoft login)
# =============================================================================
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-secret
MS_CLIENT_ID=your-ms-client-id
```

### 2. Configuration File Schema (conceptual)

The settings categories above (general, AI providers, hydraulics, security, etc.) illustrate Boorie's internal configuration model. A unified, user-editable `~/.boorie/config.json` file with `export`/`import`/`reset`/`validate` APIs is **not currently implemented** in the codebase — application settings are instead persisted per-feature through IPC handlers (for example `db-get-settings` and the per-domain settings handlers exposed in `electron/preload.ts`). If you need to inspect or back up your configuration today, back up your SQLite database file (`hydraulic.db`) and your `.env` file instead.

### 3. Command Line Options

CLI flags such as `--dev`, `--config=`, `--debug`, `--disable-gpu`, `--user-data-dir`, `--headless`, and `--verbose --log-file=` are **not implemented** in the current Electron entry point (`electron/main.ts`) and should not be relied on. To control startup behavior, use the npm scripts below and the documented `.env` variables instead (for example `ENABLE_HARDWARE_ACCELERATION=false` to disable GPU acceleration, or `NODE_ENV=development` for verbose logging).

## 🛠️ Project Scripts

### npm scripts (`package.json`)

| Script | Purpose |
|---|---|
| `npm run dev` | Start the full development environment (Vite + Electron) via `scripts/dev-runner.js` |
| `npm run dev:vite` | Run the Vite frontend only (http://localhost:3000) |
| `npm run dev:electron` | Build the Electron TypeScript and launch Electron only (requires Vite running) |
| `npm run build` | Build both frontend and Electron |
| `npm run build:vite` | Build the frontend only |
| `npm run build:electron` | Compile Electron TypeScript and run `electron-builder` |
| `npm run build:app` | Run `electron-builder` to create distributable packages |
| `npm run dist` | Full build followed by `electron-builder` packaging |
| `npm run lint` | Run ESLint checks |
| `npm run lint:fix` | Auto-fix ESLint issues |
| `npm run typecheck` | TypeScript type checking (`tsc --noEmit`) |
| `npm run db:generate` | Generate the Prisma client (`prisma generate`) |
| `npm run db:push` | Push schema changes to the database (`prisma db push`) |
| `npm run db:migrate` | Run database migrations (`prisma migrate dev`) |

Note: the standalone shell scripts referenced in some older docs (`setup-python-wntr.sh`, `activate-wntr.sh`, `run-with-wntr.sh`, `check-python-wntr.js`, `dev-start.sh`, `build-complete.sh`, `build-electron-proper.sh`) were removed from the repository as of the v1.2.0 release. For WNTR/Python setup today, configure `PYTHON_PATH` manually in `.env` to point at a Python interpreter with `wntr` installed (see `docs/WNTR_PYTHON_SETUP.md`), and use the npm scripts above for development and builds.

## 🚨 Troubleshooting Configuration

### Common Issues

#### 1. AI Provider Connection Fails
- Verify API key format and permissions
- Check network connectivity and firewall settings
- Validate provider-specific configuration parameters

#### 2. WNTR Integration Issues
- Confirm `PYTHON_PATH` is correct (or unset, to use the auto-configured environment)
- Verify WNTR installation: `python -c "import wntr; print(wntr.__version__)"`
- Check file permissions for temp directory

#### 3. Database Connection Problems
- Confirm `DATABASE_URL` uses the SQLite `file:` format (e.g. `file:./prisma/hydraulic.db`), not a `postgresql://` URL
- Verify database file permissions
- Check disk space availability
- Ensure SQLite version compatibility

#### 4. Performance Issues
- Reduce simulation complexity
- Disable hardware acceleration (`ENABLE_HARDWARE_ACCELERATION=false`) if you see rendering crashes
- Disable unnecessary features

---

For further help, open a [GitHub Issue](https://github.com/Boorie-AI/boorie_cliente/issues) or start a [GitHub Discussion](https://github.com/Boorie-AI/boorie_cliente/discussions).

**Next Steps**: Explore [Troubleshooting](Troubleshooting.md) for detailed problem-solving guides.
