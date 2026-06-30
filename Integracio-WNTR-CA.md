# Integració WNTR - Anàlisi de Xarxes d'Aigua

## Descripció General

Boorie integra [WNTR (Water Network Tool for Resilience)](https://wntr.readthedocs.io/), un paquet de Python, per proporcionar capacitats completes d'anàlisi de sistemes de distribució d'aigua a partir d'arxius EPANET (`.inp`). Aquesta integració permet als enginyers hidràulics carregar xarxes, executar simulacions, analitzar la topologia i avaluar la resiliència del sistema directament des de l'aplicació d'escriptori.

## Què és WNTR?

WNTR és un paquet Python dissenyat per analitzar la resiliència de xarxes de distribució d'aigua. Proporciona eines per a:
- Simulació hidràulica i de qualitat de l'aigua
- Anàlisi de connectivitat i topologia de xarxa
- Avaluació de resiliència i criticitat de components
- Exportació de resultats per a visualització

## Característiques

### Anàlisi Hidràulica
- **Simulacions d'estat estable i de període estès**: a través de `run_simulation` al servei Python, exposat com a tipus `single` o `extended` des de la capa TypeScript
- **Resultats de pressió, cabal, velocitat i pèrdua de càrrega**: extrets per node i per enllaç a cada pas de temps

### Anàlisi de Topologia i Criticitat
- **Anàlisi topològica**: connectivitat de la xarxa, ponts (*bridges*) i punts d'articulació
- **Criticitat de components**: identificació d'elements crítics de la xarxa
- **Mètriques de resiliència**: indicadors de robustesa del sistema davant fallades

### Processament d'Arxius EPANET
- **Càrrega d'arxius `.inp`**: amb pre-processament automàtic de problemes comuns de format (p. ex. unitats invàlides a la secció `[BACKDROP]`)
- **Exportació de resultats a JSON**

## Instal·lació i Configuració

### Configuració de l'Entorn Python

WNTR requereix un entorn Python correctament configurat. A macOS s'utilitza un entorn virtual per evitar problemes de signatura de codi amb el Python del sistema (NumPy/SciPy):

```bash
# Configuració automàtica
./setup-python-wntr.sh

# Configuració manual
python3 -m venv venv-wntr
source venv-wntr/bin/activate
pip install numpy>=1.20 scipy>=1.7 pandas>=1.3 networkx>=2.6 matplotlib>=3.4 wntr>=0.5.0
```

### Configuració de l'Entorn

`PYTHON_PATH` és opcional: si no s'estableix, l'aplicació intenta detectar automàticament un Python vàlid amb WNTR instal·lat. Si vols forçar-ne un de concret, afegeix-lo al teu arxiu `.env`:

```env
PYTHON_PATH=/ruta/al/repositori/boorie_cliente/venv-wntr/bin/python3
```

### Verificació

Verifica la instal·lació:

```bash
./check-python-wntr.js
# o
./run-with-wntr.sh python test-wntr-functionality.py
```

L'aplicació també exposa un canal IPC (`wntr:check-python`) que comprova en temps real si Python i WNTR estan disponibles, i mostra instruccions d'instal·lació específiques per plataforma (macOS, Windows, Linux) si no ho estan.

## Arquitectura

La integració es divideix en tres capes: el servei Python que fa el càlcul, el wrapper TypeScript que invoca el procés Python, i els manejadors IPC que exposen les operacions al frontend.

### Capa de Servei Python

#### Servei WNTR (`backend/services/hydraulic/wntrService.py`)

La classe `WNTRService` encapsula les operacions sobre el model de xarxa carregat:

```python
class WNTRService:
    def __init__(self):
        self.current_model = None
        self.model_path = None
        self.temp_file_path = None

    def load_inp_file(self, file_path: str) -> Dict[str, Any]:
        """Carregar un arxiu EPANET .inp i retornar informació de xarxa
        (nodes, enllaços, opcions, patrons, corbes i resum de components)."""

    def run_simulation(self, simulation_type: str = 'single') -> Dict[str, Any]:
        """Executar una simulació hidràulica ('single' o 'extended')
        sobre el model carregat prèviament."""

    def analyze_network(self) -> Dict[str, Any]:
        """Analitzar topologia, demanda i energia de la xarxa carregada."""

    def export_to_json(self, output_path: str) -> Dict[str, Any]:
        """Exportar el model a un arxiu JSON."""
```

Quan es carrega un arxiu, el servei intenta corregir automàticament problemes comuns de format (com unitats invàlides a `[BACKDROP]`) abans de cridar `wntr.network.WaterNetworkModel`, i retorna missatges d'error més clars per a casos habituals (arxiu no trobat, format invàlid, unitats de backdrop incorrectes).

A banda d'aquest servei principal, el repositori inclou serveis Python addicionals més especialitzats per a anàlisi (`wntr_analysis_service.py`) i simulació (`wntr_simulation_service.py`), invocats per les capes de servei de simulació i anàlisi de TypeScript.

### Capa d'Interfície TypeScript

#### Wrapper WNTR (`backend/services/hydraulic/wntrWrapper.ts`)

`WNTRWrapper` no rep cap paràmetre al constructor: detecta automàticament la ruta de Python (`pythonDetector.ts`) i la ruta de l'script (`pythonScriptPath.ts`). Cada mètode public llença un procés Python (`child_process.spawn`), li passa una comanda i arguments, i interpreta la sortida JSON escrita a `stdout`:

```typescript
class WNTRWrapper {
  async loadINPFile(filePath: string): Promise<{ success: boolean; data?: WNTRNetworkInfo; error?: string }>
  async runSimulation(filePath: string, simulationType?: 'single' | 'extended'): Promise<{ success: boolean; data?: SimulationResults; error?: string }>
  async analyzeNetwork(filePath: string): Promise<{ success: boolean; data?: NetworkAnalysis; error?: string }>
  async exportToJSON(filePath: string, outputPath: string): Promise<{ success: boolean; message?: string; error?: string }>
}
```

El wrapper gestiona explícitament casos d'error habituals del subprocés Python:
- **Codi de sortida `-9` a macOS**: indica que el procés Python ha estat terminat pel sistema per un problema de signatura de codi; el missatge d'error suggereix instal·lar Python amb Homebrew (`brew install python@3.11`).
- **Codi de sortida `9009` a Windows**: indica que l'àlies de la Microsoft Store està bloquejant `python.exe`; el missatge d'error guia l'usuari a desactivar-lo a la configuració de Windows.
- **`ModuleNotFoundError` per a `wntr`**: es detecta a `stderr` i es retorna un missatge clar indicant que cal executar `pip install wntr`.
- **`ENOENT` en llançar el procés**: indica que Python no s'ha trobat al sistema, amb instruccions d'instal·lació específiques per plataforma.

### Capa de Manejadors IPC

#### Manejador WNTR (`electron/handlers/wntr.handler.ts`)

A diferència d'una classe amb pocs mètodes, aquest arxiu exporta una funció `setupWNTRHandlers()` que registra un canal IPC (`ipcMain.handle`) per a cada operació disponible. Els canals principals són:

| Canal IPC | Descripció |
|---|---|
| `wntr:check-python` | Comprova si Python i WNTR estan disponibles |
| `wntr:load-inp-file` | Obre un diàleg natiu i carrega l'arxiu `.inp` seleccionat |
| `wntr:load-inp-from-path` | Carrega un arxiu `.inp` a partir d'una ruta coneguda |
| `wntr:save-inp-file` | Desa contingut com a arxiu `.inp` via diàleg de desat |
| `wntr:run-simulation` | Executa una simulació (`single` o `extended`) sobre l'arxiu actiu |
| `wntr:run-hydraulic-simulation` / `wntr:run-water-quality-simulation` / `wntr:run-scenario-simulation` | Simulacions amb paràmetres específics |
| `wntr:analyze-network` | Anàlisi general de la xarxa carregada |
| `wntr:analyze-network-topology` | Anàlisi topològica (connectivitat, ponts, punts d'articulació) |
| `wntr:analyze-component-criticality` | Criticitat de components |
| `wntr:calculate-resilience-metrics` | Mètriques de resiliència |
| `wntr:export-json` | Exporta el model i resultats a JSON |
| `wntr:generate-simulation-report` / `wntr:generate-analysis-report` / `wntr:generate-comprehensive-report` | Generació d'informes |

L'arxiu actiu es manté en una variable global del procés principal (`global.currentWNTRFile`) un cop carregat, de manera que la resta d'operacions (simulació, anàlisi, exportació) no requereixen tornar a indicar la ruta de l'arxiu.

Abans d'executar una simulació, el manejador `wntr:run-simulation` passa per una validació de *guardrails* (`guardrailsWrapper.validateExecution`) que pot rebutjar l'operació si els paràmetres no són raonables, retornant `{ success: false, blockedBy: 'guardrail:execution', error }`.

Aquestes operacions s'exposen al frontend via `window.electronAPI.wntr` al script de preload (`electron/preload.ts`), amb noms equivalents (`checkPython`, `loadINPFile`, `loadINPFromPath`, `saveINPFile`, `runSimulation`, `runHydraulicSimulation`, `runWaterQualitySimulation`, `runScenarioSimulation`, `analyzeNetwork`, `analyzeNetworkTopology`, `analyzeComponentCriticality`, `calculateResilienceMetrics`, `exportJSON`, `generateSimulationReport`, `generateAnalysisReport`, `generateComprehensiveReport`).

## Exemples d'Ús

### Carregar una Xarxa

```typescript
const loadNetworkFile = async () => {
  try {
    setLoading(true);
    // Obre un diàleg natiu de selecció d'arxiu .inp
    const result = await window.electronAPI.wntr.loadINPFile();

    if (result.success) {
      setNetworkData(result.data);
      trackFileOperation('load', 'inp', true);
    } else {
      throw new Error(result.error);
    }
  } catch (error) {
    console.error('Error en carregar la xarxa:', error);
    trackFileOperation('load', 'inp', false, error.message);
  } finally {
    setLoading(false);
  }
};
```

### Executar Simulació Hidràulica

```typescript
const runHydraulicAnalysis = async () => {
  try {
    setAnalysisLoading(true);

    const result = await window.electronAPI.wntr.runSimulation({ simulationType: 'single' });

    if (result.success) {
      setSimulationResults(result.data);
    } else {
      throw new Error(result.error);
    }
  } catch (error) {
    console.error('La simulació ha fallat:', error);
  } finally {
    setAnalysisLoading(false);
  }
};
```

### Analitzar Topologia de la Xarxa

```typescript
const runTopologyAnalysis = async () => {
  const result = await window.electronAPI.wntr.analyzeNetworkTopology({});

  if (result.success) {
    const { is_connected, bridges, articulation_points } = result.data.topology;
    setTopologyResult({ is_connected, bridges, articulation_points });
  }
};
```

## Estructures de Dades

Aquestes interfícies provenen directament de `backend/services/hydraulic/wntrWrapper.ts`:

### Informació de Xarxa
```typescript
interface WNTRNetworkInfo {
  name: string;
  summary: {
    junctions: number;
    tanks: number;
    reservoirs: number;
    pipes: number;
    pumps: number;
    valves: number;
    patterns: number;
    curves: number;
  };
  nodes: WNTRNode[];   // { id, label, type: 'junction' | 'tank' | 'reservoir', x, y, ... }
  links: WNTRLink[];   // { id, label, type: 'pipe' | 'pump' | 'valve', from, to, ... }
  options: WNTROptions;
  patterns: Record<string, number[]>;
  curves: Record<string, WNTRCurve>;
}
```

### Resultats de Simulació
```typescript
interface SimulationResults {
  node_results: Record<string, Record<string, number>>
    | Record<number, Record<string, Record<string, number>>>;
  link_results: Record<string, Record<string, number>>
    | Record<number, Record<string, Record<string, number>>>;
  timestamps: number[];
}
```

### Resultats d'Anàlisi de Xarxa
```typescript
interface NetworkAnalysis {
  topology: {
    is_connected: boolean;
    bridges: string[][];
    articulation_points: string[];
  };
  hydraulic_analysis: any;
  demand_analysis: any;
  energy_analysis: any;
}
```

## Integració de Visualització

### Visualització de Xarxa (vis-network)
```typescript
// Integració vis-network, a partir de WNTRNetworkInfo
const createNetworkVisualization = (network: WNTRNetworkInfo) => {
  const nodes = network.nodes.map(node => ({
    id: node.id,
    label: node.label,
    x: node.x,
    y: node.y,
    color: getNodeColorByType(node.type)
  }));

  const edges = network.links.map(link => ({
    id: link.id,
    from: link.from,
    to: link.to,
    color: getLinkColorByType(link.type)
  }));

  return { nodes, edges };
};
```

### Visualització Geogràfica (Mapbox)
```typescript
// Integració Mapbox per a xarxes amb coordenades geogràfiques
const addNetworkToMap = (map: mapboxgl.Map, network: WNTRNetworkInfo) => {
  map.addSource('wntr-nodes', {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: network.nodes.map(node => ({
        type: 'Feature',
        geometry: { type: 'Point', coordinates: [node.x, node.y] },
        properties: { id: node.id, type: node.type }
      }))
    }
  });
};
```

## Gestió d'Errors

El servei Python (`wntrService.py`) envolta `load_inp_file`, `run_simulation`, `analyze_network` i `export_to_json` en blocs `try/except`, i tradueix errors tècnics habituals a missatges més clars. Per exemple, en carregar un arxiu:

```python
except Exception as e:
    error_msg = str(e)

    if "Backdrop units must be" in error_msg:
        error_msg = ("Invalid backdrop units in the INP file. The file may have been "
                      "created with a non-standard EPANET version. Please check the "
                      "[BACKDROP] section in your INP file.")
    elif "expected string or bytes-like object" in error_msg:
        error_msg = "Invalid file format. Please ensure this is a valid EPANET INP file."
    elif "No such file or directory" in error_msg:
        error_msg = "File not found. Please check the file path."

    return { 'success': False, 'error': error_msg, 'details': str(e) }
```

A la capa TypeScript, `WNTRWrapper` distingeix els errors de procés (codi de signatura de codi a macOS, àlies d'MS Store a Windows, mòdul `wntr` no instal·lat) dels errors retornats pel propi servei Python, com es descriu a la secció d'arquitectura.

## Solució de Problemes

### Problemes Comuns

1. **Problemes de l'entorn Python**
   ```bash
   which python3
   python3 --version
   python3 -c "import wntr; print(wntr.__version__)"
   pip3 install --upgrade wntr
   ```

2. **Python no trobat o bloquejat (Windows)**
   - Reinstal·la Python des de python.org marcant "Add Python to PATH".
   - Desactiva l'àlies d'execució d'aplicacions: *Configuració > Aplicacions > Configuració avançada d'aplicacions > Àlies d'execució d'aplicacions* i desactiva `python.exe`.

3. **Problema de signatura de codi a macOS (codi de sortida -9)**
   - Instal·la Python via Homebrew: `brew install python@3.11 && pip3 install wntr`.
   - Configura `PYTHON_PATH` cap a aquest Python, o torna a executar `./setup-python-wntr.sh`.

4. **Problemes de rutes d'arxiu**
   - Usa sempre rutes absolutes en passar arxius a les operacions WNTR.

5. **Problemes de memòria amb xarxes grans**
   - Allibera el model i força el recol·lector de brossa de Python (`gc.collect()`) després de processar xarxes molt grans.

### Mode de Depuració

```env
NODE_ENV=development
```

En mode desenvolupament, els errors del procés Python (sortida `stderr`) es registren a la consola del procés principal d'Electron.

## Millors Pràctiques

### Gestió d'Arxius
- Usar sempre rutes d'arxiu absolutes.
- Validar l'existència de l'arxiu abans de processar-lo.
- Gestionar correctament errors de permisos d'arxiu.

### Rendiment
- Evitar recarregar el mateix arxiu `.inp` repetidament quan no cal.
- Usar el tipus de simulació adequat (`single` per a estat estable, `extended` per a períodes llargs).
- Monitoritzar l'ús de memòria per a xarxes grans.

### Experiència d'Usuari
- Mostrar indicadors de progrés per a operacions llargues (càrrega, simulació, anàlisi).
- Mostrar missatges d'error clars a partir dels missatges ja traduïts pel servei Python.
- Implementar una UI responsiva durant el processament.

## Vegeu També

- [Documentació WNTR](https://wntr.readthedocs.io/)
- [Càlculs d'Enginyeria](Calculs-Enginyeria-CA.md)
- [Integració d'Analítiques](Integracio-Analitiques-CA.md)
- [Solució de Problemes](Solucio-Problemes-CA.md)
