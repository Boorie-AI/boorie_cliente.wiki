# Boorie Cliente Wiki

**Boorie** is an advanced AI desktop client specialized for hydraulic engineers. Built with Electron, React, TypeScript, and Prisma, it combines multi-provider AI chat with specialized hydraulic engineering tools, WNTR integration for network analysis, and project management capabilities.

- Homepage: https://www.boorie.es/
- Repository: https://github.com/Boorie-AI/boorie_cliente
- Latest release / downloads: https://github.com/Boorie-AI/boorie_cliente/releases

## Pages

- [Setup and Development](Setup-and-Development) — prerequisites, install, environment variables, common commands
- [Architecture](Architecture) — tech stack, project structure, key patterns
- [Troubleshooting](Troubleshooting) — known issues and fixes (Python/WNTR, Ollama, packaging)

## Key Features

- **Multi-provider AI chat**: OpenAI, Anthropic Claude, Google Gemini, OpenRouter, Ollama
- **WNTR integration**: load/visualize EPANET (`.inp`) files, run hydraulic and water-quality simulations
- **Calculation engine**: pipe sizing (Darcy-Weisbach, Hazen-Williams), pump selection, tank volume, head loss
- **Unified Wisdom Center**: RAG-powered knowledge base (regulations, best practices, formulas) with document upload and semantic search
- **Project management**: hydraulic projects, documents, team collaboration, regulatory compliance tracking

## Reporting bugs

Use the [Issues](https://github.com/Boorie-AI/boorie_cliente/issues) tab with the `bug` label and the bug report template.
