# Guia d'Integració d'IA

Boorie integra múltiples proveïdors d'IA per oferir assistència conscient del context per a tasques d'enginyeria hidràulica. Aquesta guia cobreix la configuració, l'ús i els fluxos de treball avançats.

## Proveïdors d'IA Suportats

Boorie suporta cinc proveïdors d'IA (`backend/services/aiProvider.service.ts`):

### Models OpenAI GPT
**Ideal per a**: Consultes generals d'enginyeria hidràulica, generació de codi, documentació

- **Models**: família GPT-4 (GPT-4, GPT-4 Turbo, GPT-4o) i GPT-3.5 Turbo
- **Fortaleses**: Coneixement ampli, excel·lent raonament, generació de codi
- **Casos d'Ús**: Càlculs de disseny, resolució de problemes, documentació

### Anthropic Claude
**Ideal per a**: Escriptura tècnica, anàlisi complex, compliment regulatori

- **Models**: família Claude (Opus, Sonnet, Haiku)
- **Fortaleses**: Precisió tècnica, context extens, enfocat a la seguretat

### Google Gemini
**Ideal per a**: Anàlisi multimodal, interpretació de dades visuals

- **Models**: Gemini Pro i variants amb suport de visió
- **Fortaleses**: Capacitats multimodals, integració amb serveis de Google

### OpenRouter
**Ideal per a**: Accés a múltiples models, optimització de costos

- **Models**: Múltiples models de diferents proveïdors a través d'una única API
- **Fortaleses**: Varietat de models, preus competitius, API unificada

### Ollama (IA Local)
**Ideal per a**: Projectes sensibles a la privacitat, ús sense connexió

- **Models**: Qualsevol model compatible amb Ollama instal·lat localment (Llama, Mistral, CodeLlama, etc.)
- **Fortaleses**: Privacitat total, sense costos d'API, personalitzable

Per a cada proveïdor, Boorie consulta dinàmicament la llista de models disponibles contra l'API corresponent (o contra el servidor Ollama local), de manera que els models mostrats a la interfície sempre reflecteixen el catàleg actual del proveïdor.

## Configuració

### 1. Configuració de Proveïdors

#### Des dels Ajustos de l'Aplicació (mètode recomanat)
1. Navega a **Ajustos** -> **Proveïdors AI**.
2. Fes clic a **Afegir Proveïdor**.
3. Selecciona el tipus de proveïdor (openai, anthropic, google, openrouter, ollama).
4. Introdueix les credencials API.
5. Prova la connexió.
6. Estableix-lo com a predeterminat (opcional).

Les claus API introduïdes des de l'aplicació es desen **xifrades a la base de dades local** (SQLite), no en text pla.

#### Variables d'Entorn (opcional, només per a arrencada inicial)

`PYTHON_PATH` i les variables `VITE_*` són les úniques recollides a `.env.example`. Tot i això, el codi backend llegeix opcionalment unes poques variables addicionals com a valor inicial (*seed*) per als proveïdors integrats la primera vegada que s'executa l'aplicació, abans que hi hagi cap proveïdor configurat a la base de dades:

```env
# Valor inicial opcional per al proveïdor OpenAI (no presents a .env.example)
OPENAI_API_KEY=sk-your-openai-api-key

# Valor inicial opcional per al proveïdor Anthropic
ANTHROPIC_API_KEY=sk-ant-your-anthropic-key

# URL base opcional per a Ollama (per defecte http://localhost:11434)
OLLAMA_BASE_URL=http://localhost:11434
```

Google i OpenRouter no tenen variable d'entorn de seed equivalent: es configuren sempre des de **Ajustos** -> **Proveïdors AI**. No existeixen variables del tipus `*_MODEL` (p. ex. `OPENAI_MODEL`); el model es tria des de la configuració del proveïdor a la base de dades o en cada conversa.

### 2. Paràmetres del Model

#### Ajustos de Temperatura
- **0.0-0.2**: Càlculs precisos, respostes factuals
- **0.3-0.7**: Equilibri entre creativitat i precisió
- **0.8-1.0**: Solucions creatives, pluja d'idees

#### Gestió de Finestra de Context
- **Context Curt** (1K-4K tokens): Càlculs ràpids
- **Context Mitjà** (8K-16K tokens): Anàlisi estàndard
- **Context Llarg** (32K+ tokens): Informes exhaustius

## Interfície de Xat

### 1. Xat Bàsic
```
Usuari: Calcula la pèrdua per fricció en una canonada de 300mm de diàmetre amb 150 L/s de cabal

AI: T'ajudaré a calcular la pèrdua per fricció de la teva canonada.

Paràmetres donats:
- Diàmetre de canonada: 300 mm (0.3 m)
- Cabal: 150 L/s (0.15 m³/s)

Usant l'equació de Darcy-Weisbach:
hf = f × (L/D) × (V²/2g)

Primer, calculem la velocitat:
Àrea = π × (D/2)² = π × (0.15)² = 0.0707 m²
Velocitat = Q/A = 0.15/0.0707 = 2.12 m/s

[Continua amb càlcul detallat...]
```

### 2. Respostes Conscients del Context
Boorie proporciona context automàtic sobre:

#### Dades del Projecte Actual
- Topologia de xarxa i components
- Resultats recents de simulació
- Especificacions i restriccions del projecte

#### Estàndards Regionals
- Regulacions i codis locals
- Especificacions de materials
- Requisits de seguretat

#### Historial de Càlculs
- Resultats d'anàlisi previs
- Variacions de paràmetres
- Suggeriments d'optimització

Aquest context s'enriqueix mitjançant el sistema de RAG agèntic de Boorie (`electron/handlers/agenticRAG.handler.ts`), que recupera coneixement rellevant del Centre de Saviesa Unificat (regulacions, bones pràctiques, formularis tècnics) i el repositori de xarxes (`electron/handlers/networkRepository.handler.ts`).

### 3. Funcions Avançades de Xat

#### Converses Multi-torn
```
Usuari: Analitza la distribució de pressió a Xarxa-01

AI: He analitzat la distribució de pressió a la teva xarxa. Aquests són els resultats principals:

1. Pressió mínima: 15.2 m al Node J-45
2. Pressió màxima: 87.3 m al Node J-12
3. 3 nodes per sota de la pressió mínima (20 m)

Vols que suggereixi solucions per a les àrees de baixa pressió?

Usuari: Sí, enfoca't en les solucions més rendibles

AI: Basant-me en una anàlisi de rendibilitat, aquestes són les meves recomanacions:

1. Instal·lar bomba de reforç al Node J-40 (€15,000)
   - Beneficis: Millora la pressió per a 12 nodes
   - ROI: 3.2 anys

2. Augmentar diàmetre de canonada de J-23 a J-45 (€8,500)
   - Beneficis: Redueix pèrdua de càrrega en 8.3 m
   - ROI: 2.1 anys (recomanat)
```

## Eines Potenciades per IA

Els exemples següents il·lustren el tipus de raonament que es pot obtenir combinant un proveïdor d'IA amb les dades del projecte i els resultats de simulació de WNTR; no representen botons o funcions independents, sinó interaccions de xat:

### 1. Assistent de Disseny

#### Optimització de Dimensionament de Canonades
```
Usuari: Optimitza les mides de canonada per a cost mínim mantenint 20m de pressió mínima

Resposta AI:
Cost actual de la xarxa: €145,230
Cost optimitzat de la xarxa: €128,940 (reducció del 11.3%)

Canvis recomanats:
- Canonada P-01: 400mm → 350mm (estalvi €3,200)
- Canonada P-15: 250mm → 300mm (cost €2,100, millora pressió)
- Canonada P-23: 200mm → 250mm (cost €1,800, elimina coll d'ampolla)

Estalvi net: €16,290
```

### 2. Anàlisi de Suport a la Decisió

- Anàlisi de consum històric a partir de dades del projecte
- Projeccions de creixement poblacional
- Models d'envelliment de components
- Suport a l'optimització del consum energètic

### 3. Compliment Regulatori

#### Verificació d'Estàndards
```
Usuari: Verifica el compliment NOM-127-SSA1 per a connexions residencials

Resposta AI:
Anàlisi de Compliment NOM-127-SSA1:

COMPLEIX:
- Pressió mínima: 22.5 m (requerit: 20 m)
- Pressió màxima: 48.3 m (límit: 50 m)
- Continuïtat del servei: 99.2% (requerit: 95%)

ATENCIÓ REQUERIDA:
- Clor residual: 0.18 mg/L al Node J-67 (mín: 0.2 mg/L)

RECOMANACIONS:
1. Instal·lar cloració automàtica al Node J-60
2. Revisar sistema de filtració a la Planta WTP-01
```

## Seguretat i Privacitat

### 1. Protecció de Dades
- Claus API emmagatzemades xifrades a la base de dades local (SQLite), mai en text pla.
- Aïllament de context a Electron: el procés de renderització no té accés directe a Node.js; tota comunicació amb el proveïdor d'IA passa pel procés principal via IPC segur.
- Disponibilitat de processament 100% local amb Ollama, sense enviar dades a cap servei extern.

### 2. Bones Pràctiques de Privacitat
- Revisa quin proveïdor uses per a dades sensibles del projecte: si la privacitat és crítica, prioritza Ollama (model local).
- No incloguis credencials ni dades personals dins dels missatges de xat.
- Recorda que els proveïdors d'IA en núvol (OpenAI, Anthropic, Google, OpenRouter) processen les consultes als seus propis servidors, segons les seves pròpies polítiques de privacitat.

## Millors Pràctiques

### 1. Disseny de Consultes
- Ser específic sobre requisits i restriccions
- Incloure context rellevant (unitats, estàndards, ubicació)
- Demanar explicacions pas a pas
- Sol·licitar múltiples alternatives de solució

### 2. Selecció de Model
- **Càlculs ràpids**: models petits/ràpids (p. ex. GPT-3.5 Turbo, Claude Haiku)
- **Anàlisi complex**: models de gamma alta (p. ex. GPT-4, Claude Sonnet/Opus)
- **Anàlisi visual**: Gemini Pro amb suport de visió
- **Sensible a la privacitat**: models locals d'Ollama

### 3. Optimització de Costos
- Usar context més curt per a consultes simples
- Reutilitzar resultats de càlculs ja realitzats en comptes de repetir-los
- Agrupar consultes similars
- Comparar preus entre proveïdors via OpenRouter quan calgui

### 4. Assegurament de Qualitat
- Sempre verificar càlculs d'IA de forma independent
- Creuar referències amb estàndards i regulacions
- Revisar suggeriments amb enginyers experimentats
- Mantenir el judici professional en la presa de decisions

---

**Propers Passos**: Explora [Integració WNTR](Integracio-WNTR-CA.md) per combinar les perspectives d'IA amb modelat hidràulic avançat.
