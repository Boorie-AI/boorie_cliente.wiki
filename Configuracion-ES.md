# Guía de Configuración

## Descripción General

Boorie ofrece amplias opciones de configuración para personalizar la aplicación según tus flujos de trabajo específicos de ingeniería hidráulica, estándares regionales y requisitos de equipo. Esta guía distingue entre **variables de entorno reales** (las que el código lee de `.env`) y **parámetros de dominio** usados internamente por el motor de cálculo y las plantillas de proyecto (que se gestionan desde la interfaz, no desde archivos de configuración manuales).

## Ajustes de la Aplicación

### 1. Ajustes Generales

Navega a **Ajustes** -> **General** para configurar idioma, formato de fecha/número y sistema de unidades, tema y estándares regionales.

#### Idioma y Localización
Boorie soporta tres idiomas mediante i18next: **English**, **Español (ES)** y **Català (CA)** (`src/locales/`).

#### Estándares Regionales
- **México**: Estándares NOM (NOM-127-SSA1, NOM-001-CONAGUA)
- **Colombia**: RAS 2000, Decreto 1594
- **España**: Estándares UNE, CTE DB-HS
- **Internacional**: Estándares ISO

### 2. Configuración de Proveedores IA

Los proveedores soportados son **OpenAI, Anthropic Claude, Google Gemini, OpenRouter y Ollama**. Se configuran principalmente desde **Ajustes → Proveedores IA**, donde la clave API se cifra y se guarda en la base de datos local (modelo `AIProvider` en Prisma).

#### Configuración de OpenAI (ejemplo conceptual)
```json
{
  "provider": "openai",
  "apiKey": "sk-tu-clave-de-openai",
  "model": "gpt-4-turbo-preview",
  "maxTokens": 4000,
  "temperature": 0.1
}
```

#### Configuración de Anthropic Claude (ejemplo conceptual)
```json
{
  "provider": "anthropic",
  "apiKey": "sk-ant-tu-clave",
  "model": "claude-3-5-sonnet-20241022",
  "maxTokens": 4000,
  "temperature": 0
}
```

#### Configuración de Google Gemini (ejemplo conceptual)
```json
{
  "provider": "google",
  "apiKey": "tu-clave-de-google",
  "model": "gemini-pro"
}
```

#### Configuración de OpenRouter (ejemplo conceptual)
```json
{
  "provider": "openrouter",
  "apiKey": "sk-or-tu-clave",
  "baseURL": "https://openrouter.ai/api/v1",
  "model": "anthropic/claude-3-sonnet"
}
```

#### Configuración de Ollama (IA Local)
```json
{
  "provider": "ollama",
  "baseURL": "http://127.0.0.1:11434",
  "model": "llama2:7b"
}
```

> Como alternativa de desarrollo, también pueden definirse `OPENAI_API_KEY` y `ANTHROPIC_API_KEY` como variables de entorno; el backend las usa como valor por defecto si no hay clave configurada en Ajustes.

### 3. Configuración WNTR

#### Entorno Python (variable de entorno real)
```env
# Ruta del ejecutable Python con WNTR instalado
PYTHON_PATH=/ruta/a/venv-wntr/bin/python
```

#### Valores Predeterminados de Simulación (parámetros de dominio, no variables de entorno)
```json
{
  "hydraulic": {
    "duration": 86400,          // 24 horas en segundos
    "timeStep": 3600,           // Paso de tiempo de 1 hora
    "solver": "PDD",            // PDD o DD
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

### 4. Configuración de Base de Datos

Boorie usa **SQLite a través de Prisma** (no PostgreSQL). La cadena de conexión se define en `.env`:

```env
DATABASE_URL="file:./dev.db"
```

#### Ajuste de Rendimiento (opcional, si administras la base de datos manualmente)
```sql
-- Ajustes de optimización de SQLite
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA cache_size = 10000;
PRAGMA temp_store = memory;
```

## Configuración de Proyectos

### 1. Plantillas de Proyecto

Estas plantillas describen los parámetros de dominio típicos que se configuran al crear un proyecto en la interfaz (no archivos de configuración independientes).

#### Plantilla de Distribución de Agua
```json
{
  "template": "water_distribution",
  "designCriteria": {
    "minPressure": 20,          // m
    "maxPressure": 50,          // m
    "maxVelocity": 3.0,         // m/s
    "peakFactor": 2.5,
    "fireFlowDuration": 120     // minutos
  },
  "materials": ["PVC", "HDPE", "Ductile_Iron"],
  "analysisTypes": ["hydraulic", "water_quality", "energy"],
  "reportFormats": ["technical", "executive", "regulatory"]
}
```

#### Plantilla de Recolección de Aguas Residuales
```json
{
  "template": "wastewater_collection",
  "designCriteria": {
    "minSlope": 0.5,            // %
    "maxVelocity": 5.0,         // m/s
    "minVelocity": 0.6,         // m/s
    "peakFactor": 4.0,
    "infiltration": 0.1         // L/s/km
  },
  "materials": ["PVC", "Concrete", "HDPE"],
  "analysisTypes": ["hydraulic", "capacity", "surcharge"]
}
```

### 2. Parámetros de Cálculo

#### Cálculos de Flujo en Tuberías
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

#### Configuración de Bombas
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

## Autenticación OAuth (Opcional)

Boorie soporta inicio de sesión OAuth2 con Google y Microsoft (`electron/services/auth/`). Variables de entorno reales:

```env
# Microsoft OAuth
MS_CLIENT_ID=tu_client_id_de_microsoft
MS_AUTHORITY=https://login.microsoftonline.com/common
MS_REDIRECT_URI=http://localhost:8020/auth/callback

# Google OAuth
GOOGLE_CLIENT_ID=tu_client_id_de_google
GOOGLE_CLIENT_SECRET=tu_client_secret_de_google
GOOGLE_REDIRECT_URI=http://localhost:8020/auth/google/callback
```

## Analíticas y Monitoreo

### Microsoft Clarity
```env
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true
```

Estas son las únicas variables de entorno reales que controlan Clarity; el resto de comportamiento (sampling, retención, anonimización) lo gestiona Microsoft Clarity en su propio panel.

## Configuración de Mapas

```env
VITE_MAPBOX_ACCESS_TOKEN=tu_token_de_mapbox
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9
```

### Visualización de Red (parámetros de dominio)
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

## Gestión de Archivos

### Importación/Exportación (parámetros de dominio)
```json
{
  "files": {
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

### Procesamiento de Documentos (Wisdom Center / RAG)
```json
{
  "documents": {
    "maxUploadSize": "50MB",
    "supportedTypes": [
      "pdf", "txt", "doc", "docx"
    ],
    "ragProcessing": {
      "chunkSize": 1000,
      "overlap": 200
    }
  }
}
```

## Variables de Entorno: Referencia Completa

Archivo `.env` completo, basado en `.env.example` y en las variables que el código realmente consume:

```env
# Base de Datos (Requerido) — SQLite vía Prisma
DATABASE_URL="file:./dev.db"

# Mapbox (Requerido para visualización geográfica)
VITE_MAPBOX_ACCESS_TOKEN=tu_token_de_mapbox
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# Microsoft Clarity (Opcional)
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true

# Python/WNTR (Opcional, autoconfigurado por ./setup-python-wntr.sh)
PYTHON_PATH=/ruta/a/venv-wntr/bin/python

# Rendimiento (Opcional)
ENABLE_HARDWARE_ACCELERATION=true

# Proveedores IA (Opcional, alternativa a configurarlos en Ajustes)
OPENAI_API_KEY=sk-tu-clave
ANTHROPIC_API_KEY=sk-ant-tu-clave

# OAuth (Opcional)
MS_CLIENT_ID=tu-client-id
GOOGLE_CLIENT_ID=tu-client-id
GOOGLE_CLIENT_SECRET=tu-client-secret
```

## Solución de Problemas de Configuración

### Problemas Comunes

#### 1. La Conexión del Proveedor IA Falla
- Verificar formato y permisos de la clave API
- Comprobar conectividad de red y configuración de firewall
- Validar que el proveedor esté correctamente seleccionado en Ajustes

#### 2. Problemas de Integración WNTR
- Confirmar que `PYTHON_PATH` apunta a un Python con WNTR instalado
- Verificar instalación: `python -c "import wntr; print(wntr.__version__)"`
- Ejecutar `./check-python-wntr.js` para diagnóstico automático

#### 3. Problemas de Conexión a Base de Datos
- Verificar permisos del archivo SQLite definido en `DATABASE_URL`
- Comprobar disponibilidad de espacio en disco
- Ejecutar `npm run db:generate` y `npm run db:push` tras cambios de esquema

#### 4. Problemas de Rendimiento
- Reducir la complejidad de la simulación (redes muy grandes)
- Desactivar la aceleración por hardware (`ENABLE_HARDWARE_ACCELERATION=false`)
- Cerrar otras aplicaciones que consuman memoria/CPU

---

**Próximos Pasos**: Explora [Solución de Problemas](Solucion-Problemas-ES.md) para guías detalladas de resolución de problemas.
