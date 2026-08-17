# Guia d'Instal·lació

## Requisits del Sistema

### Requisits Mínims
- **RAM**: 4 GB mínim, 8 GB recomanat
- **Emmagatzematge**: 2 GB d'espai lliure mínim
- **Xarxa**: Connexió a internet per a proveïdors AI i actualitzacions

### Requisits Específics per Plataforma

#### macOS
- **Versió**: macOS 10.15 (Catalina) o posterior
- **Arquitectura**: Intel x64 o Apple Silicon (M1/M2/M3)
- **Addicional**: Xcode Command Line Tools (per a desenvolupament)

#### Windows
- **Versió**: Windows 10 versió 1809 o posterior
- **Arquitectura**: x64 (64-bit)
- **Addicional**: Microsoft Visual C++ Redistributable

#### Linux
- **Distribucions**: Ubuntu 18.04+, Debian 10+, CentOS 8+, Fedora 32+
- **Arquitectura**: x64 (64-bit)
- **Dependències**: glibc 2.17+, GTK 3.0+

### Requisits de Node.js (només per compilar des del codi font)
- **Node.js**: 18.x o superior, amb npm
- **Git**: per clonar el repositori

### Requisits de Python (per a WNTR)
- **Python**: 3.10 – 3.13 (la 3.9 i anteriors ja no funcionen; la 3.14 encara no té paquet de WNTR)
- **Paquets**: numpy, scipy, pandas, networkx, matplotlib, wntr

> Nota: a macOS, l'ús del Python del sistema amb llibreries compilades com NumPy/SciPy pot provocar errors de signatura de codi. Per això es recomana sempre un entorn virtual dedicat (`venv-wntr/`), tal com fa l'script `setup-python-wntr.sh`.

## Instal·lació Ràpida

### Opció 1: Descarregar Binaris Precompilats (Recomanat)

1. **Visita la Pàgina de Llançaments**
   - Ves a: [GitHub Releases](https://github.com/Boorie-AI/boorie_cliente/releases)
   - L'última versió amb instal·ladors descarregables és la **v1.4.1** (el codi font al repositori ja va per la v1.4.2, però aquesta encara no té instal·ladors publicats)
   - Descarrega l'arxiu corresponent a la teva plataforma

2. **Instal·lar per a la Teva Plataforma**

   #### Instal·lació a macOS
   ```bash
   # Descarregar i instal·lar (Apple Silicon, M1/M2/M3)
   curl -L -o Boorie.dmg https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1-arm64.dmg
   open Boorie.dmg
   # Arrossega Boorie.app a la carpeta Aplicacions
   ```
   Si macOS bloqueja l'app per no estar notaritzada, elimina l'atribut de quarantena (vegeu la secció de [Solució de Problemes](Solucio-Problemes-CA.md)).

   #### Instal·lació a Linux
   ```bash
   # Descarregar i executar l'AppImage
   wget https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1.AppImage
   chmod +x Boorie-1.4.1.AppImage
   ./Boorie-1.4.1.AppImage
   ```

   #### Instal·lació a Windows
   ```powershell
   # Descarrega "Boorie Setup 1.4.1.exe" des de la pàgina de llançaments
   # Executa l'instal·lador i segueix l'assistent
   # Inicia Boorie des del menú Inici o l'accés directe a l'Escriptori
   ```

### Opció 2: Compilar des del Codi Font

1. **Clonar el Repositori**
   ```bash
   git clone https://github.com/Boorie-AI/boorie_cliente.git
   cd boorie_cliente
   ```

2. **Instal·lar Dependències**
   ```bash
   npm install
   ```
   Aquesta comanda també executa automàticament `prisma generate` (script `postinstall`).

3. **Configurar Entorn Python**
   ```bash
   ./setup-python-wntr.sh  # macOS/Linux
   # o configuració manual per a Windows (vegeu la secció següent)
   ```

4. **Configurar Entorn**
   ```bash
   cp .env.example .env
   # Edita .env amb la teva configuració (vegeu Configuració més avall)
   ```

5. **Inicialitzar la Base de Dades**
   ```bash
   npm run db:generate
   npm run db:push
   ```

6. **Executar en Mode Desenvolupament o Compilar**
   ```bash
   # Mode desenvolupament (Vite + Electron)
   npm run dev

   # O compilar i empaquetar per a distribució
   npm run build
   npm run dist
   ```

## Configuració de l'Entorn Python

### Configuració Automàtica (Recomanat)

#### macOS/Linux
```bash
# Executar l'script de configuració
./setup-python-wntr.sh

# Verificar la instal·lació
./check-python-wntr.js
```

#### Windows
```powershell
# Configuració manual requerida
python -m venv venv-wntr
venv-wntr\Scripts\activate
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0
```

### Configuració Manual

1. **Crear Entorn Virtual**
   ```bash
   python3 -m venv venv-wntr
   ```

2. **Activar Entorn**
   ```bash
   # macOS/Linux
   source venv-wntr/bin/activate

   # Windows
   venv-wntr\Scripts\activate
   ```

3. **Instal·lar WNTR i Dependències**
   ```bash
   pip install --upgrade pip
   pip install numpy>=1.20
   pip install scipy>=1.7
   pip install pandas>=1.3
   pip install networkx>=2.6
   pip install matplotlib>=3.4
   pip install wntr>=0.5.0
   ```

4. **Actualitzar Configuració de l'Entorn**
   ```bash
   echo "PYTHON_PATH=$(which python3)" >> .env
   ```

També pots utilitzar `./activate-wntr.sh` per activar ràpidament l'entorn virtual, i `./run-with-wntr.sh <comanda>` per executar qualsevol comanda (Python o no) dins d'aquest entorn sense haver-lo d'activar manualment.

## Configuració

### Variables d'Entorn

Crea un arxiu `.env` a l'arrel del projecte (pots partir de `.env.example`):

```env
# Base de dades (Requerida)
# Boorie utilitza SQLite a través de Prisma; DATABASE_URL ha de ser una URL de tipus file:
DATABASE_URL="file:./dev.db"

# Mapbox (Requerida per a la visualització de xarxes)
# Obtén el teu token a https://account.mapbox.com/
VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here
VITE_DEFAULT_MAP_LNG=-70.9
VITE_DEFAULT_MAP_LAT=42.35
VITE_DEFAULT_MAP_ZOOM=9

# Analítiques Microsoft Clarity (Opcional)
VITE_CLARITY_PROJECT_ID=ts4zpakpjj
VITE_CLARITY_ENABLED=true

# Python/WNTR (Opcional, autoconfigurat per setup-python-wntr.sh)
# PYTHON_PATH=/path/to/python/with/wntr

# Acceleració per Hardware (Opcional, per defecte true)
# Desactiva-la si experimentes errors o problemes de pantalla
ENABLE_HARDWARE_ACCELERATION=true
```

> Les claus API dels proveïdors d'IA (OpenAI, Anthropic, Google, OpenRouter) **no** es configuren a `.env`: s'introdueixen i s'emmagatzemen xifrades des de la configuració de l'aplicació un cop iniciada.

### Inicialització de la Base de Dades

```bash
# Generar client Prisma
npm run db:generate

# Inicialitzar/sincronitzar l'esquema amb la base de dades SQLite
npm run db:push
```

## Verificació

### Provar la Instal·lació

1. **Iniciar Boorie**
   ```bash
   # Mode desenvolupament
   npm run dev

   # Compilació de producció (un cop generada amb npm run dist)
   open ./dist-electron/mac*/Boorie.app   # macOS
   ./dist-electron/Boorie-*.AppImage       # Linux
   # Windows: executa l'instal·lador generat a dist-electron/
   ```

2. **Provar Integració WNTR**
   ```bash
   ./run-with-wntr.sh python -c "import wntr; print(wntr.__version__)"

   # Carregar un dels fitxers EPANET d'exemple inclosos al repositori
   ./run-with-wntr.sh python -c "import wntr; wn = wntr.network.WaterNetworkModel('test-files/Net1v3.inp'); print(wn.junction_name_list)"
   ```

3. **Executar la suite de tests (vitest)**
   ```bash
   npm run test          # executa tots els tests un cop
   npm run test:watch    # mode interactiu
   npm run test:coverage # informe de cobertura
   ```

4. **Provar Funcions Principals**
   - L'aplicació s'inicia correctament
   - Els proveïdors AI poden configurar-se des dels ajustos
   - Els arxius EPANET poden importar-se
   - La visualització de xarxa funciona
   - Els projectes poden crear-se

## Solució de Problemes

Aquesta secció cobreix només els problemes més habituals durant la instal·lació. Per a una guia completa, consulta [Solució de Problemes](Solucio-Problemes-CA.md).

### Problemes Comuns d'Instal·lació

#### Problema: npm install falla
```bash
# Solució 1: Netejar caché
npm cache clean --force
rm -rf node_modules package-lock.json
npm install

# Solució 2: Usar registre diferent
npm install --registry https://registry.npmjs.org/
```

#### Problema: Python/WNTR no trobat
```bash
# Solució: Verificar ruta de Python
which python3
python3 -c "import sys; print(sys.path)"

# Actualitzar arxiu .env
echo "PYTHON_PATH=$(which python3)" >> .env
```

Vegeu també `docs/WNTR_PYTHON_SETUP.md` al repositori per a un detall complet d'aquest procés.

#### Problema: Electron no inicia / errors de resolució de mòduls
```bash
# Recompilar la part d'Electron i corregir rutes d'importació
./build-electron-proper.sh
# o, per a una compilació completa de tots els components
./build-complete.sh
```

### Problemes Específics per Plataforma

#### macOS
- **Signatura de codi**: Instal·lar Xcode Command Line Tools
- **Permisos**: Atorgar permisos d'accessibilitat a Preferències del Sistema si l'app ho sol·licita
- **Quarantena**: Eliminar atribut de quarantena: `xattr -d com.apple.quarantine Boorie.app`

#### Linux
- **Dependències**: Instal·lar biblioteques que falten
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libgtk-3-0 libgbm1 libnss3 libasound2

  # CentOS/RHEL
  sudo yum install gtk3 libXrandr libXdamage
  ```

#### Windows
- **Antivirus**: Afegir Boorie a les excepcions de l'antivirus
- **Permisos**: Executar com a administrador si cal
- **Dependències**: Instal·lar Visual C++ Redistributable

## Actualitzacions

### Actualitzacions Automàtiques
Boorie inclou un actualitzador automàtic (basat en `electron-updater`) que busca noves versions:
- Les actualitzacions es descarreguen en segon pla
- Els usuaris són notificats quan hi ha actualitzacions disponibles
- Les actualitzacions poden instal·lar-se amb un clic

### Actualitzacions Manuals
1. Descarrega la darrera versió des de [Llançaments](https://github.com/Boorie-AI/boorie_cliente/releases)
2. Substitueix la instal·lació existent
3. Reinicia Boorie

---

**Propers Passos**: Després d'una instal·lació exitosa, continua amb [Inici Ràpid](Inici-Rapid-CA.md) per començar a usar Boorie.
