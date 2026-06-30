# Contributing to Boorie

Thank you for your interest in contributing to Boorie! This guide explains how to propose changes, the development workflow, and the conventions used across the codebase.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Development Workflow](#development-workflow)
- [Style Guide](#style-guide)
- [Submitting Pull Requests](#submitting-pull-requests)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)
- [Documentation](#documentation)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by the Boorie Code of Conduct (see the "Code-of-Conduct" wiki page). By participating, you are expected to uphold it.

## How Can I Contribute?

### Code Contributions

1. **Bug fixes** — check issues labeled [`bug`](https://github.com/Boorie-AI/boorie_cliente/labels/bug)
2. **New features** — check issues labeled [`enhancement`](https://github.com/Boorie-AI/boorie_cliente/labels/enhancement)
3. **Performance** — improve existing code without changing behavior
4. **Tests** — increase coverage of the Vitest test suite

### Documentation

1. Improve or expand existing technical documentation
2. Help translate documentation (the app already ships English, Spanish and Catalan locales)
3. Write tutorials and onboarding guides
4. Contribute practical examples and use cases

### Hydraulic Knowledge Base (RAG)

1. Contribute documentation about regional hydraulic regulations
2. Share specialized technical best practices
3. Document successful real-world implementations

These materials live under `rag-knowledge/` (`hydraulics/`, `regulations/`, `best-practices/`) and feed the Unified Wisdom Center's retrieval system.

### Community

1. Help other users by answering questions in [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions) or [Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
2. Share the project and real-world use cases
3. Report or triage issues you encounter

## Development Setup

Boorie is a TypeScript/Electron application (React + Vite frontend, Electron main process, Prisma/SQLite database). There is no Python package to install for the application itself — Python is only needed for the optional WNTR hydraulic-analysis backend (see the "WNTR-Python-Setup" wiki page).

```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/<your-username>/boorie_cliente.git
cd boorie_cliente

# Add the upstream repository
git remote add upstream https://github.com/Boorie-AI/boorie_cliente.git

# Install dependencies (this also runs `prisma generate` via postinstall)
npm install

# Copy the environment template and fill in the required values
cp .env.example .env
```

See the "Configuration" and "Installation-Guide" wiki pages for details on required environment variables (`DATABASE_URL`, `VITE_MAPBOX_ACCESS_TOKEN`, etc.).

## Development Workflow

### 1. Sync with upstream

```bash
git fetch upstream
git checkout main
git merge upstream/main
```

### 2. Create a branch

```bash
git checkout -b feature/short-description
# or
git checkout -b fix/short-description
```

### 3. Develop

- Write clean, readable TypeScript and prefer explicit types over `any` (ESLint will warn)
- Use the path aliases configured in `tsconfig.json`/`vite.config.ts` (`@/components/*`, `@/services/*`, `@/stores/*`, `@/types/*`, `@/utils/*`)
- Add or update tests for new functionality
- Update documentation when behavior changes

```bash
# Run the app in development mode (Vite + Electron)
npm run dev

# Type-check the project
npm run typecheck

# Lint
npm run lint
npm run lint:fix   # auto-fix what's fixable

# Run the test suite (Vitest)
npm test
npm run test:watch
npm run test:coverage
```

If you change `prisma/schema.prisma`, regenerate the Prisma client and apply the schema:

```bash
npm run db:generate
npm run db:push       # or npm run db:migrate for tracked migrations
```

## Style Guide

### TypeScript / React

- Strict typing is expected; avoid `any` where a real type can be used
- Components are organized by feature under `src/components/` (e.g. `hydraulic/`, `wisdom/`, `chat/`)
- Use Radix UI primitives for accessible components and TailwindCSS for styling
- State is managed with Zustand stores under `src/stores/` (one store per feature domain)
- All renderer-to-main communication must go through the IPC handlers in `electron/handlers/` and be exposed via the preload script — never enable direct Node integration in the renderer

### Python (WNTR service only)

The hydraulic analysis backend (`backend/services/hydraulic/wntrService.py`) is plain Python invoked as a child process. When touching it:

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Keep the JSON-based request/response protocol with the TypeScript wrapper (`wntrWrapper.ts`) backward compatible
- Test changes against the sample files in `test-files/`

### Commits

- Use descriptive commit messages in English or Spanish
- Recommended format: `type(scope): description` (conventional commits)
- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

```bash
# Good examples
git commit -m "feat(hydraulic): add friction-loss analysis to the calculation engine"
git commit -m "fix(wisdom): correct validation error in document upload"
git commit -m "docs: update installation guide"

# Avoid
git commit -m "changes"
git commit -m "fixed stuff"
```

## Submitting Pull Requests

1. **Before submitting**:
   - Make sure `npm run typecheck`, `npm run lint` and `npm test` all pass
   - Update documentation if behavior changed
2. **PR title**: follow the same format as commit messages; be clear and concise
3. **PR description**: explain what changed and why, reference related issues (`#123`), and include screenshots for UI changes
4. The repository ships a PR template (`.github/PULL_REQUEST_TEMPLATE.md`) covering hydraulic-engineering impact, internationalization, performance, and security checklists — fill it in as completely as relevant to your change

## Reporting Bugs

Use the [bug report template](https://github.com/Boorie-AI/boorie_cliente/issues/new?template=bug_report.md) and include:

- A clear description of the problem
- Steps to reproduce
- Expected vs. actual behavior
- Boorie version (currently `1.4.2`) and OS
- Relevant logs (the app logs through the gated logger in `backend/utils/logger.ts` / `src/utils/logger.ts`)

## Suggesting Enhancements

Use the [feature request template](https://github.com/Boorie-AI/boorie_cliente/issues/new?template=feature_request.md) and include:

- A clear description of the enhancement
- Motivation and use cases
- Alternatives you considered
- A proposed implementation, if you have one

## Documentation

### Structure

```
docs/
├── auth/                    # Authentication architecture notes
├── wiki/                    # Source content mirrored to the GitHub Wiki (en/es/ca)
├── MAPBOX_SETUP.md
├── WNTR_PYTHON_SETUP.md
├── UNIFIED_WISDOM_CENTER.md
└── ...
```

### Writing Documentation

- Use Markdown for all documents
- Include code examples where relevant
- Keep a professional but approachable tone
- Verify links and cross-references before submitting

## Community

- **Issues**: [github.com/Boorie-AI/boorie_cliente/issues](https://github.com/Boorie-AI/boorie_cliente/issues)
- **Discussions**: [github.com/Boorie-AI/boorie_cliente/discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)

There is no separate chat server or support mailbox for the project — GitHub Issues and Discussions are the primary channels for questions, bug reports, and proposals.

## Thank You

Your contribution helps Boorie support hydraulic engineers worldwide. Thanks for being part of the community!
