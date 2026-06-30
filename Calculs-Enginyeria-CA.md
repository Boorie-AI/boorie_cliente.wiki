# Guia de Càlculs d'Enginyeria

## Descripció General

Boorie incorpora un motor de càlcul d'enginyeria hidràulica (`HydraulicCalculationEngine`, a `backend/services/hydraulic/calculationEngine.ts`) que registra fórmules estàndard del sector, valida els paràmetres d'entrada dins de rangs físics raonables, converteix automàticament unitats a sistema internacional (SI) i genera avisos i recomanacions tècniques a partir del resultat. Aquesta guia descriu els mòduls de càlcul realment implementats, com s'invoquen i com s'estenen amb anàlisis addicionals via WNTR.

## Com funciona el motor de càlcul

Cada fórmula es registra com un objecte `HydraulicFormula` amb:
- Un identificador (`id`) i una equació en notació matemàtica.
- Una llista de paràmetres (`FormulaParameter`), cadascun amb símbol, unitats acceptades, rang vàlid (`min`/`max`) i, opcionalment, un valor per defecte.

El mètode `calculate(formulaId, inputs)` segueix sempre el mateix flux:
1. **Validació**: comprova que tots els paràmetres requerits estiguin presents i dins del seu rang vàlid (`validateInputs`).
2. **Conversió d'unitats**: converteix cada entrada a la unitat estàndard SI corresponent mitjançant un `UnitConverter` intern (`convertToStandardUnits`).
3. **Càlcul**: executa la implementació concreta de la fórmula (`performCalculation`), que retorna el resultat junt amb els passos intermedis (`intermediateSteps`) per a fins didàctics i de traçabilitat.
4. **Avisos i recomanacions**: aplica regles heurístiques específiques de cada fórmula (`checkWarnings`, `generateRecommendations`).

El resultat final és un objecte `CalculationResult` amb el valor, la unitat, els passos intermedis, els avisos i les recomanacions.

## Fórmules implementades

El motor registra actualment sis fórmules, agrupades en quatre categories (`head_loss`, `flow`, `water_hammer`, `tank_sizing`, `pump`).

### 1. Pèrdua de càrrega per fricció en canonades

#### Equació de Darcy-Weisbach

```
hf = f · (L/D) · (V²/2g)
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `f` | Factor de fricció de Darcy (adimensional) | — | 0,008 – 0,1 |
| `L` | Longitud de la canonada | m, ft | 0 – 100.000 m |
| `D` | Diàmetre intern | m, mm, in | 0,01 – 10 m |
| `V` | Velocitat mitjana del flux | m/s, ft/s | 0 – 10 m/s |

Implementació real:

```typescript
private calculateDarcyWeisbach(inputs: Record<string, number>) {
  const { f, L, D, V } = inputs
  const g = 9.81

  const hf = f * (L / D) * (V * V) / (2 * g)

  return { value: hf, unit: 'm', steps: [ /* velocitat, L/D, hf */ ] }
}
```

A Boorie, el factor de fricció `f` és un paràmetre d'entrada de la fórmula Darcy-Weisbach; si no es coneix, es calcula prèviament amb el mòdul de Colebrook-White (vegeu a continuació).

#### Factor de fricció de Colebrook-White

```
1/√f = -2 · log10( ε/(3,7·D) + 2,51/(Re·√f) )
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `Re` | Nombre de Reynolds | — | 2.000 – 1×10⁸ |
| `ε` | Rugositat absoluta (per defecte 0,0015) | m, mm | 0 – 0,05 m |
| `D` | Diàmetre de la canonada | m, mm | 0,01 – 10 m |

Boorie el resol per iteració de punt fix (màxim 100 iteracions, tolerància 1×10⁻⁶):

```typescript
private calculateColebrookWhite(inputs: Record<string, number>) {
  const { Re, ε, D } = inputs
  let f = 0.02, f_old = 0, iterations = 0
  while (Math.abs(f - f_old) > 1e-6 && iterations < 100) {
    f_old = f
    const term1 = ε / (3.7 * D)
    const term2 = 2.51 / (Re * Math.sqrt(f))
    f = Math.pow(1 / (-2 * Math.log10(term1 + term2)), 2)
    iterations++
  }
  return { value: f, unit: 'dimensionless', steps: [/* iteracions */] }
}
```

#### Equació de Hazen-Williams

Boorie utilitza la forma en unitats SI directes (no la variant en unitats angleses amb conversió a polzades/gpm):

```
hf = 10,67 · (Q/C)^1,852 · L / D^4,8704
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `Q` | Cabal volumètric | m³/s, L/s, gpm | 0 – 10 m³/s |
| `C` | Coeficient de Hazen-Williams (per defecte 140) | — | 50 – 150 |
| `L` | Longitud de la canonada | m, ft | 0 – 100.000 m |
| `D` | Diàmetre intern | m, mm, in | 0,01 – 10 m |

```typescript
private calculateHazenWilliams(inputs: Record<string, number>) {
  const { Q, C, L, D } = inputs
  const hf = 10.67 * Math.pow(Q / C, 1.852) * L / Math.pow(D, 4.8704)
  return { value: hf, unit: 'm', steps: [/* aplicació de la fórmula */] }
}
```

Totes les entrades es converteixen automàticament a metres, m³/s, etc. abans de calcular, gràcies al `UnitConverter` (vegeu més avall).

### 2. Cop d'ariet (equació de Joukowsky)

```
ΔP = ρ · c · ΔV
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `ρ` | Densitat de l'aigua (per defecte 1000) | kg/m³ | 990 – 1010 |
| `c` | Velocitat de l'ona de pressió (celeritat, per defecte 1200) | m/s | 200 – 1500 |
| `ΔV` | Variació de velocitat del flux | m/s | 0 – 10 |

```typescript
private calculateWaterHammer(inputs: Record<string, number>) {
  const { ρ, c, ΔV } = inputs
  const ΔP = ρ * c * ΔV // Pa
  return { value: ΔP / 1000, unit: 'kPa', steps: [/* Joukowsky, conversió a kPa */] }
}
```

La celeritat `c` és un paràmetre d'entrada directe (amb valor per defecte 1200 m/s); el motor no la deriva automàticament a partir del mòdul d'elasticitat del material ni del gruix de paret. Si cal estimar-la manualment a partir de les propietats de la canonada, la fórmula clàssica és:

```
c = √( K/ρ / (1 + (K·D)/(E·e)) )
```

on `K` és el mòdul de compressibilitat de l'aigua, `E` el mòdul elàstic del material, `D` el diàmetre i `e` el gruix de paret. Aquest pas previ no està automatitzat dins del motor actual.

### 3. Dimensionament de dipòsits

```
V = Qmax · t + Vfire + Vemergency
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `Qmax` | Demanda punta horària | m³/h, L/s, gpm | 0 – 10.000 |
| `t` | Temps de regulació (per defecte 4 h) | h | 2 – 24 |
| `Vfire` | Reserva contra incendis (per defecte 0) | m³, L | 0 – 5.000 |
| `Vemergency` | Reserva d'emergència (per defecte 0) | m³, L | 0 – 5.000 |

```typescript
private calculateTankVolume(inputs: Record<string, number>) {
  const { Qmax, t, Vfire = 0, Vemergency = 0 } = inputs
  const V = Qmax * t + Vfire + Vemergency
  return { value: V, unit: 'm³', steps: [/* desglossament per components */] }
}
```

### 4. Potència requerida de bombeig

```
P = (ρ · g · Q · H) / (η · 1000)
```

| Símbol | Descripció | Unitats | Rang vàlid |
|---|---|---|---|
| `ρ` | Densitat de l'aigua (per defecte 1000) | kg/m³ | 990 – 1010 |
| `g` | Acceleració de la gravetat (per defecte 9,81) | m/s² | 9,78 – 9,82 |
| `Q` | Cabal de la bomba | m³/s, L/s | 0 – 10 |
| `H` | Alçada manomètrica total | m, ft | 0 – 1.000 |
| `η` | Rendiment de la bomba (per defecte 0,75) | decimal | 0,4 – 0,9 |

```typescript
private calculatePumpPower(inputs: Record<string, number>) {
  const { ρ, g, Q, H, η } = inputs
  const P = (ρ * g * Q * H) / (η * 1000) // kW
  return { value: P, unit: 'kW', steps: [/* potència hidràulica, aplicació rendiment, conversió kW */] }
}
```

Les lleis d'afinitat de bombes (relació cabal/velocitat lineal, alçada quadràtica, potència cúbica) són coneixement estàndard d'enginyeria útil per a anàlisi de variació de velocitat, però actualment **no** estan implementades com a fórmula pròpia dins del motor de càlcul.

## Avisos i recomanacions automàtics

El motor genera avisos (`checkWarnings`) i recomanacions (`generateRecommendations`) específics per fórmula, basats en llindars d'enginyeria habituals:

- **Darcy-Weisbach / Hazen-Williams**: avís de velocitat alta (> 3 m/s, risc d'erosió i sobrepressions) o baixa (< 0,6 m/s, risc de sedimentació); si la pèrdua de càrrega supera els 10 m, recomana augmentar el diàmetre o avaluar bombes d'impuls.
- **Cop d'ariet**: avís de sobrepressió extrema quan `ΔP` supera 1000 kPa, amb recomanació d'instal·lar calderins o vàlvules de tancament lent.
- **Dipòsits**: recomana verificar la normativa local de reserva mínima i considerar el creixement futur de la demanda.
- **Potència de bombeig**: avís si el rendiment és inferior al 60%, suggerint manteniment o substitució de la bomba.

## Conversió d'unitats

El `UnitConverter` intern admet conversió automàtica dins de quatre categories:

- **Longitud** (base: m): mm, cm, km, ft, in, mi.
- **Cabal** (base: m³/s): L/s, m³/h, gpm, cfs.
- **Pressió** (base: Pa): kPa, bar, psi, mH2O / m.c.a.
- **Temps** (base: s): min, h, day.

Quan s'introdueix un valor en una unitat reconeguda dins d'aquestes categories, es converteix automàticament a la unitat estàndard abans del càlcul; no cal fer conversions manuals als formularis de Boorie.

## Anàlisi avançada més enllà del motor de fórmules

Algunes anàlisis hidràuliques avançades **no** formen part del motor de fórmules (`calculationEngine.ts`), sinó que es resolen mitjançant simulació completa de xarxa amb WNTR/EPANET (vegeu la pàgina d'Integració WNTR):

- **Anàlisi de resiliència de xarxa**: Boorie calcula l'índex de Todini i altres mètriques de criticitat topològica mitjançant el servei Python `wntr_analysis_service.py` (mètode `calculate_resilience`), no mitjançant una fórmula independent al motor TypeScript.
- **Qualitat de l'aigua (decaïment de clor, edat de l'aigua)**: es resol amb simulacions de qualitat d'aigua via WNTR/EPANET sobre el model de xarxa importat, no amb una fórmula de decaïment exponencial aïllada al motor de càlcul.
- **Dimensionament òptim de diàmetre de canonada**: actualment és un procés manual/iteratiu per a l'enginyer (combinant les fórmules de pèrdua de càrrega anteriors amb restriccions de velocitat mínima i màxima), no una funció automatitzada al motor.
- **Anàlisi energètica i de variadors de freqüència (VFD)**, i **anàlisi formal d'incertesa** (propagació d'errors per distribucions estadístiques): són pràctiques recomanades d'enginyeria que l'usuari pot aplicar externament; no estan automatitzades dins de Boorie a hores d'ara.

## Validació i assegurament de qualitat

Independentment de l'eina, es recomanen les pràctiques habituals de verificació en enginyeria hidràulica:

- **Fórmules alternatives**: contrastar Darcy-Weisbach (amb Colebrook-White) i Hazen-Williams per al mateix tram, ja que poden divergir si el coeficient `C` no és representatiu del material i estat real de la canonada.
- **Anàlisi dimensional**: verificar que les unitats introduïdes són consistents abans d'interpretar el resultat, encara que el conversor automàtic en redueix el risc.
- **Límits físics**: contrastar velocitats, pressions i temps amb els rangs vàlids definits a cada paràmetre (vegeu les taules anteriors); el propi motor rebutja entrades fora de rang.
- **Comparació amb referències conegudes**: validar resultats davant de casos de prova o xarxes ja calibrades amb WNTR/EPANET.

---

**Propers Passos**: Explora [Estàndards Regionals](Estandards-Regionals-CA.md) per entendre com aquests càlculs s'apliquen a diferents marcs regulatoris i requisits locals, o [Integració WNTR](Integracio-WNTR-CA.md) per a l'anàlisi completa de xarxes (resiliència, qualitat de l'aigua, simulació hidràulica).
