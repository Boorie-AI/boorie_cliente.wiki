# Guía de Solución de Problemas

## Descripción General

Esta guía completa de solución de problemas ayuda a resolver problemas comunes con Boorie. Los problemas están organizados por categoría con soluciones paso a paso.

## Problemas de la Aplicación

### 1. La Aplicación No Inicia

#### **Síntomas**
- La aplicación se cierra inesperadamente al iniciar
- Mensajes de error durante el lanzamiento
- La ventana no aparece

#### **Soluciones**

**Verificar Requisitos del Sistema**
```bash
# Verificar versión de Node.js (necesaria solo si compilas desde el código fuente)
node --version  # Debe ser 18.x o superior

# Verificar memoria disponible
free -h  # Linux
vm_stat  # macOS
```

**Limpiar Datos de la Aplicación**

Boorie guarda sus datos (base de datos local, logs, caché) en el directorio estándar de datos de usuario de Electron:
- **macOS**: `~/Library/Application Support/Boorie`
- **Windows**: `%APPDATA%\Boorie`
- **Linux**: `~/.config/Boorie`

```bash
# macOS/Linux: respaldar antes de borrar
mv "~/Library/Application Support/Boorie" "~/Library/Application Support/Boorie.backup"  # macOS
```

**Ejecutar en Modo de Depuración**

```bash
# En desarrollo, ejecuta con NODE_ENV=development para registro detallado
NODE_ENV=development npm run dev

# Abre las DevTools de Chrome (Ctrl+Shift+I / Cmd+Option+I) para ver la consola del renderer
# Revisa la consola del proceso principal de Electron para errores del backend
```

**Restablecer Configuración**

Si los ajustes parecen corruptos, respalda y elimina la carpeta de datos de usuario indicada arriba, y vuelve a abrir Boorie para regenerarla desde cero (esto también elimina la base de datos local, así que haz una copia primero).

### 2. Problemas de Rendimiento

#### **Síntomas**
- Respuesta lenta de la aplicación
- Alto uso de CPU/memoria
- Congelamiento durante operaciones

#### **Soluciones**

**Monitorear Uso de Recursos**
```bash
# Verificar recursos del proceso
ps aux | grep -i boorie
top -p $(pgrep -i boorie)

# En Windows
tasklist | findstr Boorie
```

**Desactivar Aceleración por Hardware**

Si sospechas que la GPU está causando problemas de rendimiento o renderizado, desactívala en `.env`:
```env
ENABLE_HARDWARE_ACCELERATION=false
```

**Limpiar Archivos Temporales**
```bash
# Limpiar directorios temporales del sistema usados por WNTR
rm -rf /tmp/wntr-*
```

### 3. Problemas de Visualización de Ventana

#### **Síntomas**
- Pantalla en blanco
- Elementos de UI faltantes
- Problemas de escala

#### **Soluciones**

**Desactivar Aceleración por Hardware**

Vía variable de entorno (recomendado):
```env
ENABLE_HARDWARE_ACCELERATION=false
```

**Restablecer Estado de Ventana**
```javascript
// En la consola de DevTools (Ctrl+Shift+I)
localStorage.removeItem('window-state');
location.reload();
```

**Verificar Ajustes de Pantalla**
```bash
# Verificar configuración de pantalla
xrandr  # Linux
system_profiler SPDisplaysDataType  # macOS
```

## Problemas con Proveedores IA

### 1. Fallos de Conexión API

#### **Síntomas**
- "Error al conectar con el proveedor IA"
- Errores de tiempo de espera
- Fallos de autenticación

#### **Soluciones**

**Verificar Claves API**
```bash
# Probar conexión OpenAI
curl -H "Authorization: Bearer sk-tu-clave" \
  https://api.openai.com/v1/models

# Probar conexión Anthropic
curl -H "x-api-key: sk-ant-tu-clave" \
  -H "anthropic-version: 2023-06-01" \
  https://api.anthropic.com/v1/models
```

**Verificar Conectividad de Red**
```bash
# Probar conexión a internet
ping api.openai.com
nslookup api.anthropic.com
```

**Revisar la Configuración del Proveedor**
- Confirma que la clave API está guardada correctamente en **Ajustes → Proveedores IA**
- Si usas variables de entorno (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`), confirma que `.env` se cargó correctamente
- Prueba con un proveedor diferente para aislar el problema

### 2. Calidad de Respuesta Deficiente

#### **Síntomas**
- Respuestas irrelevantes
- Errores de cálculo
- Respuestas incompletas

#### **Soluciones**

**Optimizar Prompts**
```typescript
// Proporcionar más contexto
const prompt = `
Como ingeniero hidráulico trabajando en un sistema de distribución de agua en México:
- La red tiene 150 nodos y 200 tuberías
- Presión de diseño: 20-50 m
- Caudales: 50-300 L/s
- Siguiendo estándares NOM-127-SSA1

Pregunta: ${userQuestion}
`;
```

**Ajustar Parámetros del Modelo**
```json
{
  "temperature": 0.1,     // Más preciso
  "maxTokens": 4000       // Respuestas más largas
}
```

**Cambiar Modelos**
- Para cálculos: usa el modelo "grande" de la familia (GPT-4, Claude Sonnet/Opus)
- Para tareas rápidas o económicas: usa el modelo "ligero" (GPT-3.5/4o-mini, Claude Haiku)

### 3. Problemas de Límite de Tasa

#### **Síntomas**
- Errores de "límite de tasa excedido"
- Tiempos de respuesta lentos
- Rechazos de solicitudes

#### **Soluciones**
- Espera unos segundos y reintenta
- Cambia temporalmente a otro proveedor configurado
- Revisa tu plan/cuota en el panel del proveedor (OpenAI, Anthropic, etc.)

## Problemas con Python/WNTR

### 1. Problemas del Entorno Python

#### **Síntomas**
- Errores de "Python no encontrado"
- Errores de importación para WNTR
- Problemas de compatibilidad de versión

#### **Soluciones**

**Verificar Instalación de Python**
```bash
# Verificar versión de Python
python --version
python3 --version

# Verificar instalación de WNTR
python -c "import wntr; print(wntr.__version__)"

# Listar paquetes instalados
pip list | grep -E "(numpy|scipy|pandas|networkx|wntr)"
```

**Recrear Entorno Virtual**
```bash
# Eliminar entorno existente
rm -rf venv-wntr

# Crear nuevo entorno
python3 -m venv venv-wntr
source venv-wntr/bin/activate

# Instalar dependencias
pip install --upgrade pip
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0
```

**Actualizar Ruta del Entorno**
```bash
# Encontrar ruta de Python
which python

# Actualizar archivo .env
echo "PYTHON_PATH=$(which python)" > .env
```

O simplemente vuelve a ejecutar `./setup-python-wntr.sh`, que regenera el entorno y actualiza `.env` automáticamente.

### 2. Fallos de Simulación WNTR

#### **Síntomas**
- Tiempos de espera de simulación
- Errores de convergencia
- Errores de memoria

#### **Soluciones**

**Verificar Archivo de Red**
```python
import wntr

# Validar archivo de red
try:
    wn = wntr.network.WaterNetworkModel('network.inp')
    print(f"Nodos: {len(wn.junction_name_list)}")
    print(f"Tuberías: {len(wn.pipe_name_list)}")
except Exception as e:
    print(f"Error de red: {e}")
```

**Optimizar Parámetros de Simulación**
```python
# Ajustar configuración del solucionador
wn.options.time.duration = 24 * 3600  # 24 horas
wn.options.time.hydraulic_timestep = 3600  # 1 hora
wn.options.hydraulic.accuracy = 0.001
wn.options.hydraulic.trials = 100
wn.options.hydraulic.checkfreq = 2
```

**Manejar Redes Grandes**
```python
# Simplificar red para análisis
def simplify_network(wn, min_diameter=100):
    """Eliminar tuberías pequeñas para reducir complejidad"""
    pipes_to_remove = []
    for pipe_name in wn.pipe_name_list:
        pipe = wn.get_link(pipe_name)
        if pipe.diameter * 1000 < min_diameter:  # Convertir a mm
            pipes_to_remove.append(pipe_name)

    for pipe_name in pipes_to_remove:
        wn.remove_link(pipe_name)

    return wn
```

### 3. Problemas de Memoria y Rendimiento

#### **Síntomas**
- Errores de memoria insuficiente
- Tiempos de simulación lentos
- Cierre inesperado del proceso

#### **Soluciones**

**Variables de Entorno de Python (avanzado)**
```bash
export PYTHONMALLOC=malloc
export OMP_NUM_THREADS=4
```

**Optimizar Tamaño de Red**
```python
def reduce_network_complexity(wn):
    """Reducir complejidad de la red para simulación más rápida"""

    # Eliminar nodos innecesarios
    small_demands = []
    for junction_name in wn.junction_name_list:
        junction = wn.get_node(junction_name)
        total_demand = sum([d.base_value for d in junction.demand_timeseries_list])
        if total_demand < 0.001:  # Demandas muy pequeñas
            small_demands.append(junction_name)

    # Fusionar tuberías cortas
    short_pipes = []
    for pipe_name in wn.pipe_name_list:
        pipe = wn.get_link(pipe_name)
        if pipe.length < 10:  # Tuberías muy cortas
            short_pipes.append(pipe_name)

    return wn
```

**Usar Procesamiento Paralelo**
```python
import multiprocessing as mp

def run_parallel_simulation(networks):
    """Ejecutar múltiples redes en paralelo"""
    with mp.Pool(processes=mp.cpu_count()) as pool:
        results = pool.map(simulate_network, networks)
    return results
```

## Problemas de Base de Datos

Boorie usa **SQLite** (vía Prisma), no PostgreSQL. El archivo de base de datos por defecto en desarrollo es `prisma/dev.db`, según lo definido en `DATABASE_URL`.

### 1. Fallos de Conexión a Base de Datos

#### **Síntomas**
- Errores de "base de datos bloqueada"
- Tiempos de espera de conexión
- Advertencias de corrupción

#### **Soluciones**

**Verificar Archivo de Base de Datos**
```bash
# Verificar que la base de datos existe y tiene permisos
ls -la prisma/dev.db
sqlite3 prisma/dev.db ".tables"

# Verificar integridad de la base de datos
sqlite3 prisma/dev.db "PRAGMA integrity_check;"
```

**Corregir Bloqueos de Base de Datos**
```bash
# Terminar procesos bloqueados
lsof prisma/dev.db
kill -9 <PID>

# Eliminar archivos de bloqueo de WAL si quedaron huérfanos
rm -f prisma/dev.db-wal
rm -f prisma/dev.db-shm
```

**Reparar Base de Datos**
```bash
# Respaldar base de datos actual
cp prisma/dev.db prisma/dev.db.backup

# Vacuum de base de datos
sqlite3 prisma/dev.db "VACUUM;"

# Regenerar esquema si es necesario (¡esto borra los datos!)
npx prisma db push --force-reset
```

### 2. Fallos de Migración

#### **Síntomas**
- Errores de discrepancia de esquema
- Conflictos de migración
- Advertencias de pérdida de datos

#### **Soluciones**

**Restablecer Esquema de Base de Datos**
```bash
# Respalda manualmente el archivo .db primero
cp prisma/dev.db prisma/dev.db.backup

# Restablecer esquema (borra los datos existentes)
npx prisma db push --force-reset

# Volver a generar el cliente Prisma
npm run db:generate
```

**Migración Manual**
```sql
-- Verificar esquema actual
.schema

-- Añadir columnas faltantes
ALTER TABLE HydraulicProject ADD COLUMN new_field TEXT;

-- (Las limitaciones de SQLite pueden requerir recreación de tabla para cambios más complejos)
```

### 3. Problemas de Rendimiento

#### **Síntomas**
- Consultas lentas
- Alto uso de disco
- Fugas de memoria

#### **Soluciones**

**Optimizar Base de Datos**
```sql
-- Crear índices
CREATE INDEX idx_project_created ON HydraulicProject(createdAt);
CREATE INDEX idx_calculation_project ON HydraulicCalculation(projectId);

-- Analizar planes de consulta
EXPLAIN QUERY PLAN SELECT * FROM HydraulicProject WHERE userId = ?;
```

**Limpiar Datos Antiguos**
```sql
-- Eliminar cálculos antiguos
DELETE FROM HydraulicCalculation
WHERE createdAt < datetime('now', '-30 days');

-- Vacuum para recuperar espacio
VACUUM;
```

## Problemas de Importación/Exportación de Archivos

### 1. Problemas con Archivos EPANET

#### **Síntomas**
- Errores de análisis
- Datos faltantes
- Incompatibilidad de formato

#### **Soluciones**

**Validar Formato de Archivo**
```bash
# Verificar codificación del archivo
file network.inp
head -n 10 network.inp

# Verificar formato EPANET
grep -E "\[(JUNCTIONS|PIPES|RESERVOIRS)\]" network.inp
```

**Corregir Problemas Comunes**
```python
def fix_epanet_file(filename):
    """Corregir problemas comunes de archivos EPANET"""
    with open(filename, 'r') as f:
        content = f.read()

    # Corregir finales de línea
    content = content.replace('\r\n', '\n')

    # Eliminar líneas vacías en secciones
    lines = content.split('\n')
    fixed_lines = []
    in_section = False

    for line in lines:
        if line.startswith('[') and line.endswith(']'):
            in_section = True
            fixed_lines.append(line)
        elif in_section and line.strip() == '':
            continue  # Omitir líneas vacías en secciones
        else:
            fixed_lines.append(line)

    with open(filename + '.fixed', 'w') as f:
        f.write('\n'.join(fixed_lines))
```

### 2. Problemas de Exportación

#### **Síntomas**
- Exportaciones incompletas
- Errores de formato
- Datos faltantes

#### **Soluciones**

**Verificar Datos de Exportación**
```typescript
const validateExport = (data: any, format: string) => {
  switch (format) {
    case 'json':
      return JSON.parse(JSON.stringify(data));
    case 'csv':
      return data.every(row => Object.keys(row).length > 0);
    case 'epanet':
      return data.includes('[JUNCTIONS]') && data.includes('[PIPES]');
  }
};
```

## Red y Conectividad

### 1. Problemas de Conexión a Internet

#### **Síntomas**
- Tiempos de espera de API
- Fallos de actualización
- Problemas de sincronización

#### **Soluciones**

**Probar Conectividad**
```bash
# Conectividad básica
ping 8.8.8.8
nslookup google.com

# Probar endpoints específicos
curl -I https://api.openai.com
curl -I https://api.anthropic.com
```

### 2. Problemas de Firewall

#### **Síntomas**
- Conexiones bloqueadas
- Acceso a puertos denegado
- Errores SSL/TLS

#### **Soluciones**

**Verificar Puertos Requeridos**
```bash
# APIs de Proveedores IA
443 (HTTPS) - api.openai.com, api.anthropic.com, generativelanguage.googleapis.com, openrouter.ai

# Ollama Local
11434 - servidor Ollama local

# Mapbox
443 - api.mapbox.com
```

## Problemas de Desarrollo

### 1. Fallos de Compilación

#### **Síntomas**
- Errores de compilación
- Dependencias faltantes
- Conflictos de versión

#### **Soluciones**

**Limpiar Entorno de Compilación**
```bash
# Limpiar todos los cachés
npm cache clean --force
rm -rf node_modules package-lock.json
rm -rf dist dist-electron

# Reinstalar dependencias
npm install

# Recompilar módulos nativos si es necesario
npx electron-rebuild
```

**Corregir Errores de TypeScript**
```bash
# Verificar tipos
npm run typecheck

# Regenerar cliente y tipos de Prisma
npm run db:generate
```

### 2. Problemas de Recarga en Caliente

#### **Síntomas**
- Los cambios no se reflejan
- El servidor de desarrollo se cierra inesperadamente
- Fugas de memoria

#### **Soluciones**

**Reiniciar Servidor de Desarrollo**
```bash
# Terminar procesos existentes
pkill -f "vite|electron"

# Limpiar archivos temporales de Vite
rm -rf .vite/ node_modules/.vite

# Reiniciar desarrollo
npm run dev
```

## Herramientas de Diagnóstico

### 1. Registros de la Aplicación

Boorie usa `electron-log` para el registro del proceso principal. Los archivos de log se guardan en la ubicación estándar por sistema operativo (gestionada por `electron-log`), normalmente dentro de la carpeta de logs de la aplicación:
- **macOS**: `~/Library/Logs/Boorie/`
- **Windows**: `%USERPROFILE%\AppData\Roaming\Boorie\logs\`
- **Linux**: `~/.config/Boorie/logs/`

### 2. Modo de Depuración

```bash
# Ejecutar en modo desarrollo con registro detallado
NODE_ENV=development npm run dev
```

- Usa las **DevTools de Chrome** para depurar el frontend
- Revisa la consola del proceso principal de Electron (terminal donde ejecutaste `npm run dev`) para errores del backend
- Si sospechas de problemas gráficos, prueba con `ENABLE_HARDWARE_ACCELERATION=false` en `.env`

### 3. Perfilado de Rendimiento

```typescript
// Perfilar rendimiento en el código
console.time('operation');
await performOperation();
console.timeEnd('operation');

// Uso de memoria (proceso principal de Electron)
console.log('Memoria:', process.memoryUsage());
```

## Obtener Ayuda

### 1. Recursos de Autoayuda
- [Wiki de Documentación](Home-ES.md)
- [Guía de Inicio Rápido](Inicio-Rapido-ES.md)
- [Guía de Configuración](Configuracion-ES.md)

### 2. Soporte de la Comunidad
- [Discusiones en GitHub](https://github.com/Boorie-AI/boorie_cliente/discussions)
- [Seguimiento de Problemas (Issues)](https://github.com/Boorie-AI/boorie_cliente/issues)

### 3. Reportar Errores

Al reportar problemas, incluye:

```
**Entorno:**
- SO: [versión de macOS/Windows/Linux]
- Versión de Boorie: [x.y.z]
- Node.js: [versión, si compilas desde el código fuente]
- Python: [versión]

**Descripción del Problema:**
[Descripción clara del problema]

**Pasos para Reproducir:**
1. [Primer paso]
2. [Segundo paso]
3. [Tercer paso]

**Comportamiento Esperado:**
[Qué debería suceder]

**Comportamiento Real:**
[Qué sucede realmente]

**Registros:**
[Entradas de registro relevantes]

**Capturas de Pantalla:**
[Si aplica]
```

---

**Recuerda**: La mayoría de los problemas pueden resolverse siguiendo estos pasos de solución de problemas. Si los problemas persisten, no dudes en abrir una discusión o un issue en GitHub.
