# Project Management Guide

## 📋 Overview

Boorie organizes hydraulic engineering work around a single core entity: the **project** (`HydraulicProject` in the Prisma schema). A project groups a network model (WNTR/EPANET), engineering calculations, documents, and team metadata under one record in Boorie's local SQLite database. This guide covers how projects are actually created, configured, and managed in the current codebase — and is explicit about which collaboration and analytics features described in earlier drafts of this page are not yet implemented.

Boorie is a desktop client (Electron + React + TypeScript) backed by a local SQLite database accessed through Prisma. Each installation keeps its own database file (the `DATABASE_URL` value in `.env`, typically a `file:./...` path), so "project management" here means organizing data within one user's local database rather than a shared multi-tenant backend.

## 🚀 Project Creation

### 1. New Project Setup

#### Quick Start Project

The actual project-creation dialog (`src/components/hydraulic/NewProjectDialog.tsx`) collects a project type, a network type, and a location, then calls `hydraulic:create-project` over IPC:

```typescript
// Shape accepted by window.electronAPI.hydraulic.createProject(...)
const newProject = {
  name: "Urban Water Distribution - Phase 1",
  description: "Design and analysis of water distribution network for new residential development",
  type: "design",            // ProjectType: 'design' | 'analysis' | 'optimization' | 'troubleshooting'
  networkType: "distribution", // NetworkType: 'distribution' | 'transmission' | 'collection'
  location: {
    country: "Mexico",
    region: "Mexico City",
    city: "Mexico City",
    coordinates: [-99.1332, 19.4326]
  }
  // regulations: [] — populated automatically based on location by the RAG regulations service
};
```

On creation, the handler (`electron/handlers/hydraulic.handler.ts`) persists this as a `HydraulicProject` row: `name`, `description`, `type`, `networkType`, `location` (JSON string), `status` (defaults to `'planning'`), `regulations` (JSON array of regulation IDs), an optional `wntrModel` (serialized WNTR network), and a `metadata` JSON blob that currently holds `timeline` and `createdBy`.

#### Reference Design Criteria by Project Type

Boorie does not currently ship a built-in project-template picker (no `ProjectTemplate` model or template selector exists in the code). The values below are reference design criteria that hydraulic engineers commonly track for each project type — record them in your project's notes or as a `ProjectDocument` (see [Document Management](#-document-management)) rather than expecting Boorie to apply them automatically.

**Water Distribution System**
```json
{
  "projectType": "design",
  "networkType": "distribution",
  "designCriteria": {
    "minPressure": 20,          // m
    "maxPressure": 50,          // m
    "maxVelocity": 3.0,         // m/s
    "peakFactor": 2.5,
    "fireFlowDuration": 120     // minutes
  },
  "materials": ["PVC", "HDPE", "Ductile_Iron"],
  "analysisTypes": ["hydraulic", "water_quality", "energy"]
}
```

**Wastewater Collection**
```json
{
  "projectType": "design",
  "networkType": "collection",
  "designCriteria": {
    "minSlope": 0.5,            // %
    "maxVelocity": 5.0,         // m/s
    "minVelocity": 0.6,         // m/s
    "peakFactor": 4.0,
    "infiltration": 0.1         // L/s/km
  },
  "materials": ["PVC", "Concrete", "HDPE"],
  "analysisTypes": ["hydraulic", "capacity"]
}
```

**Industrial Water System**
```json
{
  "projectType": "analysis",
  "networkType": "transmission",
  "designCriteria": {
    "operatingPressure": 60,    // m
    "redundancy": "N+1",
    "efficiency": 85,           // %
    "uptime": 99.5              // %
  },
  "specialRequirements": ["process_water", "cooling_water", "fire_protection"]
}
```

### 2. Project Configuration

#### Basic Information (actual `HydraulicProject` fields)
- **name**: Descriptive identifier
- **description**: Optional free-text description
- **type**: `'design' | 'analysis' | 'optimization' | 'troubleshooting'`
- **networkType**: `'distribution' | 'transmission' | 'collection'`
- **location**: JSON object with `country`, `region`, optional `city` and `coordinates`
- **status**: `'planning' | 'design' | 'review' | 'approved' | 'construction' | 'completed'` (the frontend type also allows `'maintenance'`)
- **regulations**: JSON array of regulation IDs, applied automatically based on location
- **wntrModel**: optional serialized WNTR network (set when a network is saved into the project)
- **metadata**: free-form JSON used today for `timeline` and `createdBy`

There is no dedicated "Project Code", "Client", or "Budget" field in the current data model. If you need to track those, store them in the `description` field or in a `ProjectDocument` until structured fields exist.

#### Units Used in Calculations

Boorie's hydraulic formulas (not the project itself) carry their own unit system, defined in `src/types/hydraulic.ts`:

```typescript
export interface UnitSystem {
  length: 'meters' | 'feet'
  flow: 'm3/s' | 'L/s' | 'gpm' | 'cfs'
  pressure: 'mH2O' | 'kPa' | 'psi' | 'bar'
  diameter: 'mm' | 'inches'
}
```

Project-level settings such as design life, structural/seismic safety factors, or environmental factors are not yet modeled as structured fields — capture them as part of your calculation notes or project documents if you need them on record.

## 👥 Team Collaboration

### 1. The Team Data Model

Boorie's schema includes a `ProjectTeamMember` table and a corresponding `TeamMember` frontend type, which provide a foundation for per-project membership and permissions:

```typescript
// src/types/hydraulic.ts
interface TeamMember {
  id: string
  userId: string
  role: 'project_manager' | 'design_engineer' | 'reviewer' | 'client' | 'contractor'
  permissions: Permission[]
  joinedAt: Date
}

interface Permission {
  resource: 'project' | 'calculations' | 'documents' | 'network' | 'team'
  actions: ('read' | 'write' | 'delete' | 'approve')[]
}
```

```prisma
// prisma/schema.prisma
model ProjectTeamMember {
  id          String   @id @default(cuid())
  projectId   String
  userId      String   // email or user ID
  role        String   // 'project_manager' | 'design_engineer' | 'reviewer' | 'client'
  permissions String   // JSON with specific permissions
  joinedAt    DateTime @default(now())

  @@unique([projectId, userId])
}
```

**Current limitation**: as of this writing, there is no UI in Boorie for inviting users, assigning roles, or editing permissions, and no permission-enforcement layer reads the `permissions` field to gate actions in the app. The table exists and can be populated programmatically, but day-to-day team management (invitations, a role editor, an enforced permission matrix) is not implemented yet.

### 2. Real-Time Collaboration

Boorie runs as a local desktop application with its own SQLite database per installation. There is currently no WebSocket service, live-cursor presence, component locking, or automatic merge/conflict-resolution engine in the codebase. If multiple engineers need to work on the same project today, the practical options are:
- One engineer maintains the canonical project and shares exported network files (`.inp`) and documents with the rest of the team.
- Each engineer keeps their own copy of the project and reconciles changes manually (e.g., by comparing exported network files or document content).

Real-time multi-user editing is a reasonable feature to plan for, but it should not be advertised as available today.

## 📁 Document Management

### 1. Document Types

Boorie associates documents with a project through the `ProjectDocument` model. The `type` field (per `src/types/hydraulic.ts`) accepts:
- `calculation_memory` — engineering calculation write-ups
- `technical_spec` — technical requirements and specifications
- `report` — analysis results and recommendations
- `plan` — project/construction plans
- `regulation_compliance` — compliance and regulatory documentation

There is no separate document type for photos, contracts, or correspondence in the schema today; store those as attachments or general `report`/`technical_spec` entries, or manage them outside Boorie.

### 2. Document Organization

Boorie does not enforce a folder hierarchy — documents are rows in the database, not files in a tree. The structure below is a naming/organizational convention you can apply through document titles and the `category`/`type` fields if it helps your team, not something the app creates for you:

```
Project Root/
├── 01-Design/          (Drawings, Specifications, Calculations)
├── 02-Analysis/         (WNTR-Models, Simulation-Results, Reports)
├── 03-Regulatory/       (Permits, Standards, Approvals)
├── 04-Construction/     (As-Built, Testing, Commissioning)
└── 05-Operations/       (Manuals, Maintenance, Training)
```

#### Metadata Management (actual `ProjectDocument` fields)

```typescript
interface ProjectDocument {
  id: string
  projectId: string
  type: 'calculation_memory' | 'technical_spec' | 'report' | 'plan' | 'regulation_compliance'
  title: string
  content: string
  metadata: {
    author: string
    version: string
    status: 'draft' | 'review' | 'approved'
    approvedBy?: string
    approvalDate?: Date
  }
  attachments?: Attachment[]
  createdAt: Date
  updatedAt: Date
}
```

### 3. Version Control

The real model is simpler than a full version-history system: each `ProjectDocument` row carries a single `version` string field (default `"1.0"`) and a `status` field (`draft | review | approved`). There is no separate version-history table, no automatic major/minor/patch tracking, no checksum/file-size tracking, and no built-in diff/rollback between versions in the current code. To track revisions today:
- Increment the `version` string manually when you save a meaningful change.
- Record what changed inside the document `content` (e.g., a changelog section) or in a new `ProjectDocument` entry.
- Move the `status` field through `draft → review → approved` as the document is reviewed.

### 4. Document Processing (Wisdom Center / RAG)

Document upload and indexing for semantic search happens through the Unified Wisdom Center (`electron/handlers/document.handler.ts`), backed by separate `Document`/`DocumentChunk` models (distinct from `ProjectDocument`). What actually happens on upload:
- **Text extraction**: the uploaded file's text is extracted; if a PDF appears to be a scanned image with little or no extractable text, Boorie surfaces a warning asking you to run OCR before uploading — text extraction is not itself an automatic OCR pipeline.
- **Chunking and embeddings**: content is split into chunks and embedded (via the configured OpenAI or Ollama embedding provider) for semantic search.
- **Indexing**: chunks are stored with their embeddings for retrieval by the agentic RAG system.

Automatic entity extraction and AI-generated summaries are not implemented as part of this pipeline today.

## 📊 Project Dashboard

The current dashboard (`src/components/hydraulic/ProjectDashboard.tsx`) is intentionally simple: it lists your projects, lets you sort by name or creation date, shows each project's calculation count, and lets you create or open a project. It does not include Gantt charts, burndown charts, budget tracking, or executive/technical KPI dashboards — those would need to be built from the existing data (`HydraulicCalculation.verified`, `ProjectDocument.status`, project `status`) if you need them.

If you need progress reporting today, the most reliable source of truth is:
- **Calculations**: count of `HydraulicCalculation` rows per project, and how many are `verified`
- **Documents**: count of `ProjectDocument` rows per project, grouped by `status`
- **Project status**: the single `status` field on `HydraulicProject` (`planning` → `design` → `review` → `approved` → `construction` → `completed`)

## 🔄 Suggested Workflow

Boorie does not ship a configurable workflow/stage-gate engine, but the `status` fields on `HydraulicProject` and `ProjectDocument` map naturally onto a typical design process:

```mermaid
graph TD
    A[Project Initiation - status: planning] --> B[Preliminary Design - status: design]
    B --> C[WNTR Modeling]
    C --> D[Hydraulic Analysis]
    D --> E[Design Optimization]
    E --> F[Review - status: review]
    F --> G[Approval - status: approved]
    G --> H[Construction - status: construction]
    H --> I[Completed - status: completed]
```

Use document `status` (`draft → review → approved`) and the `verified`/`verifiedBy` fields on `HydraulicCalculation` to track technical, peer, and client review of individual deliverables — there is no separate built-in approval-hierarchy or review-routing engine, so reviewer assignment and sign-off tracking are currently a matter of team convention (e.g., recording the reviewer's name in `verifiedBy` or a document's `approvedBy`).

## 📈 Integrations

Boorie's real integration surface today is narrower than a generic PM tool:
- **EPANET**: import/export `.inp` files, the standard format for WNTR network models
- **Mapbox**: geographic visualization of network components (`VITE_MAPBOX_ACCESS_TOKEN`)
- **AI providers**: OpenAI, Anthropic, Google, OpenRouter, and Ollama for chat and embeddings

There is no GIS (ArcGIS/QGIS), CAD (AutoCAD/Civil3D), or ERP (SAP/Oracle) connector, and no public GraphQL/webhook API or SDK in the codebase. If your workflow depends on one of these, plan to export/import through `.inp` files and documents rather than expecting a live sync.

## 🔒 Security

What's actually implemented:
- **Authentication**: OAuth2 sign-in via Google and Microsoft (`electron/services/authService.ts`); tokens are encrypted at rest (`electron/services/security/token.security.service.ts`)
- **IPC isolation**: context isolation is enabled and the renderer has no direct Node integration — all access to the database and filesystem goes through typed IPC handlers
- **API key storage**: AI provider API keys are encrypted in the local database

What's not implemented: multi-factor authentication, project-level role-based or attribute-based access enforcement (the `ProjectTeamMember`/`Permission` data exists but isn't enforced — see [Team Collaboration](#-team-collaboration)), and any formal backup/disaster-recovery system with SLAs. Because Boorie stores data in a local SQLite file, backups are your own responsibility — copy the database file (the path configured by `DATABASE_URL`) using your OS's normal backup tools, or export individual projects/documents/networks.

---

**Next Steps**: Explore [Engineering Calculations](Engineering-Calculations.md) for detailed technical calculation workflows within projects, or [WNTR Integration](WNTR-Integration.md) for how network models are loaded and simulated.
