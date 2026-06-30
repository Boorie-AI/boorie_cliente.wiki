# Engineering Calculations Guide

## 📐 Overview

Boorie includes a built-in hydraulic engineering calculation engine plus full EPANET/WNTR network simulation. This guide documents the formulas Boorie actually computes, the parameter ranges it validates against, and the standard engineering reference formulas an engineer would use alongside them (pump affinity laws, NPSH, wave-speed estimation, etc.). Sections are explicitly labeled as either **"Implemented in Boorie"** (with file references you can inspect) or **"Engineering reference"** (standard formulas useful for manual analysis, not a dedicated Boorie function).

## ⚙️ Calculation Engine Architecture

Boorie ships **two** calculation engines for the single-formula calculator:

- **Primary (Python)**: `backend/services/hydraulic/hydraulicCalculator.py`, invoked through `backend/services/hydraulic/calculatorWrapper.ts`. This is what runs by default.
- **Fallback (TypeScript)**: `backend/services/hydraulic/calculationEngine.ts`. If the Python process fails to start or errors out, the Electron handler automatically retries the same request against this in-process engine.

Both are wired up in `electron/handlers/hydraulic.handler.ts` behind these IPC channels:

| Channel | Purpose |
|---|---|
| `hydraulic:calculate` | Run a calculation for a given `formulaId` and inputs |
| `hydraulic:get-formulas` | List all available formulas (tries Python first, falls back to the TS catalog) |
| `hydraulic:get-formulas-by-category` | Filter formulas by category |

The frontend UI lives in `src/components/hydraulic/HydraulicCalculator.tsx`. Formula categories are constrained by the shared type definition in `src/types/hydraulic.ts`: `head_loss | pump | flow | water_hammer | tank_sizing`.

The two engines are **not identical** — the Python catalog (used first) exposes 7 formulas, while the TypeScript fallback exposes 6 (it adds a standalone Colebrook-White friction-factor solver but doesn't include continuity/orifice flow). Differences are called out below where relevant.

## 🌊 Pipe Flow Analysis

### Darcy-Weisbach Equation (implemented in Boorie)

The fundamental equation for head loss due to friction in a pipe:

```
hf = f × (L/D) × (V²/2g)
```

| Symbol | Meaning | Units | Validated range (Python engine) |
|---|---|---|---|
| `f` | Darcy friction factor (dimensionless) | – | 0.008 – 0.1 |
| `L` | Pipe length | m, ft, km | default 100 m |
| `D` | Internal diameter | m, mm, in | default 0.15 m |
| `V` | Flow velocity | m/s, ft/s | 0.1 – 5 m/s |

Boorie also reports the Reynolds number (`Re = V·D/ν`, with ν = 1.003×10⁻⁶ m²/s at 20 °C) alongside the head-loss result, and emits guidance rather than auto-switching friction models: if `Re < 2000` it suggests using `f = 64/Re` (laminar); if `Re > 4000` it suggests checking `f` against the Moody diagram or Colebrook-White.

**Worked example** (`f = 0.02`, `L = 100 m`, `D = 0.15 m`, `V = 1.5 m/s`):
- Velocity head: `V²/2g = 1.5²/19.62 = 0.115 m`
- `L/D = 100/0.15 = 666.7`
- `hf = 0.02 × 666.7 × 0.115 ≈ 1.53 m`
- `Re = 1.5 × 0.15 / 1.003×10⁻⁶ ≈ 2.24×10⁵` → turbulent, verify `f` against Colebrook-White.

Velocity warnings (both engines): `V < 0.6 m/s` → sedimentation risk; `V > 3 m/s` → erosion/noise risk.

### Colebrook-White Friction Factor (TypeScript engine only)

Available as a standalone formula (`colebrook-white`) in the TypeScript fallback engine (`calculationEngine.ts`), not currently exposed in the Python catalog. It solves the implicit equation iteratively:

```
1/√f = -2 · log10( ε/(3.7D) + 2.51/(Re·√f) )
```

Implementation (from `backend/services/hydraulic/calculationEngine.ts`):

```typescript
let f = 0.02 // initial guess
let f_old = 0
while (Math.abs(f - f_old) > 1e-6 && iterations < 100) {
  f_old = f
  const term1 = ε / (3.7 * D)
  const term2 = 2.51 / (Re * Math.sqrt(f))
  f = Math.pow(1 / (-2 * Math.log10(term1 + term2)), 2)
  iterations++
}
```

**Worked example** continuing from above (`Re ≈ 2.24×10⁵`, PVC roughness `ε = 0.0015 m`, `D = 0.15 m`, so `ε/D = 0.01`): the iteration converges to **f ≈ 0.038**, consistent with the Moody chart for that relative roughness and Reynolds number.

### Hazen-Williams Equation (implemented in Boorie)

Boorie implements the SI form (the same coefficient EPANET uses):

```
hf = 10.67 × L × Q^1.852 / (C^1.852 × D^4.871)
```

| Symbol | Meaning | Units | Validated range |
|---|---|---|---|
| `L` | Pipe length | m, ft, km | default 100 m |
| `Q` | Flow rate | m³/s, L/s, gpm | default 0.05 m³/s |
| `C` | Hazen-Williams roughness coefficient | – | 80 – 150, default 130 |
| `D` | Internal diameter | m, mm, in | default 0.15 m |

**Worked example** using the catalog defaults (`L = 100 m`, `Q = 0.05 m³/s`, `C = 130`, `D = 0.15 m`):
- Pipe area: `A = π·0.15²/4 = 0.01767 m²`, so `V = Q/A ≈ 2.83 m/s`
- `hf = 10.67 × 100 × 0.05^1.852 / (130^1.852 × 0.15^4.871) ≈ 5.2 m` over the 100 m run

Boorie also checks the `C` value itself: `C < 100` warns of old/rough pipe; `C > 140` recommends double-checking it matches the actual pipe material.

**Typical C values** (engineering reference, for selecting an input):

| Material | C (new) | C (aged/typical service) |
|---|---|---|
| PVC / plastic | 150 | 140–150 |
| Copper | 140 | 130–140 |
| New cast iron | 130 | 100–120 |
| Old/tuberculated cast iron | – | 60–80 |
| Concrete | 140 | 100–140 |
| Welded/new steel | 140–150 | 90–120 |
| Ductile iron (cement-lined) | 140 | 120–130 |

**US customary form** (engineering reference only — not what Boorie computes, but a correct alternate-unit version useful for cross-checking, with `Q` in gpm, `L` in ft, `D` in inches):

```
hf(ft) = 4.52 × Q(gpm)^1.852 × L(ft) / (C^1.852 × D(in)^4.8704)
```

## 🔢 Flow Formulas (implemented in Boorie, Python engine)

These two formulas exist in `hydraulicCalculator.py` but are not present in the TypeScript fallback catalog.

### Continuity Equation
```
Q = A × V
```
Defaults: `A = 0.0177 m²` (≈150 mm pipe), `V = 2 m/s`. Boorie also back-calculates the equivalent circular diameter `D = √(4A/π)` and warns if `V < 0.3 m/s` (stagnation risk) or `V > 5 m/s` (check pipe pressure rating).

**Example**: `Q = 0.0177 × 2 = 0.0354 m³/s`, `D_equiv ≈ 0.150 m`.

### Orifice Flow
```
Q = Cd × A × √(2gh)
```
| Symbol | Meaning | Range / default |
|---|---|---|
| `Cd` | Discharge coefficient | 0.5 – 0.8, default 0.62 |
| `A` | Orifice area | default 0.005 m² |
| `h` | Head above orifice centerline | default 2 m |

**Example**: `V = √(2 × 9.81 × 2) ≈ 6.26 m/s`, `Q = 0.62 × 0.005 × 6.26 ≈ 0.0194 m³/s` (≈19.4 L/s). Boorie warns when `h < 0.1 m` (low-head results may be inaccurate) and recommends checking for sharp edges when `Cd < 0.6`.

## ⚙️ Pump Calculations

### Pump Power (implemented in Boorie)
```
P = ρ × g × Q × H / η
```
| Symbol | Meaning | Range / default |
|---|---|---|
| `Q` | Flow rate | default 0.05 m³/s |
| `H` | Total dynamic head | default 30 m |
| `η` | Overall pump efficiency | 0.4 – 0.9, default 0.75 |

**Worked example** using catalog defaults: hydraulic power `= 1000 × 9.81 × 0.05 × 30 = 14,715 W ≈ 14.7 kW`; shaft power `= 14.7 / 0.75 ≈ 19.6 kW`. Boorie's recommendation engine then suggests a motor size with a 15% safety margin: `19.6 × 1.15 ≈ 22.6 kW`. It warns when `η < 0.5–0.6` (depending on engine) and flags `P > 100 kW` as a candidate for splitting across multiple pumps.

### Affinity Laws, NPSH, and Pump-Curve Operating Points (engineering reference)

Boorie's calculation engine does **not** include a dedicated pump-curve-intersection or NPSH function. For full pump-curve analysis against a system curve, use the WNTR/EPANET hydraulic simulation (see below), which solves the actual network rather than an isolated formula. The classic reference relationships remain useful for quick estimates:

**Affinity laws** (impeller speed change from N₁ to N₂):
```
Q₂/Q₁ = N₂/N₁
H₂/H₁ = (N₂/N₁)²
P₂/P₁ = (N₂/N₁)³
```

**NPSH available** (to compare against the pump's required NPSH from its manufacturer curve):
```
NPSHa = (Patm − Pvapor)/(ρg) + hs − hf − hv
```
where `hs` is static suction head (negative if suction lift), `hf` is suction-line friction loss, and `hv` is vapor pressure head at the operating temperature.

## 🛢️ Tank and Reservoir Calculations

Boorie's two engines define **different** `tank-volume` formulas — they are not interchangeable, so check which one answered your request.

### Cylindrical Tank Volume (Python engine, primary)
```
V = π × D²/4 × H
```
Defaults: `D = 3 m`, `H = 4 m` → `V = π × 9/4 × 4 ≈ 28.27 m³` (28,274 L). Boorie also reports a 95% effective volume (≈26,860 L) and warns on extreme aspect ratios: `H/D < 0.5` (too wide — check structural design) or `H/D > 3` (too tall — check stability).

### Regulation/Fire/Emergency Volume (TypeScript fallback engine)
```
V = Qmax × t + Vfire + Vemergency
```
| Symbol | Meaning | Range / default |
|---|---|---|
| `Qmax` | Peak hourly demand | m³/h, L/s, gpm |
| `t` | Regulation time | 2 – 24 h, default 4 h |
| `Vfire` | Fire-protection reserve | default 0 |
| `Vemergency` | Emergency storage reserve | default 0 |

For time-stepped tank-level simulation against an actual demand pattern (inflow/outflow, residence time, draw-down curves), Boorie relies on the WNTR/EPANET extended-period hydraulic simulation rather than a standalone JavaScript function — tanks are modeled as real network elements with level-controlled pumps/valves.

## 💥 Water Hammer (Joukowsky Equation, implemented in Boorie)

```
ΔP = ρ × c × ΔV
```
| Symbol | Meaning | Range / default |
|---|---|---|
| `c` | Pressure wave speed (celerity) | 900 – 1400 m/s (Python), 200 – 1500 m/s (TS fallback), default 1200 m/s |
| `ΔV` | Change in flow velocity | default 2 m/s |

**Worked example** with defaults: `ΔP = 1000 × 1200 × 2 = 2,400,000 Pa = 24 bar`; equivalent head rise `ΔH = ΔP/(ρg) ≈ 244.7 m`. Since `ΔP > 10 bar`, Boorie flags "High pressure surge — risk of pipe damage" and recommends surge protection. It also reports an illustrative "critical pipe length" `= c × (assumed 2 s closure)`, e.g. `1200 × 2 = 2400 m`.

### Estimating Wave Speed (engineering reference)

Boorie takes `c` as a direct input rather than deriving it from pipe material — use the Korteweg formula to estimate it beforehand:

```
c = √( K/ρ / (1 + (K·D)/(E·e)) )
```
where `K` is the bulk modulus of water (≈2.2 GPa), `ρ` is water density, `D` is pipe diameter, `e` is wall thickness, and `E` is the pipe material's modulus of elasticity (e.g. ≈200 GPa for steel, ≈3 GPa for PVC — which is why plastic pipes have much lower wave speeds, typically 300–500 m/s, than metal pipe, typically 1000–1400 m/s).

## 🧪 Water Quality and Network-Level Analysis (via WNTR)

Boorie does not implement chlorine decay, water age, or reliability as standalone JavaScript/TypeScript formulas. Instead, these are computed by the WNTR/EPANET integration described in [WNTR Integration](WNTR-Integration), via `backend/services/hydraulic/wntr_simulation_service.py` and `backend/services/hydraulic/wntr_analysis_service.py`, exposed through `electron/handlers/wntr.handler.ts`:

| IPC channel | Backend function | What it computes |
|---|---|---|
| `wntr:run-hydraulic-simulation` | `run_hydraulic` | Full extended-period hydraulic simulation (pressures, flows, tank levels) |
| `wntr:run-water-quality-simulation` | `run_water_quality` | Water age or source-trace analysis across the network over the simulation period |
| `wntr:analyze-network-topology` | `analyze_topology` | Network connectivity/topology metrics |
| `wntr:analyze-component-criticality` | `analyze_criticality` | Identifies pressure-deficient nodes |
| `wntr:calculate-resilience-metrics` | `calculate_resilience` | Composite resilience score |

**Criticality analysis**: runs a hydraulic simulation and flags any node whose minimum pressure drops below a threshold (default 10 m). Severity score = `min(deficit/10, 1.0)`, classified `high` (score > 0.7), `medium` (> 0.3), or `low`.

**Resilience analysis**: combines three components into a weighted overall score —
- **Hydraulic (40%)**: the Todini resilience index (`wntr.metrics.hydraulic.todini_index`), based on the network's surplus head above minimum requirements.
- **Topological (30%)**: average of algebraic connectivity and an approximate meshedness coefficient `(edges − nodes + 1)/(2·nodes − 5)`.
- **Economic (30%)**: currently a fixed placeholder value pending a full cost model, alongside a per-pipe cost heuristic (`length × diameter^1.5 × 100`) used for reporting. Treat economic comparisons across networks with caution; the hydraulic and topological components are the meaningful signal today.

Overall classification: `excellent` (> 0.8), `good` (> 0.6), `fair` (> 0.4), `poor` (otherwise).

**Water age / chlorine decay (engineering reference)**: Boorie's water-quality run currently exposes **Age** and **Trace** analysis modes. Full multi-species reaction modeling (bulk decay coefficient `kb`, wall decay coefficient `kw`) follows the standard EPANET first-order decay model and can be configured directly in the underlying `.inp` file even where it isn't yet a dedicated UI parameter:

```
C(t) = C₀ · e^(−kb·t)                         (bulk decay)
kw,eff = (4 · km · kw) / (D · (km + kw))       (effective wall decay, combined with bulk)
```
where `km` is the mass-transfer coefficient, typically estimated from the Sherwood number correlation `Sh = 0.0149 · Re^0.88 · Sc^0.33` for turbulent pipe flow.

## 📊 Built-In Validation

Rather than a separate cross-validation/uncertainty-analysis module, Boorie's calculation engines embed warnings and recommendations directly into each formula's result (`warnings[]` / `recommendations[]` in `CalculationResult`, see `src/types/hydraulic.ts`). Examples already covered above: velocity thresholds (0.6–3 m/s and 0.3–5 m/s depending on formula), pump efficiency thresholds, pressure-surge thresholds, and tank aspect-ratio checks. All unit conversions (length, flow, pressure, time) are handled by a dedicated converter in each engine before the formula runs, so inputs can be supplied in mixed unit systems (e.g. `ft`, `gpm`, `psi`) and are normalized to SI before calculation.

---

**Next Steps**: Explore [Regional Standards](Regional-Standards) to understand how these calculations apply to different regulatory frameworks and local requirements, or [WNTR Integration](WNTR-Integration) for full network-level hydraulic and water-quality simulation.
