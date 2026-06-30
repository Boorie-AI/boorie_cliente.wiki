# AI Integration Guide

Boorie integrates multiple AI providers to deliver context-aware assistance for hydraulic engineering tasks, backed by an agentic Retrieval-Augmented Generation (RAG) system over a curated hydraulic knowledge base. This guide covers provider setup, the RAG/knowledge pipeline, usage patterns, and troubleshooting.

## 🤖 Supported AI Providers

Boorie ships with five providers configurable from **Settings → AI Providers**, plus an additional provider (NVIDIA NIM) used internally and available for advanced/manual configuration. All chat-capable providers are dispatched through typed IPC handlers in the Electron main process (`electron/handlers/chat.handler.ts`); model lists are fetched live from each provider's API rather than hardcoded, so newer model releases become available automatically once you click **Refresh Models** — you don't need a Boorie update to use a new model a provider ships.

### OpenAI
**Best for**: General hydraulic engineering queries, code generation, documentation

- **Models**: Fetched live from the OpenAI `/v1/models` endpoint, filtered to chat-capable families (GPT-4o, GPT-4 Turbo, GPT-4, GPT-3.5 Turbo at the time of writing)
- **Strengths**: Broad knowledge, strong reasoning, code generation
- **Use Cases**: Design calculations, troubleshooting, documentation
- **API Key**: Required from [OpenAI Platform](https://platform.openai.com)

```typescript
// Conceptual provider configuration (stored encrypted in the database,
// configured via Settings → AI Providers)
{
  name: 'OpenAI',
  type: 'api',
  apiKey: 'sk-your-openai-api-key',
  config: { baseUrl: 'https://api.openai.com/v1' }
}
```

### Anthropic Claude
**Best for**: Technical writing, complex analysis, regulatory compliance

- **Models**: Fetched live from the Anthropic `/v1/models` endpoint; Boorie falls back to a small known-models list (Claude 3.5 Sonnet, Claude 3 Haiku, Claude 3 Opus) only if that call fails. Newer Claude families (e.g. Claude 4) appear automatically once Anthropic publishes them, without requiring code changes.
- **Strengths**: Technical accuracy, long context, careful reasoning
- **Use Cases**: Report generation, standards compliance, detailed analysis
- **API Key**: Required from [Anthropic Console](https://console.anthropic.com) — keys must start with `sk-ant-`

```typescript
{
  name: 'Anthropic',
  type: 'api',
  apiKey: 'sk-ant-your-anthropic-key',
  config: { baseUrl: 'https://api.anthropic.com/v1' }
}
```

### Google Gemini
**Best for**: Multimodal analysis, visual data interpretation

- **Models**: Fetched live from the Google Generative Language API (`generateContent`-capable models only); the in-app defaults list currently includes Gemini 1.5 Pro, Gemini 1.5 Flash, and Gemini Pro
- **Strengths**: Multimodal capabilities, large context windows
- **Use Cases**: Image analysis, diagram interpretation, data visualization
- **API Key**: Required from [Google AI Studio](https://aistudio.google.com)

```typescript
{
  name: 'Google',
  type: 'api',
  apiKey: 'your-google-api-key',
  config: { baseUrl: 'https://generativelanguage.googleapis.com/v1' }
}
```

### OpenRouter
**Best for**: Access to many models from multiple vendors through one API key

- **Models**: OpenRouter has no fixed default list in Boorie — the connection test confirms the key is valid, and you add the specific model IDs you want to use (e.g. `anthropic/claude-3-sonnet`, `meta-llama/llama-3.1-70b-instruct`) as custom models
- **Strengths**: Model variety, unified billing, useful for comparing vendors
- **Use Cases**: Model comparison, cost-effective scaling
- **API Key**: Required from [OpenRouter](https://openrouter.ai)

```typescript
{
  name: 'OpenRouter',
  type: 'api',
  apiKey: 'sk-or-your-openrouter-key',
  config: { baseUrl: 'https://openrouter.ai/api/v1' }
}
```

### Ollama (Local AI)
**Best for**: Privacy-sensitive projects, offline usage

- **Models**: Whatever you have pulled locally (Llama, Mistral, Qwen, etc.) — Boorie lists them via `GET /api/tags` and can pull new ones via `POST /api/pull` directly from the AI Providers panel
- **Strengths**: No data leaves the machine, no per-token API costs
- **Use Cases**: Confidential projects, air-gapped environments
- **Setup**: Install [Ollama](https://ollama.com) locally; Boorie defaults to `http://127.0.0.1:11434`, overridable with `OLLAMA_BASE_URL`

```typescript
{
  name: 'ollama',
  type: 'local',
  config: { baseUrl: 'http://127.0.0.1:11434' }
}
```

### NVIDIA NIM (advanced / internal use)
Boorie also has a fully working NVIDIA chat integration (`integrate.api.nvidia.com`) and model catalog fetch, seeded as a default provider in the database alongside OpenAI, Anthropic, and Ollama. It is not currently exposed as a quick-add button in the main AI Providers panel UI, but it can be configured the same way as any other API provider. Today its primary use inside Boorie is as the **judge model for the guardrails system** (see below), which can be pointed at either a local Ollama model or an NVIDIA-hosted model via `judgeProvider: 'ollama' | 'nvidia-api'`.

## 🛡️ Agentic RAG and the Hydraulic Knowledge Base

Beyond raw chat completions, Boorie runs an **agentic RAG pipeline** (`electron/handlers/agenticRAG.handler.ts` → `backend/services/hydraulic/agentic/agenticRAGService.ts`) that grounds answers in the curated hydraulic knowledge base exposed through the **Unified Wisdom Center** (regulations, best practices, formulas, and uploaded project documents — see the Unified Wisdom Center section of the project documentation).

### Vector store: Milvus Lite
Boorie embeds **Milvus Lite**, a self-contained vector database — there is no separate Docker container or external service to run. The Electron app launches it locally, writes its negotiated port to `data/boorie-milvus/port`, and the `MilvusService` singleton connects to `127.0.0.1:<port>`. If Milvus is unavailable for any reason, RAG quietly falls back to in-database chunk search rather than failing the query. Milvus stores several logical collections:

- `hydraulic_knowledge` — the indexed knowledge base / Wisdom Center documents
- `conversations` — chat history embeddings
- `agent_memory` — agentic workflow memory
- `guardrail_violations_vec` — guardrail audit vectors

### Embeddings
Embedding generation is provider-pluggable (`backend/services/embedding.service.ts`), currently supporting:

- **OpenAI** — `text-embedding-3-small` (1536 dims) or `text-embedding-3-large` (3072 dims), using `OPENAI_API_KEY`
- **Ollama** — any local embedding model (e.g. `nomic-embed-text`) served from `OLLAMA_BASE_URL` (defaults to `http://localhost:11434`)

The embedding model can be switched independently from the chat model in the Wisdom Center settings.

### Agentic retrieval workflow
A query submitted through the RAG handler runs through a small graph of nodes: **reformulate** the question for retrieval → **retrieve** from Milvus/the document store → **grade** the relevance of retrieved chunks against the question (technical-content and standards-alignment checks) → optionally fall back to **web search** (Brave Search API, technical-sites-only filtering) when local knowledge is insufficient → **generate** the final answer with citations. Each query is also wrapped by a **guardrails** layer (Python subprocess) that evaluates three rails — input, retrieval, output — and can block or flag a response; violations are persisted to a `GuardrailViolation` audit table.

### Relevant environment variables
```env
# RAG / agentic workflow
WEB_SEARCH_ENABLED=true          # enables the Brave Search fallback node
BRAVE_SEARCH_API_KEY=...         # required if WEB_SEARCH_ENABLED=true
AGENTIC_DEBUG=false              # verbose debug logging for the RAG graph

# Embeddings (Ollama path)
OLLAMA_BASE_URL=http://localhost:11434
```

## ⚙️ Configuration

### 1. Provider Setup (recommended path)

#### In Application Settings
1. Navigate to **Settings** → **AI Providers**
2. Click **Add Provider** (or use one of the pre-seeded OpenAI / Anthropic / Google / OpenRouter / Ollama entries)
3. Enter the API key (for cloud providers) or base URL (for Ollama)
4. Click **Test Connection** — on success Boorie automatically fetches and stores the available model list
5. Select a default model and mark the provider active

API keys entered this way are stored encrypted in the local database, not in plain `.env` files.

#### Environment Variables (optional seeding only)
Only a subset of providers read environment variables, and only as an optional way to pre-seed the default provider records the first time the app starts — they do **not** override values already saved in the database, and Google/OpenRouter have no environment-variable equivalent (they must be configured from the Settings UI):

```env
# Optional — seeds the default OpenAI provider on first run
OPENAI_API_KEY=sk-your-openai-api-key

# Optional — seeds the default Anthropic provider on first run
ANTHROPIC_API_KEY=sk-ant-your-anthropic-key

# Optional — seeds the default NVIDIA provider / guardrails judge model
NVIDIA_API_KEY=your-nvidia-api-key

# Local Ollama endpoint (used both for chat and for local embeddings)
OLLAMA_BASE_URL=http://localhost:11434
```

There is no `GOOGLE_API_KEY`, `OPENROUTER_API_KEY`, or per-provider `*_MODEL` environment variable read by the application — those must be set through **Settings → AI Providers**.

### 2. Model Parameters

#### Temperature Settings
- **0.0-0.2**: Precise calculations, factual responses
- **0.3-0.7**: Balanced creativity and accuracy
- **0.8-1.0**: Creative solutions, brainstorming

#### Context Window Management
- **Short Context** (1K-4K tokens): Quick calculations
- **Medium Context** (8K-16K tokens): Standard analysis
- **Long Context** (32K+ tokens): Comprehensive reports

#### Safety and Filtering
The guardrails layer described above (input / retrieval / output rails) is the primary safety mechanism for RAG-backed answers. For direct chat (no RAG), rely on standard prompt discipline and provider-side moderation.

## 💬 Chat Interface

### 1. Basic Chat
```
User: Calculate the friction loss in a 300mm diameter pipe with 150 L/s flow

AI: I'll help you calculate the friction loss for your pipe.

Given parameters:
- Pipe diameter: 300 mm (0.3 m)
- Flow rate: 150 L/s (0.15 m³/s)

Using Darcy-Weisbach equation:
hf = f × (L/D) × (V²/2g)

First, let's calculate the velocity:
Area = π × (D/2)² = π × (0.15)² = 0.0707 m²
Velocity = Q/A = 0.15/0.0707 = 2.12 m/s

[Continues with detailed calculation...]
```

### 2. Context-Aware Responses
Boorie provides automatic context about:

#### Current Project Data
- Network topology and components
- Recent simulation results
- Project specifications and constraints
- Team members and permissions

#### Regional Standards
- Local regulations and codes (via the Unified Wisdom Center's regional regulation catalog)
- Material specifications
- Safety requirements
- Design guidelines

#### Calculation History
- Previous analysis results
- Parameter variations
- Performance comparisons
- Optimization suggestions

### 3. Advanced Chat Features

#### Multi-turn Conversations
```
User: Analyze the pressure distribution in Network-01

AI: I've analyzed the pressure distribution in your network. Here are the key findings:

1. Minimum pressure: 15.2 m at Node J-45
2. Maximum pressure: 87.3 m at Node J-12
3. 3 nodes below minimum pressure (20 m)

Would you like me to suggest solutions for the low-pressure areas?

User: Yes, focus on the most cost-effective solutions

AI: Based on cost-effectiveness analysis, here are my recommendations:

1. Install booster pump at Node J-40 (€15,000)
   - Benefits: Improves pressure for 12 nodes
   - ROI: 3.2 years

2. Increase pipe diameter from J-23 to J-45 (€8,500)
   - Benefits: Reduces head loss by 8.3 m
   - ROI: 2.1 years (recommended)

[Continues with detailed analysis...]
```

#### Document Integration
- Upload technical documents through the Unified Wisdom Center for AI analysis (PDF, TXT, DOC, DOCX)
- Reference indexed standards and regulations during chat (via RAG retrieval)
- Extract data from drawings and specifications
- Generate compliance reports

## 🔧 AI-Powered Tools

The examples below illustrate the kind of guided, conversational workflows Boorie's chat interface supports on top of the hydraulic calculation engine (`backend/services/hydraulic/calculationEngine.ts`) and WNTR integration. Treat the specific numbers as illustrative output, not guaranteed formulas.

### 1. Intelligent Design Assistant

#### Pipe Sizing Optimization
```
User: Optimize pipe sizes for minimum cost while maintaining 20m minimum pressure

AI Response:
I'll optimize your network pipe sizes using a genetic algorithm approach:

Current network cost: €145,230
Optimized network cost: €128,940 (11.3% reduction)

Recommended changes:
- Pipe P-01: 400mm → 350mm (save €3,200)
- Pipe P-15: 250mm → 300mm (cost €2,100, improves pressure)
- Pipe P-23: 200mm → 250mm (cost €1,800, eliminates bottleneck)

Net savings: €16,290
Pressure compliance: 100% (all nodes > 20m)
```

#### Pump Selection
```
User: Select optimal pump for Station PS-02 with varying demand

AI Response:
Based on your demand patterns and system curve analysis:

Recommended Pump: Grundfos NBE 125-250
- Flow range: 50-200 L/s
- Head range: 35-65 m
- Efficiency: 82% at duty point
- Variable speed drive compatible

Performance analysis:
- Peak efficiency: 84% at 150 L/s, 45m
- Annual energy cost: €8,450
- Payback period: 4.2 years vs. fixed speed

Alternative VFD schedule:
- Night (22:00-06:00): 60% speed
- Day (06:00-22:00): Variable 70-100%
- Peak hours: 100% speed with staging
```

### 2. Predictive Analytics

#### Demand Forecasting
- Historical consumption analysis
- Population growth projections
- Industrial development impact
- Climate change considerations

#### Maintenance Scheduling
- Component aging models
- Failure probability analysis
- Cost-benefit optimization
- Resource allocation planning

#### Performance Monitoring
- Real-time deviation detection
- Efficiency trend analysis
- Energy consumption optimization
- Water loss identification

### 3. Regulatory Compliance

#### Standards Checking
```
User: Check NOM-127-SSA1 compliance for residential connections

AI Response:
NOM-127-SSA1 Compliance Analysis:

✅ COMPLIANT:
- Minimum pressure: 22.5 m (required: 20 m)
- Maximum pressure: 48.3 m (limit: 50 m)
- Service continuity: 99.2% (required: 95%)

⚠️ ATTENTION REQUIRED:
- Chlorine residual: 0.18 mg/L at Node J-67 (min: 0.2 mg/L)
- Turbidity spike detected

📋 RECOMMENDATIONS:
1. Install automatic chlorination at Node J-60
2. Review filtration system at Plant WTP-01
3. Implement continuous monitoring at critical points

Documentation generated and saved to project compliance folder.
```

#### Report Generation
- Automated compliance reports
- Performance summaries
- Design documentation
- Regulatory submissions

## 📊 Analytics Integration

Boorie uses **Microsoft Clarity** for product analytics (session recordings, usage events), configured through `VITE_CLARITY_PROJECT_ID` and `VITE_CLARITY_ENABLED`. Event tracking helpers live in `src/services/clarity.ts` (`trackClarityEvent`, `setClarityUserId`, `setClaritySessionTag`) and are wired up via `ClarityProvider` at the app root.

For the full list of tracked events, opt-out behavior, and configuration details, see [Analytics Integration](Analytics-Integration.md).

## 🔒 Security and Privacy

### 1. Data Protection
- API keys encrypted at rest in the local database
- Chat requests only include the context you provide in the conversation (project data is not transmitted unless it appears in your prompt or is retrieved by RAG)
- Ollama gives you a fully local processing option when no data should leave the machine
- Guardrails (input/retrieval/output rails) add an extra automated review layer for RAG-backed answers

### 2. Audit Trail
- Conversations and messages are persisted to the local database (`Conversation` / `Message` models)
- Guardrail rail decisions (allow/block, severity, reasoning, judge model used) are recorded in the `GuardrailViolation` table for review

### 3. Authentication
- OAuth2 sign-in is supported for Google and Microsoft accounts (`electron/services/authService.ts`); tokens are stored securely in the local database

## 🚀 Advanced Workflows

### 1. Multi-Model Comparison

Because provider configuration is symmetric (name, type, API key, base URL), it's straightforward to route the same prompt to two providers for comparison — e.g. send a compliance question to both Anthropic and OpenAI and compare the two answers side by side before trusting either one. This is a usage pattern rather than a built-in "ensemble" feature; there is currently no automated multi-provider voting/synthesis pipeline in the product.

### 2. Domain Adaptation Without Fine-Tuning

Boorie does not currently expose an in-app model fine-tuning workflow. The supported way to adapt the assistant to your organization's standards is to feed that knowledge into the **Unified Wisdom Center** (upload internal standards/specs, or index relevant regional regulations) so the agentic RAG pipeline retrieves and cites them automatically. If you want a genuinely custom local model, you can still use Ollama's own tooling directly (outside of Boorie):

```bash
# Create a custom hydraulic engineering model with Ollama
ollama create hydraulic-engineer -f ./Modelfile

# Modelfile content
FROM llama3.1:8b
SYSTEM You are a hydraulic engineering expert specializing in water distribution systems. You follow Mexican NOM standards and use metric units.
```

### 3. Programmatic / Advanced Integration

Boorie does not currently publish a standalone SDK or REST API for third-party integration. All AI provider calls are made from inside the Electron main process and exposed to the renderer only through the secure, typed IPC surface (`electron/handlers/chat.handler.ts`, `electron/handlers/aiProvider.handler.ts`, `electron/preload.ts` → `window.electronAPI`). Teams wanting to extend AI behavior should add or modify an IPC handler rather than expecting an external API endpoint.

## 🛠️ Troubleshooting

### Common Issues

#### API Connection Failures
1. **Check API Key**: Verify key format and permissions (Anthropic keys must start with `sk-ant-`)
2. **Network Connectivity**: Test internet connection
3. **Rate Limits**: Monitor usage quotas with your provider
4. **Service Status**: Check the provider's own status page

#### Poor Response Quality
1. **Context Management**: Provide clear, specific queries
2. **Model Selection**: Use an appropriately capable model for the task
3. **Parameter Tuning**: Adjust temperature and context length
4. **Prompt Engineering**: Refine query structure

#### RAG / Knowledge Base Issues
1. **No relevant sources found**: Confirm the document is indexed in the Wisdom Center (✓ Indexed badge) — unindexed catalog entries are not searchable
2. **Milvus unavailable**: RAG silently falls back to in-database chunk search; check the Electron main process logs for `[MilvusService]` warnings if retrieval quality drops
3. **Web search fallback not triggering**: Confirm `WEB_SEARCH_ENABLED=true` and a valid `BRAVE_SEARCH_API_KEY` are set

#### Performance Issues
1. **Model Optimization**: Choose faster/smaller models for simple tasks
2. **Batch Processing**: Group similar queries
3. **Local Processing**: Use Ollama for privacy and to avoid network latency

### Debugging Tools

#### AI Response Inspector
- View raw API responses and timing in the Electron main process console (`NODE_ENV=development`)
- Check token usage where the provider reports it

#### Getting Help
If a problem persists after working through this guide, search or open an issue on [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues), or start a thread in [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions).

## 📚 Best Practices

### 1. Query Design
- Be specific about requirements and constraints
- Include relevant context (units, standards, location)
- Ask for step-by-step explanations
- Request multiple solution alternatives

### 2. Model Selection
- **Quick calculations**: a fast/small model from any provider (e.g. GPT-3.5 Turbo class, Claude Haiku class)
- **Complex analysis**: a larger reasoning-focused model (e.g. GPT-4 class, Claude Sonnet/Opus class)
- **Visual analysis**: a multimodal Gemini model
- **Privacy-sensitive**: Ollama local models

### 3. Cost Optimization
- Use shorter context for simple queries
- Reuse/cache frequently requested calculations where possible
- Batch similar queries together
- Prefer Ollama for high-volume, low-stakes queries

### 4. Quality Assurance
- Always verify AI calculations independently
- Cross-reference with standards and regulations in the Wisdom Center
- Review suggestions with experienced engineers
- Maintain professional judgment in decision-making

---

**Next Steps**: Explore [WNTR Integration](WNTR-Integration.md) to combine AI insights with advanced hydraulic modeling.
