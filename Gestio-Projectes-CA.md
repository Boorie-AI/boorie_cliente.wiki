# Guia de Gestió de Projectes

## Descripció General

Boorie proporciona eines de gestió de projectes dissenyades específicament per a fluxos de treball d'enginyeria hidràulica. Aquesta guia cobreix la creació de projectes, l'organització d'equip, la gestió de documents i el seguiment de càlculs dins del model `HydraulicProject`.

## Creació de Projectes

### 1. Configuració de Nou Projecte

Un projecte a Boorie (`HydraulicProject` a la base de dades) es defineix amb un tipus (`design`, `analysis`, `optimization`, `troubleshooting`), un tipus de xarxa (`distribution`, `transmission`, `collection`), una ubicació, un estat (`planning`, `design`, `review`, `approved`, `construction`, `completed`) i una llista de regulacions aplicables.

#### Plantilles de Projecte

**Sistema de Distribució d'Aigua**
```json
{
  "template": "water_distribution",
  "designCriteria": {
    "minPressure": 20,
    "maxPressure": 50,
    "maxVelocity": 3.0,
    "peakFactor": 2.5,
    "fireFlowDuration": 120
  },
  "materials": ["PVC", "HDPE", "Ductile_Iron"],
  "analysisTypes": ["hydraulic", "water_quality", "energy"]
}
```

**Recol·lecció d'Aigües Residuals**
```json
{
  "template": "wastewater_collection",
  "designCriteria": {
    "minSlope": 0.5,
    "maxVelocity": 5.0,
    "minVelocity": 0.6,
    "peakFactor": 4.0,
    "infiltration": 0.1
  }
}
```

Aquestes plantilles són exemples orientatius de criteris de disseny habituals; els valors concrets s'han d'ajustar a la normativa regional aplicable (vegeu [Estàndards Regionals](Estandards-Regionals-CA.md)).

### 2. Configuració del Projecte

#### Informació Bàsica
- **Nom del Projecte**: Identificador descriptiu
- **Descripció**: Text lliure amb detalls del projecte
- **Tipus i tipus de xarxa**: Segons les categories del model de dades (disseny/anàlisi/optimització/troubleshooting; distribució/transmissió/recollida)
- **Ubicació**: Informació geogràfica (país, regió, ciutat, coordenades)
- **Regulacions**: Llista de normatives regionals aplicables
- **Estat**: Fase actual del projecte dins del seu cicle de vida

## Equip de Projecte

### 1. Rols de Membres d'Equip

Cada projecte pot tenir diversos membres associats (`ProjectTeamMember`), cadascun amb un rol i un conjunt de permisos:

| Rol | Descripció |
|-----|-----------|
| `project_manager` | Responsable global del projecte |
| `design_engineer` | Enginyer/a responsable del disseny i els càlculs |
| `reviewer` | Revisió tècnica de càlculs i documents |
| `client` | Part interessada amb accés de consulta |
| `contractor` | Empresa o persona contractista vinculada al projecte |

Els permisos concrets de cada membre s'emmagatzemen com a dades estructurades associades al seu rol, de manera que es poden adaptar a les necessitats de cada projecte (per exemple, restringir qui pot executar simulacions o eliminar el projecte).

### 2. Vinculació amb el Xat IA

Les converses de xat amb l'assistent IA es poden vincular a un projecte concret (`projectId` a `Conversation`), de manera que l'historial de consultes i respostes queda associat al context del projecte hidràulic corresponent.

## Gestió de Documents

Boorie gestiona els documents associats a un projecte mitjançant el model `ProjectDocument`, amb un tipus (`calculation_memory`, `technical_spec`, `report`, `plan`, `compliance`), un estat (`draft`, `review`, `approved`) i un número de versió. Per a la base de coneixement general (no lligada a un projecte concret), Boorie utilitza el Unified Wisdom Center, que permet pujar i indexar documents PDF, TXT, DOC i DOCX amb cerca semàntica (RAG).

### 1. Tipus de Documents

#### Documents Tècnics
- Memòries de càlcul i especificacions tècniques
- Plànols de disseny i esquemàtics de xarxa (com a adjunts)
- Resultats d'anàlisi i simulacions WNTR
- Fotos del lloc i imatges d'equips (com a adjunts)

#### Documents Regulatoris
- Permisos de construcció i operació
- Codis i regulacions aplicables (vegeu [Estàndards Regionals](Estandards-Regionals-CA.md))
- Aprovacions governamentals i del client

### 2. Organització Suggerida de Documents

Una estructura orientativa per organitzar els documents d'un projecte (a nivell de fitxers adjunts o de carpeta de treball local) pot ser:

```
Arrel del Projecte/
├── 01-Disseny/
│   ├── Plànols/
│   ├── Especificacions/
│   └── Càlculs/
├── 02-Anàlisi/
│   ├── Models-WNTR/
│   ├── Resultats-Simulació/
│   └── Informes/
├── 03-Regulatori/
│   ├── Permisos/
│   ├── Estàndards/
│   └── Aprovacions/
├── 04-Construcció/
│   ├── As-Built/
│   └── Proves/
└── 05-Operacions/
    ├── Manuals/
    └── Manteniment/
```

### 3. Versionat de Documents

Cada `ProjectDocument` té un camp de versió (`1.0` per defecte) i un estat (`draft`, `review`, `approved`). Es recomana incrementar la versió manualment en desar canvis significatius i utilitzar l'estat per controlar el flux d'aprovació del document.

## Seguiment de Càlculs

Cada càlcul d'enginyeria executat dins d'un projecte es desa com a `HydraulicCalculation`, amb el seu tipus (p. ex. `pipe_sizing`, `pump_selection`, `head_loss`, `water_hammer`), les dades d'entrada, els resultats, les fórmules utilitzades i un indicador `verified`/`verifiedBy` per registrar qui ha validat el resultat. Vegeu [Càlculs d'Enginyeria](Calculs-Enginyeria-CA.md) per al detall de les fórmules disponibles.

## Procés de Disseny Típic

```mermaid
graph TD
    A[Inici del Projecte] --> B[Recopilació de Requisits]
    B --> C[Disseny Preliminar]
    C --> D[Modelat WNTR]
    D --> E[Anàlisi Hidràulica]
    E --> F[Optimització del Disseny]
    F --> G[Disseny Final]
    G --> H[Documentació]
    H --> I[Revisió i Aprovació]
    I --> J[Documents de Construcció]
```

### Tipus de Revisió

- **Revisió Tècnica**: Precisió d'enginyeria i compliment d'estàndards
- **Revisió per Parells**: Verificació creuada per altres enginyers (rol `reviewer`)
- **Revisió del Client**: Aprovació i retroalimentació de l'interessat (rol `client`)
- **Revisió Regulatòria**: Compliment de codis i permisos

## Seguretat de Dades

- Autenticació mitjançant OAuth2 amb Google o Microsoft (no hi ha autenticació per contrasenya pròpia)
- Tokens d'autenticació encriptats a nivell de sistema operatiu (`safeStorage` d'Electron)
- Dades del projecte emmagatzemades localment en una base de dades SQLite gestionada amb Prisma

## Còpia de Seguretat

Com que Boorie emmagatzema les dades localment en un fitxer SQLite (definit per `DATABASE_URL`, p. ex. `file:./dev.db`), es recomana incloure aquest fitxer en les rutines habituals de còpia de seguretat de l'equip, juntament amb els documents exportats des del Wisdom Center. No hi ha (encara) un servei de còpia de seguretat al núvol integrat a l'aplicació.

---

**Propers Passos**: Explora [Càlculs d'Enginyeria](Calculs-Enginyeria-CA.md) per a fluxos de treball detallats de càlculs tècnics dins de projectes.
