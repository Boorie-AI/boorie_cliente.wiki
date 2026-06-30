# Guia de Configuració

## Descripció General

Boorie ofereix àmplies opcions de configuració per personalitzar l'aplicació segons els teus fluxos de treball específics d'enginyeria hidràulica, estàndards regionals i requisits d'equip. Una part de la configuració es gestiona des de la interfície de l'aplicació (**Ajustos**) i es desa de forma persistent (preferències d'usuari i proveïdors d'IA, xifrats a la base de dades); una altra part es defineix mitjançant variables d'entorn al fitxer `.env` abans d'arrencar l'aplicació.

## Ajustos de l'Aplicació

### 1. Ajustos Generals

Navega a **Ajustos** -> **General** per configurar:

#### Idioma i Localització
```json
{
  "language": "ca",           // en, es, ca
  "dateFormat": "YYYY-MM-DD", // Format ISO
  "numberFormat": "en-US",    // Configuració regional per a números
  "unitSystem": "metric"      // metric, imperial
}
```
Boorie utilitza i18next i té tres idiomes disponibles: anglès, espanyol i català (`src/locales/`).

#### Estàndards Regionals
- **Mèxic**: Estàndards NOM (NOM-127-SSA1, NOM-001-CONAGUA)
- **Colòmbia**: RAS 2000, Decret 1594
- **Espanya**: Estàndards UNE, CTE DB-HS
- **Internacional**: Estàndards ISO

#### Tema i Visualització
```json
{
  "theme": "light",           // light, dark, auto
  "fontSize": "medium",       // small, medium, large
  "compactMode": false,       // Reduir espaiat
  "animations": true          // Habilitar animacions de UI
}
```

### 2. Configuració de Proveïdors d'IA

Boorie suporta cinc proveïdors d'IA: **OpenAI**, **Anthropic**, **Google**, **OpenRouter** i **Ollama** (local). Els proveïdors es configuren des de **Ajustos** -> **Proveïdors AI**; les claus API s'emmagatzemen xifrades a la base de dades local, no en text pla.

#### Configuració d'OpenAI
```json
{
  "provider": "openai",
  "apiKey": "sk-your-openai-key",
  "model": "gpt-4o",
  "maxTokens": 4000,
  "temperature": 0.1,
  "timeout": 30000,
  "retries": 3
}
```

#### Configuració d'Anthropic Claude
```json
{
  "provider": "anthropic",
  "apiKey": "sk-ant-your-key",
  "model": "claude-sonnet-4-20250514",
  "maxTokens": 4000,
  "temperature": 0,
  "timeout": 30000
}
```

#### Configuració de Google Gemini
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

#### Configuració d'OpenRouter
```json
{
  "provider": "openrouter",
  "apiKey": "sk-or-your-key",
  "baseURL": "https://openrouter.ai/api/v1",
  "model": "anthropic/claude-3-sonnet",
  "temperature": 0.1
}
```

#### Configuració d'Ollama (IA Local)
```json
{
  "provider": "ollama",
  "baseURL": "http://localhost:11434",
  "model": "llama2:7b",
  "temperature": 0.1,
  "keepAlive": "5m"
}
```

Per a cada proveïdor, la llista de models disponibles es consulta dinàmicament contra l'API del proveïdor (o contra el servidor local d'Ollama); els valors anteriors són només exemples il·lustratius de la forma de l'objecte de configuració.

### 3. Configuració de WNTR

#### Entorn Python
```env
# Ruta de l'executable Python amb WNTR instal·lat (opcional)
# Es deixa buit/comentat si s'utilitza ./setup-python-wntr.sh (autoconfigurat)
PYTHON_PATH=/path/to/venv-wntr/bin/python
```

`PYTHON_PATH` és l'única variable d'entorn relacionada amb WNTR. Es configura automàticament en executar `./setup-python-wntr.sh`, que crea l'entorn virtual a `venv-wntr/` i actualitza el `.env`. Per verificar la instal·lació, executa `./check-python-wntr.js`; per llançar comandes dins de l'entorn, `./run-with-wntr.sh`.

#### Valors Predeterminats de Simulació

Aquests paràmetres es defineixen en llançar una simulació des del panell de WNTR, no com a variables d'entorn:

```json
{
  "hydraulic": {
    "duration": 86400,
    "timeStep": 3600,
    "solver": "PDD",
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

### 4. Configuració de Base de Dades

Boorie utilitza **SQLite** gestionat amb Prisma (`prisma/schema.prisma`, `provider = "sqlite"`), no PostgreSQL. La ubicació per defecte de la base de dades és `prisma/hydraulic.db` durant el desenvolupament; en producció, Electron la copia al directori de dades d'usuari de l'aplicació (`userData/hydraulic.db`) si encara no hi existeix. Pots sobreescriure la ubicació definint `DATABASE_URL` al `.env`.

## Configuració de Projectes

### 1. Plantilles de Projecte

#### Plantilla de Distribució d'Aigua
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
    "minPressure": 20,
    "maxPressure": 50,
    "maxVelocity": 3.0,
    "minVelocity": 0.3
  }
}
```

### 2. Paràmetres de Càlcul

#### Càlculs de Flux en Canonades
```json
{
  "friction": {
    "formula": "darcy-weisbach",
    "roughness": {
      "PVC": 0.0015,
      "HDPE": 0.007,
      "Steel": 0.045,
      "Cast_Iron": 0.25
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

## Seguretat

Boorie no implementa configuració de proxy HTTP ni polítiques de contrasenya/MFA pròpies. El model de seguretat real es basa en:

- **Autenticació OAuth2** amb Google i Microsoft (`electron/services/auth/`); els tokens es desen xifrats a la base de dades.
- **Aïllament de context** a Electron: el procés de renderització no té accés directe a Node.js; tota la comunicació amb el procés principal passa per IPC segur (`electron/preload.ts`).
- **Claus API xifrades** a la base de dades local, mai en text pla.
- **Llicència MIT** del codi font (definida a `package.json`).

## Analítiques i Monitoratge

### Microsoft Clarity
```env
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true
```

Aquestes són les úniques variables relacionades amb Clarity. Per defecte ja apunten al projecte de Clarity de Boorie; pots desactivar l'analítica establint `VITE_CLARITY_ENABLED=false`.

## Configuració de Mapes

### Configuració de Mapbox
```env
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9
```

Obtén el teu token d'accés a [https://account.mapbox.com/](https://account.mapbox.com/). És requerit per a la visualització geogràfica de xarxes (Mapbox GL); `VITE_DEFAULT_MAP_LNG`, `VITE_DEFAULT_MAP_LAT` i `VITE_DEFAULT_MAP_ZOOM` són opcionals i defineixen el centre/zoom inicial del mapa.

## Variables d'Entorn Completes

Aquestes són **totes** les variables d'entorn documentades a `.env.example`. No n'hi ha d'altres oficialment suportades; en particular, les claus dels proveïdors d'IA (OpenAI, Anthropic, Google, OpenRouter) i les credencials OAuth (Google, Microsoft) **no** es configuren via `.env`, sinó des de la interfície de l'aplicació, i es desen xifrades a la base de dades.

```env
# Base de Dades (requerida)
# SQLite gestionat amb Prisma. Encara que el format d'exemple sembli una cadena
# de connexió de PostgreSQL, el motor real és SQLite i espera una URL de tipus file:
DATABASE_URL="file:./prisma/hydraulic.db"

# Mapbox (requerida per a la visualització de xarxes)
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# Microsoft Clarity (opcional)
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true

# Python/WNTR (opcional, autoconfigurada per ./setup-python-wntr.sh)
PYTHON_PATH=/path/to/python/with/wntr

# Rendiment (opcional)
ENABLE_HARDWARE_ACCELERATION=true
```

## Solució de Problemes de Configuració

### Problemes Comuns

#### 1. La Connexió del Proveïdor d'IA Falla
- Verificar format i permisos de la clau API.
- Comprovar connectivitat de xarxa i configuració de tallafocs.
- Provar la connexió des de **Ajustos** -> **Proveïdors AI** abans d'establir-lo com a predeterminat.

#### 2. Problemes d'Integració WNTR
- Confirmar que `PYTHON_PATH` apunta a un intèrpret amb WNTR instal·lat.
- Verificar la instal·lació executant `./check-python-wntr.js` o `python -c "import wntr; print(wntr.__version__)"` dins de l'entorn virtual (`venv-wntr/`).
- Si hi ha errors de signatura de codi a macOS, assegura't d'utilitzar l'entorn virtual creat per `./setup-python-wntr.sh` i no el Python del sistema.

#### 3. Problemes de Connexió a Base de Dades
- Verificar permisos del fitxer de base de dades SQLite (`prisma/hydraulic.db` o la ruta indicada per `DATABASE_URL`).
- Comprovar disponibilitat d'espai al disc.
- Després de modificar `prisma/schema.prisma`, executar `npm run db:generate` i `npm run db:push` (o `npm run db:migrate` en producció).

#### 4. Problemes de Rendiment / Pantalla
- Si l'aplicació es tanca de forma inesperada (segmentation fault) o hi ha problemes de visualització, prova de desactivar l'acceleració per maquinari amb `ENABLE_HARDWARE_ACCELERATION=false` al `.env`.

---

**Propers Passos**: Explora [Solució de Problemes](Solucio-Problemes-CA.md) per a guies detallades de resolució de problemes.
