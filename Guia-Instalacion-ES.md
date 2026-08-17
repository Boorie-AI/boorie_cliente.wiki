# Guía de Instalación

## Requisitos del Sistema

### Requisitos Mínimos
- **RAM**: 4 GB mínimo, 8 GB recomendado
- **Almacenamiento**: 2 GB de espacio libre mínimo
- **Red**: Conexión a internet para proveedores IA y actualizaciones

### Requisitos Específicos por Plataforma

#### macOS
- **Versión**: macOS 10.15 (Catalina) o posterior
- **Arquitectura**: Intel x64 o Apple Silicon (M1/M2/M3)
- **Adicional**: Xcode Command Line Tools (solo para desarrollo)

#### Windows
- **Versión**: Windows 10 versión 1809 o posterior
- **Arquitectura**: x64 (64-bit)
- **Adicional**: Microsoft Visual C++ Redistributable

#### Linux
- **Distribuciones**: Ubuntu 18.04+, Debian 10+, CentOS 8+, Fedora 32+
- **Arquitectura**: x64 (64-bit)
- **Dependencias**: glibc 2.17+, GTK 3.0+

### Requisitos para Desarrollo
- **Node.js**: 18+ y npm
- **Python**: 3.10, 3.11, 3.12 o 3.13 (para WNTR; la 3.9 y anteriores ya no funcionan, y la 3.14 aún no tiene paquete)
- **Paquetes Python**: numpy, scipy, pandas, networkx, matplotlib, wntr
- **Git**

## Instalación Rápida

### Opción 1: Descargar Binarios Precompilados (Recomendado)

1. **Visita la Página de Lanzamientos**
   - Ve a: [GitHub Releases](https://github.com/Boorie-AI/boorie_cliente/releases)
   - Descarga la última versión disponible para tu plataforma (actualmente **v1.4.1**; el código fuente está en v1.4.2, pero los instaladores publicados corresponden a v1.4.1)

2. **Instalar para Tu Plataforma**

   #### Instalación en macOS
   ```bash
   # Descargar e instalar
   curl -L -o Boorie.dmg https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1-arm64.dmg
   open Boorie.dmg
   # Arrastra Boorie.app a la carpeta Aplicaciones
   ```

   #### Instalación en Linux
   ```bash
   # Descargar el AppImage
   wget https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1.AppImage
   chmod +x Boorie-1.4.1.AppImage
   ./Boorie-1.4.1.AppImage
   ```

   #### Instalación en Windows
   ```powershell
   # Descarga "Boorie Setup 1.4.1.exe" desde la página de lanzamientos
   # Ejecuta el instalador y sigue el asistente
   # Inicia Boorie desde el menú de Inicio o el acceso directo del escritorio
   ```

### Opción 2: Compilar desde el Código Fuente

1. **Clonar el Repositorio**
   ```bash
   git clone https://github.com/Boorie-AI/boorie_cliente.git
   cd boorie_cliente
   ```

2. **Instalar Dependencias**
   ```bash
   npm install
   ```

3. **Configurar Entorno Python**
   ```bash
   ./setup-python-wntr.sh  # macOS/Linux
   # En Windows: configurar manualmente un venv con wntr (ver sección siguiente)
   ```

4. **Configurar Entorno**
   ```bash
   cp .env.example .env
   # Edita .env con tu configuración (ver sección "Variables de Entorno")
   ```

5. **Inicializar Base de Datos**
   ```bash
   npm run db:generate
   npm run db:push
   ```

6. **Compilar y Ejecutar**
   ```bash
   npm run build
   npm run dist
   ```

## Configuración del Entorno Python

### Configuración Automática (Recomendado)

#### macOS/Linux
```bash
# Ejecutar el script de configuración
./setup-python-wntr.sh

# Verificar la instalación
./check-python-wntr.js
```

Desde la versión 1.4.1, Boorie también puede configurar automáticamente el entorno Python/WNTR en el primer arranque, sin necesidad de usar la terminal.

#### Windows
```powershell
# Configuración manual requerida
python -m venv venv-wntr
venv-wntr\Scripts\activate
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0
```

### Configuración Manual

1. **Crear Entorno Virtual**
   ```bash
   python3 -m venv venv-wntr
   ```

2. **Activar Entorno**
   ```bash
   # macOS/Linux
   source venv-wntr/bin/activate

   # Windows
   venv-wntr\Scripts\activate
   ```

3. **Instalar WNTR y Dependencias**
   ```bash
   pip install --upgrade pip
   pip install numpy>=1.20
   pip install scipy>=1.7
   pip install pandas>=1.3
   pip install networkx>=2.6
   pip install matplotlib>=3.4
   pip install wntr>=0.5.0
   ```

4. **Actualizar Configuración del Entorno**
   ```bash
   echo "PYTHON_PATH=$(which python)" >> .env
   ```

> **Nota macOS**: el sistema usa un entorno virtual dedicado para evitar problemas de firma de código entre NumPy/SciPy y el Python del sistema. Usa siempre `./setup-python-wntr.sh` o un venv propio, nunca el Python del sistema.

## Configuración

### Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto (puedes partir de `.env.example`):

```env
# Base de Datos (Requerido)
# Boorie usa SQLite a través de Prisma; la ruta es relativa a la carpeta prisma/
DATABASE_URL="file:./dev.db"

# Mapbox (Requerido para visualización de red geográfica)
VITE_MAPBOX_ACCESS_TOKEN=tu_token_de_mapbox

# Configuración de Python/WNTR (Opcional, autoconfigurado por el script de setup)
PYTHON_PATH=/ruta/a/tu/venv-wntr/bin/python

# Analíticas Microsoft Clarity (Opcional)
VITE_CLARITY_PROJECT_ID=tu_id_de_proyecto_clarity
VITE_CLARITY_ENABLED=true

# Posición por defecto del mapa (Opcional)
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# Rendimiento (Opcional)
ENABLE_HARDWARE_ACCELERATION=true
```

> Las claves API de los proveedores de IA (OpenAI, Anthropic, Google, OpenRouter) normalmente se configuran y cifran desde **Ajustes → Proveedores IA** dentro de la aplicación. Como alternativa para desarrollo también pueden definirse como variables de entorno (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.).

### Inicialización de la Base de Datos

```bash
# Generar cliente Prisma
npm run db:generate

# Inicializar base de datos (crea el archivo SQLite y aplica el esquema)
npm run db:push
```

## Verificación

### Probar la Instalación

1. **Iniciar Boorie**
   ```bash
   # Modo desarrollo
   npm run dev

   # Compilación de producción
   ./dist-electron/Boorie  # Linux
   open ./dist-electron/Boorie.app  # macOS
   ```

2. **Probar Integración WNTR**
   ```bash
   ./run-with-wntr.sh python test-files/test-wntr-complete.py
   ```

3. **Probar Funciones Principales**
   - La aplicación se inicia correctamente
   - Los proveedores IA pueden configurarse
   - Los archivos EPANET pueden importarse
   - La visualización de red funciona
   - Los proyectos pueden crearse

### Problemas Comunes de Verificación

#### Problemas con Python/WNTR
```bash
# Verificar versión de Python
python --version

# Verificar instalación de WNTR
python -c "import wntr; print(wntr.__version__)"

# Reinstalar si es necesario
pip install --upgrade --force-reinstall wntr
```

#### Problemas con Node.js
```bash
# Verificar versión de Node.js
node --version
npm --version

# Limpiar caché y reinstalar
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

## Entorno de Desarrollo

### Configuración Adicional para Contribuidores

1. **Instalar Herramientas de Desarrollo**
   ```bash
   # TypeScript
   npm install -g typescript
   ```

2. **Configurar IDE**
   - **VS Code**: Instalar extensiones recomendadas de ESLint y TypeScript
   - **WebStorm**: Configurar TypeScript y ESLint
   - **Vim/Neovim**: Configurar LSP para TypeScript

### Scripts de Compilación

```bash
# Desarrollo
npm run dev              # Iniciar entorno de desarrollo completo (Vite + Electron)
npm run dev:vite         # Solo frontend (http://localhost:3000)
npm run dev:electron     # Solo Electron (requiere Vite en el puerto 3000)

# Compilación
npm run build            # Compilar frontend y Electron
npm run build:vite       # Compilar frontend
npm run build:electron   # Compilar backend Electron

# Distribución
npm run build:app        # Crear paquetes con electron-builder
npm run dist              # Compilar todo y crear paquetes distribuibles (DMG/NSIS/AppImage)

# Calidad
npm run lint              # ESLint
npm run lint:fix          # ESLint con corrección automática
npm run typecheck         # Verificación de tipos TypeScript

# Scripts de shell auxiliares
./dev-start.sh            # Entorno de desarrollo completo
./build-complete.sh       # Build completo con todos los servicios
./build-electron-proper.sh # Build principal de Electron
```

## Solución de Problemas

### Problemas Comunes de Instalación

#### Problema: npm install falla
```bash
# Solución 1: Limpiar caché
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Solución 2: Usar registro diferente
npm install --registry https://registry.npmjs.org/
```

#### Problema: Python/WNTR no encontrado
```bash
# Solución: Verificar ruta de Python
which python3
python3 -c "import sys; print(sys.path)"

# Actualizar archivo .env
echo "PYTHON_PATH=$(which python3)" >> .env
```

#### Problema: Electron no inicia
```bash
# Solución: Recompilar módulos nativos
npx electron-rebuild
```

#### Problema: La compilación falla en Windows
```powershell
# Instalar Visual Studio con las herramientas de desarrollo C++
# (Build Tools for Visual Studio)
```

### Problemas Específicos por Plataforma

#### macOS
- **Firma de código**: Instalar Xcode Command Line Tools
- **Permisos**: Otorgar permisos de accesibilidad en Preferencias del Sistema si se solicitan
- **Cuarentena**: Eliminar atributo de cuarentena: `xattr -d com.apple.quarantine Boorie.app`

#### Linux
- **Dependencias**: Instalar librerías faltantes
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libgtk-3-0 libgbm1 libnss3 libasound2

  # CentOS/RHEL
  sudo yum install gtk3 libXrandr libXdamage
  ```

#### Windows
- **Antivirus**: Añadir Boorie a las excepciones del antivirus
- **Permisos**: Ejecutar como administrador si es necesario
- **Dependencias**: Instalar Visual C++ Redistributable

### Obtener Ayuda

1. **Consultar Documentación**
   - [Wiki de Inicio](Home-ES.md)
   - [Solución de Problemas](Solucion-Problemas-ES.md)

2. **Buscar Problemas**
   - [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
   - [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)

## Actualizaciones

### Actualizaciones Automáticas
Boorie incluye un actualizador automático (electron-updater) que busca nuevas versiones:
- Las actualizaciones se descargan en segundo plano
- Los usuarios son notificados cuando hay actualizaciones disponibles
- Las actualizaciones pueden instalarse con un clic

### Actualizaciones Manuales
1. Descarga la última versión desde [Lanzamientos](https://github.com/Boorie-AI/boorie_cliente/releases)
2. Reemplaza la instalación existente
3. Reinicia Boorie

### Actualizaciones de Desarrollo
```bash
# Actualizar dependencias
npm update

# Actualizar a la última rama main
git pull origin main
npm install
npm run build
```

---

**Próximos Pasos**: Después de una instalación exitosa, continúa con [Inicio Rápido](Inicio-Rapido-ES.md) para comenzar a usar Boorie.
