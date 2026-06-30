# Guia de Solució de Problemes

## Descripció General

Aquesta guia completa de solució de problemes ajuda a resoldre problemes comuns amb Boorie. Els problemes estan organitzats per categoria amb solucions pas a pas.

## Problemes de l'Aplicació

### 1. L'Aplicació No Inicia

#### **Símptomes**
- L'aplicació es tanca inesperadament en iniciar
- Missatges d'error durant el llançament
- La finestra no apareix

#### **Solucions**

**Verificar Requisits del Sistema**
```bash
# Verificar versió de Node.js (només si compiles des del codi font)
node --version  # Ha de ser 18.x o superior

# Verificar memòria disponible
free -h  # Linux
vm_stat  # macOS
```

**Netejar Dades de l'Aplicació**

Boorie desa la seva configuració, base de dades local i registres al directori de dades d'usuari d'Electron (`userData`), associat al nom del producte "Boorie":

```bash
# macOS
rm -rf ~/Library/Application\ Support/Boorie

# Linux
rm -rf ~/.config/Boorie

# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:APPDATA\Boorie"
```

> Compte: això elimina també la base de dades local (projectes, converses, configuració de proveïdors IA). Fes una còpia de seguretat abans si cal conservar dades.

**Executar en Mode de Depuració**

Boorie no exposa indicadors de línia de comandes propis com `--debug`. Per depurar:
```bash
# Executar en mode desenvolupament (logs detallats al terminal)
NODE_ENV=development npm run dev
```
Un cop l'aplicació és oberta, obre les eines de desenvolupament des del menú de l'aplicació (opció "Toggle Developer Tools") per veure la consola del procés de renderitzat. Els errors del procés principal apareixen a la consola/terminal des d'on s'ha llançat Electron, i als registres gestionats per `electron-log`:

```bash
# macOS
tail -f ~/Library/Logs/Boorie/main.log

# Linux
tail -f ~/.config/Boorie/logs/main.log

# Windows (PowerShell)
Get-Content "$env:USERPROFILE\AppData\Roaming\Boorie\logs\main.log" -Wait
```

### 2. Problemes de Rendiment

#### **Símptomes**
- Resposta lenta de l'aplicació
- Alt ús de CPU/memòria
- Congelament durant operacions

#### **Solucions**

**Monitoritzar Ús de Recursos**
```bash
ps aux | grep -i boorie
top -p $(pgrep -i boorie)
```

**Reduir Càrrega**
- Tanca altres aplicacions que consumeixin molta memòria mentre executes simulacions WNTR grans
- Evita llançar diverses simulacions o càlculs hidràulics en paral·lel sobre xarxes molt grans
- Si treballes amb xarxes EPANET de milers de nodes, considera dividir l'anàlisi per zones

**Netejar Arxius Temporals**
```bash
rm -rf /tmp/wntr-*
```

### 3. Problemes de Visualització de Finestra i Acceleració per Hardware

#### **Solucions**

**Desactivar Acceleració per Hardware**

Si l'aplicació falla en arrencar amb un error de segmentació (codi de sortida 11) o mostra problemes de pantalla, és probable que sigui per l'acceleració per hardware o per mòduls natius. Desactiva-la a `.env`:
```env
ENABLE_HARDWARE_ACCELERATION=false
```
i reinicia l'aplicació.

**Avisos de vis-network**

És habitual veure avisos relacionats amb `vis-network` a la consola en iniciar l'aplicació en mode desenvolupament; són esperats a causa de conflictes de "peer dependency" amb aquesta llibreria i no afecten el funcionament de la visualització de xarxes.

## Problemes amb Proveïdors AI

### 1. Fallades de Connexió API

#### **Solucions**

**Verificar Claus API**
```bash
# Provar connexió OpenAI
curl -H "Authorization: Bearer sk-your-key" \
  https://api.openai.com/v1/models

# Provar connexió Anthropic
curl -H "x-api-key: sk-ant-your-key" \
  https://api.anthropic.com/v1/messages
```

Recorda que les claus API dels proveïdors es configuren des de la pantalla de configuració de Boorie (no en variables d'entorn `.env`) i es desen xifrades a la base de dades local.

**Verificar Connectivitat de Xarxa**
```bash
ping api.openai.com
nslookup api.anthropic.com
```

### 2. Qualitat de Resposta Deficient

**Optimitzar Prompts**

Boorie ja afegeix context hidràulic a les consultes mitjançant el seu sistema RAG agèntic, però en converses lliures pots ajudar el model amb context explícit, per exemple:
```typescript
const prompt = `
Com a enginyer hidràulic treballant en un sistema de distribució d'aigua:
- La xarxa té 150 nodes i 200 canonades
- Pressió de disseny: 20-50 m
- Cabals: 50-300 L/s
- Seguint estàndards NOM-127-SSA1

Pregunta: ${userQuestion}
`;
```

**Ajustar Paràmetres del Model**

Des dels ajustos del proveïdor d'IA a l'aplicació pots ajustar paràmetres com la temperatura o el nombre màxim de tokens de resposta; com a referència orientativa per a consultes tècniques precises:
```json
{
  "temperature": 0.1,
  "maxTokens": 4000
}
```

### 3. Problemes de Límit de Taxa

Si un proveïdor d'IA et limita per excés de peticions (rate limiting), Boorie permet configurar diversos proveïdors (OpenAI, Anthropic, Google, OpenRouter, Ollama) des dels ajustos i canviar-hi manualment mentre dura la limitació, en lloc d'esperar que es restableixi la quota d'un sol proveïdor.

## Problemes amb Python/WNTR

### 1. Problemes de l'Entorn Python

**Verificar Instal·lació de Python**
```bash
python --version
python3 --version
python -c "import wntr; print(wntr.__version__)"
pip list | grep -E "(numpy|scipy|pandas|networkx|wntr)"
```

**Recrear Entorn Virtual**
```bash
rm -rf venv-wntr
python3 -m venv venv-wntr
source venv-wntr/bin/activate
pip install --upgrade pip
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0
```

O, més senzill, torna a executar l'script de configuració automàtica:
```bash
./setup-python-wntr.sh
./check-python-wntr.js
```

> A macOS, el Python del sistema sol provocar bloquejos per signatura de codi amb NumPy/SciPy: utilitza sempre l'entorn virtual dedicat (`venv-wntr/`) en lloc del Python del sistema. Consulta `docs/WNTR_PYTHON_SETUP.md` per a un detall complet.

### 2. Fallades de Simulació WNTR

**Verificar Arxiu de Xarxa**
```python
import wntr

try:
    wn = wntr.network.WaterNetworkModel('network.inp')
    print(f"Nodes: {len(wn.junction_name_list)}")
    print(f"Canonades: {len(wn.pipe_name_list)}")
except Exception as e:
    print(f"Error de xarxa: {e}")
```

**Optimitzar Paràmetres de Simulació**
```python
wn.options.time.duration = 24 * 3600
wn.options.time.hydraulic_timestep = 3600
wn.options.hydraulic.accuracy = 0.001
wn.options.hydraulic.trials = 100
```

### 3. Problemes de Memòria i Rendiment

**Augmentar Límits de Memòria**
```bash
export PYTHONMALLOC=malloc
export OMP_NUM_THREADS=4
```

### 4. IPC i Operacions Llargues

Les simulacions WNTR sobre xarxes grans es comuniquen entre el procés Python i Electron mitjançant un protocol IPC basat en JSON. En xarxes molt grans pot aparèixer un error de temps d'espera (timeout) de l'IPC: si això passa, redueix la mida/complexitat de la xarxa analitzada o divideix l'anàlisi, ja que el temps d'espera està pensat per a operacions de durada raonable.

## Problemes de Base de Dades

Boorie utilitza **SQLite** (a través de Prisma) com a motor de base de dades local; no es connecta a cap servidor de base de dades remot. La ubicació del fitxer depèn de com s'executi l'aplicació:

- **En desenvolupament** (`npm run dev`): el fitxer es defineix per `DATABASE_URL` a `.env` (per exemple `DATABASE_URL="file:./dev.db"`, resolt relatiu a `prisma/`, és a dir `prisma/dev.db`).
- **En producció** (binari instal·lat): la base de dades es copia al directori de dades d'usuari d'Electron (`hydraulic.db` dins de `userData`, p. ex. `~/Library/Application Support/Boorie/hydraulic.db` a macOS o `%APPDATA%\Boorie\hydraulic.db` a Windows).

### 1. Problemes d'Accés al Fitxer de Base de Dades

**Verificar Arxiu de Base de Dades**
```bash
# Ajusta el camí segons si és desenvolupament o producció (vegeu més amunt)
ls -la prisma/dev.db
sqlite3 prisma/dev.db ".tables"
sqlite3 prisma/dev.db "PRAGMA integrity_check;"
```

**Corregir Bloquejos de Base de Dades**
```bash
lsof prisma/dev.db
kill -9 <PID>
rm -f prisma/dev.db-wal
rm -f prisma/dev.db-shm
```

**Reparar Base de Dades**
```bash
cp prisma/dev.db prisma/dev.db.backup
sqlite3 prisma/dev.db "VACUUM;"
```

**Regenerar l'Esquema**
```bash
npm run db:generate
npm run db:push
```

## Problemes d'Importació/Exportació d'Arxius

### 1. Problemes amb Arxius EPANET

**Validar Format d'Arxiu**
```bash
file network.inp
head -n 10 network.inp
grep -E "\[(JUNCTIONS|PIPES|RESERVOIRS)\]" network.inp
```

## Problemes de Desenvolupament

### 1. Fallades de Compilació

**Netejar Entorn de Compilació**
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
rm -rf dist dist-electron
npm install
```

**Errors de Resolució de Mòduls**

Si després de compilar apareixen errors de resolució de mòduls a Electron, torna a executar els scripts de compilació del projecte (corregeixen rutes d'importació al codi compilat):
```bash
./build-electron-proper.sh
# o, per a una compilació completa
./build-complete.sh
```

**Corregir Errors de TypeScript**
```bash
npm run typecheck
npm run db:generate
```

### 2. Problemes de Recàrrega en Calent

**Reiniciar Servidor de Desenvolupament**
```bash
pkill -f "vite|electron"
rm -rf node_modules/.vite
npm run dev
```

## Eines de Diagnòstic

### 1. Diagnòstics Integrats

#### Informació del Sistema
```typescript
const version = await window.electronAPI.getAppVersion()
const platform = await window.electronAPI.getPlatform()
console.log('Versió de Boorie:', version)
console.log('Plataforma:', platform)
```

#### Registres de l'Aplicació
```bash
# macOS
tail -f ~/Library/Logs/Boorie/main.log

# Linux
tail -f ~/.config/Boorie/logs/main.log

# Windows (PowerShell)
Get-Content "$env:USERPROFILE\AppData\Roaming\Boorie\logs\main.log" -Wait
```

### 2. Mode de Depuració

```bash
# Llançar en mode desenvolupament amb logs detallats
NODE_ENV=development npm run dev
```
Un cop oberta l'aplicació, activa les eines de desenvolupament (DevTools) des del menú de l'aplicació per inspeccionar la consola del procés de renderitzat.

## Obtenir Ajuda

### 1. Recursos d'Autoajuda
- [Inici](Home-CA.md)
- [Guia d'Inici Ràpid](Inici-Rapid-CA.md)
- [Guia d'Instal·lació](Guia-Installacio-CA.md)

### 2. Suport de la Comunitat
- [Discussions a GitHub](https://github.com/Boorie-AI/boorie_cliente/discussions)
- [Seguiment de Problemes (Issues)](https://github.com/Boorie-AI/boorie_cliente/issues)

### 3. Reportar Errors

Quan reportis problemes a [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues), inclou:

```
**Entorn:**
- SO: [versió de macOS/Windows/Linux]
- Versió de Boorie: [x.y.z]
- Node.js: [versió]
- Python: [versió]

**Descripció del Problema:**
[Descripció clara del problema]

**Passos per Reproduir:**
1. [Primer pas]
2. [Segon pas]
3. [Tercer pas]

**Comportament Esperat:**
[Què hauria de succeir]

**Comportament Real:**
[Què succeeix realment]

**Registres:**
[Entrades de registre rellevants]

**Captures de Pantalla:**
[Si aplica]
```

---

**Recorda**: La majoria dels problemes poden resoldre's seguint aquests passos de solució de problemes. Si els problemes persisteixen, no dubtis a obrir un issue o una discussió a GitHub.
