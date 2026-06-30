# Regional Standards Guide

## 🌍 Overview

Boorie supports multiple regional standards and regulations for hydraulic engineering projects. This guide covers major international, national, and local standards with practical implementation guidance.

Learn more about Boorie at [boorie.es](https://www.boorie.es/).

### What's actually wired into Boorie today

Boorie's regulatory knowledge is built from two real pieces of the codebase, and it's worth being precise about what each one does:

- **Regulation auto-matching** (`backend/services/hydraulic/contextProcessor.ts`, `identifyApplicableRegulations`): when a hydraulic project has a `region` set, Boorie's agentic context builder automatically attaches a short list of applicable regulation codes to the AI's working context. As of this writing it covers four regions:
  - **México**: `NOM-127-SSA1-1994` (water quality), `NOM-001-CONAGUA-2011` (water supply systems), `NOM-013-CONAGUA-2000` (distribution networks)
  - **Colombia**: `RAS 2000 Título B` (aqueduct systems), `Resolución CRA 688/2014` (tariff regulation), `Decreto 1575/2007` (drinking water protection and control system)
  - **España**: `RD 140/2003` (drinking water quality), `CTE DB-HS4` (water supply), `UNE-EN 805` (water supply systems)
  - **Chile**: `NCh 409` (drinking water requirements), `NCh 691` (drinking water conduction), `RIDAA` (domestic installations regulation)

  It also appends `ISO 24516-1` for `design`-type projects and `ISO 24511` for `collection`-type (wastewater) networks. This is a context-enrichment helper for AI answers, not an automated pass/fail compliance engine.

- **`Regulation` data model** (`src/types/hydraulic.ts`): every `HydraulicProject` can track an array of `Regulation` records (`code`, `name`, `country`, `category`, `requirements`, `effectiveDate`, `version`) for manual recordkeeping — there is no built-in numeric threshold validator (no `validateNOM127Compliance`-style function ships in the codebase today).

- **Wisdom Center regulatory catalog** (`rag-knowledge/regulations/`): a curated knowledge-base index for the RAG/semantic search system. The current catalog organizes regions as: 🇲🇽 México (NOM, CONAGUA), 🇨🇴 Colombia (RAS, CRA), 🇨🇱 Chile (NCh, SISS), 🇦🇷 Argentina (ENOHSA, AySA), 🇺🇸 USA (EPA, Safe Drinking Water Act), 🇪🇸 España (RD 140/2003, CTE), 🇵🇹 Portugal (DL 306/2007, ERSAR), 🇫🇷 Francia, 🇩🇪 Alemania (DIN 2000, DVGW), 🇦🇺 Australia (ADWG, WSAA), 🇸🇬 Singapur (PUB Standards), 🇯🇵 Japón (Water Supply Act). This is an organizational index for contributors — coverage depth varies by region and grows as documents are uploaded and indexed through the Wisdom Center, so don't assume every regulation below already has a fully indexed source document in the repo.
  - In the Wisdom Center UI (`src/components/wisdom/UnifiedWisdomPanel.tsx`), region is a **free-text filter field** (placeholder `Region (e.g., MX, CO, ES)`), not a fixed dropdown — any ISO-style country code you've tagged documents with will work.

The tables below cover the regulatory detail for the regions Boorie's matcher actively supports (México, Colombia, España, Chile), plus widely-used international/US reference standards (AWWA, EPA, ISO, WHO) that are useful background even though they aren't yet wired into automatic regulation matching.

## 🇲🇽 Mexico Standards

### 1. NOM-127-SSA1 (Water Quality)

#### Overview
- **Full Name**: Norma Oficial Mexicana NOM-127-SSA1, Agua para uso y consumo humano
- **Authority**: Secretaría de Salud (SSA)
- **Scope**: Drinking water quality standards and monitoring requirements
- **Note**: Boorie's `contextProcessor.ts` currently references `NOM-127-SSA1-1994` for regulation matching; verify against the latest published revision for new projects, as Mexican water-quality norms are periodically updated.

#### Key Requirements

**Physical and Chemical Parameters**
```typescript
interface NOM127WaterQuality {
  physical: {
    turbidity: { max: 1.0, units: 'NTU' };
    color: { max: 15, units: 'UC' };
    odor: { requirement: 'non_objectionable' };
    taste: { requirement: 'non_objectionable' };
  };
  chemical: {
    ph: { min: 6.5, max: 8.5 };
    totalDissolvedSolids: { max: 1000, units: 'mg/L' };
    chloride: { max: 250, units: 'mg/L' };
    sulfate: { max: 400, units: 'mg/L' };
    fluoride: { max: 1.5, units: 'mg/L' };
    nitrate: { max: 10, units: 'mg/L' };
  };
  disinfection: {
    freeChlorine: { min: 0.2, max: 1.5, units: 'mg/L' };
    combinedChlorine: { max: 3.0, units: 'mg/L' };
  };
}
```

**Pressure Requirements**
```typescript
interface NOM127PressureStandards {
  residential: {
    minimum: 20, // meters (≥ 1.5 kg/cm²)
    maximum: 50, // meters (≤ 5.0 kg/cm²)
    units: 'm'
  };
  commercial: {
    minimum: 25, // meters
    maximum: 50, // meters
    units: 'm'
  };
  industrial: {
    minimum: 30, // meters (varies by process)
    maximum: 70, // meters
    units: 'm'
  };
}
```

#### Example compliance check (reference pattern)

The snippet below is a worked example of how you could structure a NOM-127 pressure/chlorine check using Boorie's hydraulic simulation results — it's a pattern for project-side scripting against `HydraulicCalculation` output, not a function that ships built into Boorie today:

```typescript
const checkNOM127Pressure = (networkResults: NetworkResults): Violation[] => {
  const violations: Violation[] = [];

  for (const node of networkResults.nodes) {
    const pressure = node.pressure; // meters

    if (pressure < 20) {
      violations.push({
        type: 'pressure_low',
        nodeId: node.id,
        actual: pressure,
        required: 20,
        severity: 'critical',
        standard: 'NOM-127-SSA1'
      });
    }

    if (pressure > 50) {
      violations.push({
        type: 'pressure_high',
        nodeId: node.id,
        actual: pressure,
        required: 50,
        severity: 'warning',
        standard: 'NOM-127-SSA1'
      });
    }
  }

  return violations;
};
```

### 2. NOM-001-CONAGUA-2011 (Water Distribution Systems)

#### Design Criteria
```typescript
interface NOM001DesignCriteria {
  pipeSizing: {
    minDiameter: 100, // mm for distribution mains
    maxVelocity: 3.0, // m/s
    minVelocity: 0.3, // m/s (to prevent sedimentation)
  };
  storage: {
    regulationCapacity: 0.25, // 25% of max daily demand
    fireReserve: 2.0, // hours at fire flow rate
    emergencyReserve: 24.0, // hours at average demand
  };
  pumping: {
    redundancy: 'N+1', // At least one backup pump
    efficiency: 0.75, // Minimum 75% at duty point
    variableSpeed: true, // VFD required for energy efficiency
  };
}
```

#### Hydraulic Analysis Checklist
A NOM-001 review typically walks through:
1. **Static pressure analysis** — verify pressures at all nodes under zero-demand conditions.
2. **Peak hour demand analysis** — apply a peak factor (commonly ~2.5×) to average demand and re-run the network.
3. **Fire flow analysis** — size required flow by area/occupancy type and confirm residual pressure under fire-flow conditions.
4. **Minimum hour analysis** — check storage filling behavior at low demand (commonly ~0.5× average demand).

These steps map directly onto WNTR simulation runs in Boorie (see [WNTR Integration](WNTR-Integration.md)): load the network, set the demand multiplier for each scenario, run the simulation, and compare node pressures/tank levels against the criteria above.

### 3. NOM-013-CONAGUA-2000 and CNA Manual (Distribution Networks and Demand)

`NOM-013-CONAGUA-2000` (distribution networks) is the third regulation in Boorie's México matcher, alongside the long-standing CNA (Comisión Nacional del Agua) manual demand criteria commonly used for design:

```typescript
interface CNADemandStandards {
  residential: {
    dotation: {
      rural: 100,      // L/person/day
      urban: 150,      // L/person/day
      metropolitan: 200 // L/person/day
    };
    peakFactors: {
      daily: 1.2,      // Max daily / Average daily
      hourly: 2.5      // Max hourly / Average hourly
    };
  };
  commercial: {
    office: 6,         // L/m²/day
    retail: 5,         // L/m²/day
    restaurant: 40,    // L/m²/day
    hotel: 300         // L/room/day
  };
  industrial: {
    light: 0.5,        // L/s/hectare
    medium: 1.0,       // L/s/hectare
    heavy: 2.0         // L/s/hectare
  };
}
```

## 🇨🇴 Colombia Standards

### 1. RAS 2000 (Reglamento Técnico del Sector de Agua Potable y Saneamiento Básico)

Boorie's matcher specifically targets **RAS 2000 Título B** (acueducto systems), alongside **Resolución CRA 688/2014** (tariff regulation) and **Decreto 1575/2007** (drinking-water protection and control system).

#### Design Parameters
```typescript
interface RAS2000Standards {
  pressure: {
    minimum: 15, // meters (rural areas)
    minimumUrban: 20, // meters (urban areas)
    maximum: 60, // meters
    fireFlow: 10, // meters minimum during fire flow
  };
  velocity: {
    minimum: 0.3, // m/s
    maximum: 5.0, // m/s (distribution)
    transmission: 3.0, // m/s (transmission mains)
  };
  storage: {
    compensation: 0.15, // 15% of max daily demand
    emergency: 0.25, // 25% of max daily demand
    fireReserve: 'per_risk_level', // Varies by fire risk
  };
}
```

#### Population Growth Models
RAS 2000 recommends evaluating multiple population-projection methods for a design period and selecting the one with the strongest historical correlation:
- **Arithmetic growth**
- **Geometric growth**
- **Exponential growth**
- **Logistic growth** (with a saturation population ceiling)

```typescript
interface PopulationProjection {
  method: 'arithmetic' | 'geometric' | 'exponential' | 'logistic';
  currentPopulation: number;
  projectedPopulation: number;
  designPeriod: number;
  growthRate: number;
  confidence: number; // R² correlation of the selected method
}
```

### 2. Water Quality Regulation: Decreto 1575/2007 and Decree 1594/1984

Colombian potable-water quality is currently governed by **Decreto 1575/2007** (the regulation referenced by Boorie's matcher), which built on the earlier **Decree 1594/1984** (originally focused on water use and liquid waste discharge). Treat 1594/1984 as historical/background context rather than the current primary reference for drinking-water quality compliance.

#### Water Quality Parameters
```typescript
interface ColombianWaterQuality {
  physical: {
    turbidity: { max: 2, units: 'NTU' };
    color: { max: 15, units: 'UC' };
    temperature: { max: 30, units: '°C' };
  };
  chemical: {
    ph: { min: 6.5, max: 9.0 };
    alkalinity: { min: 30, units: 'mg/L CaCO3' };
    hardness: { max: 300, units: 'mg/L CaCO3' };
    iron: { max: 0.3, units: 'mg/L' };
    manganese: { max: 0.1, units: 'mg/L' };
  };
  bacteriological: {
    totalColiforms: { max: 0, units: 'CFU/100mL' };
    fecalColiforms: { max: 0, units: 'CFU/100mL' };
    ecoli: { max: 0, units: 'CFU/100mL' };
  };
}
```

## 🇪🇸 Spain Standards

### 1. RD 140/2003 (Calidad del agua de consumo humano)

`RD 140/2003` is the Spanish drinking-water-quality royal decree referenced directly by Boorie's matcher, alongside CTE DB-HS4 and UNE-EN 805 below.

### 2. CTE DB-HS (Código Técnico de la Edificación - Salubridad)

#### Installation Requirements
```typescript
interface CTEHSRequirements {
  pressure: {
    minimum: 100, // kPa (10 meters)
    maximum: 500, // kPa (50 meters)
    residual: 100, // kPa at most unfavorable point
  };
  flow: {
    minFlowRates: {
      washbasin: 0.1,    // L/s
      bathtub: 0.2,      // L/s
      shower: 0.15,      // L/s
      toilet: 0.1,       // L/s
      kitchen_sink: 0.15, // L/s
      washing_machine: 0.15 // L/s
    };
  };
  materials: {
    copper: { roughness: 0.0015, maxVelocity: 2.0 },
    steel: { roughness: 0.045, maxVelocity: 2.5 },
    pvc: { roughness: 0.0015, maxVelocity: 2.0 },
    pe: { roughness: 0.007, maxVelocity: 2.0 }
  };
}
```

#### Simultaneity Factor Calculation
```typescript
const calculateSimultaneityFactor = (numFixtures: number): number => {
  // CTE DB-HS formula for simultaneity
  if (numFixtures <= 5) {
    return 1.0;
  } else if (numFixtures <= 10) {
    return 0.8;
  } else if (numFixtures <= 15) {
    return 0.7;
  } else if (numFixtures <= 20) {
    return 0.6;
  } else {
    return Math.max(0.45, 1 / Math.sqrt(numFixtures - 10));
  }
};
```

### 3. UNE Standards

#### UNE-EN 805 (Water Supply Systems)
```typescript
interface UNE805Standards {
  designLife: {
    pipes: 50,         // years minimum
    pumps: 15,         // years
    valves: 25,        // years
    instrumentation: 10 // years
  };
  safetyFactors: {
    structural: 2.0,   // For pipe wall thickness
    hydraulic: 1.5,    // For capacity calculations
    pressure: 1.25     // For pressure ratings
  };
  testPressure: {
    factor: 1.5,       // × maximum operating pressure
    duration: 2.0,     // hours minimum
    allowableLeakage: 0.1 // L/s/km/bar
  };
}
```

## 🇨🇱 Chile Standards

Chile is the fourth region Boorie's matcher actively supports, referencing the following:

- **NCh 409** — Drinking water requirements (chemical, physical, and bacteriological quality)
- **NCh 691** — Drinking water conduction, treatment, storage, and distribution design
- **RIDAA** — Reglamento de Instalaciones Domiciliarias de Agua Potable y de Alcantarillado (domestic plumbing installations regulation)

```typescript
interface ChileWaterStandards {
  authority: 'SISS'; // Superintendencia de Servicios Sanitarios
  reference: ['NCh 409', 'NCh 691', 'RIDAA'];
  scope: 'drinking_water_quality_and_distribution_design';
}
```

## 🇺🇸 United States Standards (reference)

These US standards are widely used international/professional reference material in Boorie's knowledge base; they are not yet part of the automatic region-matching list in `contextProcessor.ts`.

### 1. AWWA Standards (American Water Works Association)

#### AWWA C900 (PVC Pressure Pipe)
```typescript
interface AWWAC900Standards {
  pressureClasses: {
    DR25: { pressure: 160, thickness: 'thin' },  // psi
    DR21: { pressure: 200, thickness: 'medium' }, // psi
    DR18: { pressure: 235, thickness: 'thick' },  // psi
    DR14: { pressure: 305, thickness: 'extra_thick' } // psi
  };
  bendingRadius: {
    minimum: (diameter: number) => diameter * 25, // × diameter
    deflection: 0.05 // 5% maximum
  };
  installation: {
    minimumCover: 0.6, // meters
    maximumCover: 6.0, // meters
    bedding: 'class_B' // ASTM D2321
  };
}
```

#### AWWA M32 (Distribution System Requirements)
```typescript
interface AWWAM32Distribution {
  pressure: {
    normal: { min: 35, max: 80 }, // psi (24-55 m)
    fire: { min: 20 },             // psi (14 m) residual
    static: { max: 150 }           // psi (105 m)
  };
  velocity: {
    transmission: { max: 8 },      // ft/s (2.4 m/s)
    distribution: { max: 10 },     // ft/s (3.0 m/s)
    service: { max: 15 }           // ft/s (4.6 m/s)
  };
  storage: {
    equalization: 0.25,            // 25% of peak demand
    fire: 'per_insurance_requirements',
    emergency: 'per_local_codes'
  };
}
```

### 2. EPA Standards

#### Safe Drinking Water Act (SDWA)
```typescript
interface EPAWaterQuality {
  primaryStandards: { // Health-based
    arsenic: { mcl: 0.010, units: 'mg/L' },
    lead: { actionLevel: 0.015, units: 'mg/L' },
    nitrate: { mcl: 10, units: 'mg/L' },
    totalColiforms: { mcl: 0, units: 'CFU/100mL' },
    turbidity: { tt: 1.0, units: 'NTU' }
  };
  secondaryStandards: { // Aesthetic
    chloride: { smcl: 250, units: 'mg/L' },
    iron: { smcl: 0.3, units: 'mg/L' },
    ph: { smcl: { min: 6.5, max: 8.5 } },
    sulfate: { smcl: 250, units: 'mg/L' },
    tds: { smcl: 500, units: 'mg/L' }
  };
}
```

## 🌐 International Standards (reference)

### 1. ISO Standards

`ISO 24516-1` (asset management) and `ISO 24511` (wastewater) are the two ISO standards actually appended by Boorie's matcher, based on project type and network type respectively. The broader ISO references below are useful background context.

#### ISO 24510 (Service Activities in Drinking Water Supply)
```typescript
interface ISO24510Framework {
  serviceObjectives: {
    accessibility: 'universal_access',
    availability: { target: 0.99, units: 'fraction' }, // 99% uptime
    continuity: { target: 24, units: 'hours/day' },
    quality: 'compliance_with_health_standards',
    quantity: 'adequate_for_health_and_dignity',
    regularity: 'predictable_service_patterns'
  };
  performanceIndicators: {
    coverage: 'population_served / total_population',
    adequacy: 'volume_supplied / volume_needed',
    efficiency: 'revenue_water / system_input_volume',
    sustainability: 'renewable_resources / total_resources'
  };
}
```

#### ISO 5667 (Water Quality Sampling)
```typescript
interface ISO5667SamplingProtocol {
  frequency: {
    continuous: ['turbidity', 'chlorine_residual'],
    daily: ['bacteriological'],
    weekly: ['chemical_basic'],
    monthly: ['chemical_comprehensive'],
    annual: ['heavy_metals', 'pesticides']
  };
  locations: {
    source: 'raw_water_intake',
    treatment: 'post_treatment',
    distribution: 'representative_points',
    consumer: 'tap_samples'
  };
  preservation: {
    bacteriological: { temperature: 4, time: 24, units: '°C, hours' },
    chemical: { preservative: 'as_required', time: 'varies' },
    metals: { acidification: 'HNO3_to_pH_2' }
  };
}
```

### 2. WHO Guidelines

#### WHO Drinking Water Quality Guidelines
```typescript
interface WHOWaterQuality {
  healthBased: {
    microbiological: {
      ecoli: { guideline: 0, units: 'CFU/100mL' },
      enterococci: { guideline: 0, units: 'CFU/100mL' },
      coliphages: { guideline: 0, units: 'PFU/100mL' }
    };
    chemical: {
      arsenic: { guideline: 0.01, units: 'mg/L' },
      fluoride: { guideline: 1.5, units: 'mg/L' },
      lead: { guideline: 0.01, units: 'mg/L' },
      mercury: { guideline: 0.006, units: 'mg/L' },
      nitrate: { guideline: 50, units: 'mg/L' }
    };
    radiological: {
      grossAlpha: { guideline: 0.5, units: 'Bq/L' },
      grossBeta: { guideline: 1.0, units: 'Bq/L' }
    }
  };
  aesthetic: {
    taste: 'acceptable_to_consumers',
    odor: 'acceptable_to_consumers',
    color: { guideline: 15, units: 'TCU' }
  };
}
```

## 🛠️ Implementation in Boorie

### 1. Regulation tracking on a project

Every `HydraulicProject` can carry a `regulations` array typed against the `Regulation` interface (`src/types/hydraulic.ts`):

```typescript
interface Regulation {
  id: string;
  code: string;
  name: string;
  country: string;
  category: 'water_quality' | 'design_standards' | 'operation' | 'safety';
  requirements: Requirement[];
  effectiveDate: Date;
  version: string;
}
```

This is manual recordkeeping — you (or your team) populate the list of regulations that apply to a given project; Boorie does not currently auto-populate this array.

### 2. AI context enrichment by region

The agentic hydraulic context builder automatically suggests applicable regulation codes for the AI to reference, based on the project's region, type, and network type (`backend/services/hydraulic/contextProcessor.ts`):

```typescript
async identifyApplicableRegulations(
  context: HydraulicContext
): Promise<string[]> {
  const regulations: string[] = [];

  // Region-specific regulations (México, Colombia, España, Chile today)
  if (context.region && countryRegulations[context.region]) {
    regulations.push(...countryRegulations[context.region]);
  }

  // Project-type and network-type regulations
  if (context.projectType === 'design') {
    regulations.push('ISO 24516-1');
  }
  if (context.networkType === 'collection') {
    regulations.push('ISO 24511');
  }

  return [...new Set(regulations)];
}
```

The resulting list is folded into the AI's working context so chat answers and generated recommendations can cite the right regulations for the project's location — it is informational, not an automated compliance gate.

### 3. Searching regulations in the Wisdom Center

Use the Wisdom Center's region filter (free text, e.g. `MX`, `CO`, `ES`, `CL`) together with category filters to narrow search results to regulatory documents, or use Shift+Enter for a semantic RAG search across the indexed knowledge base. See the Wisdom Center section of [AI Integration](AI-Integration.md) for details on uploading and indexing your own regional regulation documents.

## 📚 Best Practices

### 1. Standards Selection Criteria

#### Project Type Considerations
- **Municipal Water Supply**: National standards (NOM, RAS, CTE)
- **Industrial Applications**: Industry-specific standards + national
- **Rural Systems**: Simplified standards with appropriate relaxations
- **Emergency Systems**: Temporary standards with monitoring requirements

#### Geographic Considerations
- **Border Regions**: Consider standards from neighboring countries
- **International Projects**: Use most restrictive applicable standards
- **Remote Areas**: Adapt standards for local conditions and resources

### 2. Compliance Documentation

#### Recommended documentation to maintain per project
```typescript
interface ComplianceDocumentation {
  designMemorial: {
    standardsApplied: string[];
    justifications: string[];
    calculations: CalculationReference[];
    assumptions: string[];
  };
  analysisReports: {
    hydraulicAnalysis: AnalysisReport;
    qualityAnalysis?: QualityReport;
    reliabilityAnalysis?: ReliabilityReport;
  };
  complianceMatrix: {
    requirement: string;
    standard: string;
    compliance: 'compliant' | 'non_compliant' | 'not_applicable';
    evidence: string;
  }[];
  certifications: {
    professionalSeal: boolean;
    thirdPartyReview?: boolean;
    regulatoryApproval?: boolean;
  };
}
```

### 3. Continuous Compliance Monitoring

#### Implementation Strategy
- **Real-time Monitoring**: Key parameters with alarm thresholds
- **Periodic Assessment**: Scheduled compliance reviews
- **Documentation Management**: Maintain current standards database
- **Training Programs**: Keep team updated on standard changes

## 📞 Resources and Support

- **Product homepage**: [boorie.es](https://www.boorie.es/)
- **Source code and releases**: [github.com/Boorie-AI/boorie_cliente](https://github.com/Boorie-AI/boorie_cliente) (latest installers: v1.4.1 — see [Releases](https://github.com/Boorie-AI/boorie_cliente/releases))
- **Bug reports and feature requests**: [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
- **Community discussion**: [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)
- **License**: MIT License

---

**Next Steps**: For practical guidance on applying these standards to real-world projects, see [Engineering Calculations](Engineering-Calculations.md), or explore the hydraulic best-practices content in Boorie's Wisdom Center.
