# Quick Start Guide

Welcome to Boorie! This guide will help you get started with the advanced AI desktop client for hydraulic engineers in just a few minutes.

Boorie's homepage is [www.boorie.es](https://www.boorie.es/), and the source code lives at [github.com/Boorie-AI/boorie_cliente](https://github.com/Boorie-AI/boorie_cliente). The current source code is at **v1.4.2**; the latest release with downloadable installers is **v1.4.1**. See the [Installation Guide](Installation-Guide.md) for full details on every install path.

## 🚀 Getting Boorie Running

You can either install a packaged build or run Boorie from source. Pick the path that matches what you need.

### Option A — Install the packaged app (recommended for end users)

Download the v1.4.1 installer for your platform from the [GitHub Releases page](https://github.com/Boorie-AI/boorie_cliente/releases):

| Platform | Architecture | Download |
|----------|-------------|----------|
| 🍎 macOS | ARM64 (M1/M2/M3) | [Boorie-1.4.1-arm64.dmg](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1-arm64.dmg) |
| 🪟 Windows | x64 | [Boorie Setup 1.4.1.exe](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie.Setup.1.4.1.exe) |
| 🐧 Linux | x64 | [Boorie-1.4.1.AppImage](https://github.com/Boorie-AI/boorie_cliente/releases/download/v1.4.1/Boorie-1.4.1.AppImage) |

1. **macOS**: Open the downloaded DMG, drag `Boorie.app` to your Applications folder, then launch it from there.
2. **Windows**: Run `Boorie Setup 1.4.1.exe` and follow the setup wizard, then launch Boorie from the Start Menu.
3. **Linux**: Make the AppImage executable with `chmod +x Boorie-1.4.1.AppImage`, then run `./Boorie-1.4.1.AppImage`.

Since v1.4.1, the Python/WNTR environment is set up automatically on first launch — no terminal required.

### Option B — Run from source (for developers)

If you want the latest code (v1.4.2) or plan to contribute, clone and run the project directly:

1. **Clone the repository**
   ```bash
   git clone https://github.com/Boorie-AI/boorie_cliente.git
   cd boorie_cliente
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the Python/WNTR environment**
   ```bash
   ./setup-python-wntr.sh
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   At minimum, set:
   ```env
   # SQLite database file used by Prisma
   DATABASE_URL="file:./prisma/hydraulic.db"

   # Required for the Network Viewer's geographic mode
   VITE_MAPBOX_ACCESS_TOKEN=your_mapbox_access_token_here
   ```
   Get a Mapbox token from [account.mapbox.com](https://account.mapbox.com/). All other variables in `.env.example` (Clarity analytics, default map center, `PYTHON_PATH`, hardware acceleration) are optional.

5. **Initialize the database**
   ```bash
   npm run db:generate
   npm run db:push
   ```

6. **Start the development environment**
   ```bash
   npm run dev
   ```
   This starts Vite (`http://localhost:3000`) and Electron together. You can also run them separately with `npm run dev:vite` and `npm run dev:electron`, or use `./dev-start.sh` for a full setup with a complete build first.

See [Installation Guide](Installation-Guide.md) and [Configuration](Configuration.md) for the complete list of environment variables and troubleshooting steps.

## 🧭 Initial Setup Wizard

On first launch, Boorie guides you through the setup process:

1. **Welcome Screen**: Introduction to Boorie's features
2. **Language Selection**: Choose your preferred language (EN/ES/CA)
3. **AI Provider Setup**: Configure your AI providers (optional)
4. **WNTR Configuration**: Set up the Python environment for hydraulic analysis (automatic in packaged builds from v1.4.1 onward)
5. **Analytics Consent**: Choose your privacy preferences

## 🤖 Configure AI Providers

### Quick Setup
1. Click **Settings** in the top-right corner
2. Navigate to the **AI Providers** tab
3. Choose your preferred provider:

#### OpenAI (Recommended for beginners)
```
API Key: sk-your-openai-api-key
Model: gpt-4o
```

#### Anthropic Claude (Best for technical writing)
```
API Key: sk-ant-your-anthropic-key
Model: claude-3-5-sonnet-20241022
```

#### Google Gemini (Good for multimodal analysis)
```
API Key: your-google-api-key
Model: gemini-1.5-pro
```

#### OpenRouter (Access to multiple models)
```
API Key: sk-or-your-openrouter-key
Model: anthropic/claude-3-5-sonnet-20241022
```

#### Ollama (Local AI, privacy-focused)
```
URL: http://localhost:11434
Model: llama2 (or any local model)
```

### Test AI Connection
1. Click **Test Connection** next to your configured provider
2. You should see a green checkmark ✅ if successful
3. If it fails, verify your API key and network connection

## 🌊 Your First Hydraulic Project

### 1. Create a New Project
1. Click **New Project** on the main dashboard
2. Fill in project details:
   - **Name**: My First Water Network
   - **Type**: Water Distribution System
   - **Location**: Your city/region
   - **Description**: Learning Boorie basics

3. Click **Create Project**

### 2. Import a Sample Network
If you're running Boorie from a source checkout, the repository's `test-files/` directory includes sample EPANET files for learning, such as `simple-network.inp` and `mexico-city-network.inp`. These files are part of the git repository (browse them at [boorie_cliente/tree/main/test-files](https://github.com/Boorie-AI/boorie_cliente/tree/main/test-files)) and are **not** bundled inside the packaged installers — if you installed a DMG/EXE/AppImage build, download a sample `.inp` file from that link first, or use one of your own EPANET network files.

1. Click **Import Network** in your project
2. Navigate to your sample `.inp` file (either from `test-files/` in a source checkout, or one you downloaded/created yourself)
3. Select the file and click **Open**

### 3. Visualize the Network
After importing:
1. The network will appear in the **Network Viewer**
2. Use the mouse to:
   - **Pan**: Click and drag
   - **Zoom**: Mouse wheel or pinch gesture
   - **Select**: Click on nodes or pipes
3. Try different view modes:
   - **Topology View**: Schematic layout
   - **Geographic View**: Map-based (requires coordinate data and a valid `VITE_MAPBOX_ACCESS_TOKEN`)

## 🧮 Run Your First Analysis

### 1. Basic Hydraulic Simulation
1. Click **Analysis** → **Hydraulic Simulation**
2. Configure simulation settings:
   - **Duration**: 24 hours (default)
   - **Time Step**: 1 hour
   - **Solver**: EPANET (default, via WNTR)
3. Click **Run Simulation**

### 2. View Results
After the simulation completes:
1. The **Results Panel** opens automatically
2. Explore different result types:
   - **Pressure**: Node pressure values
   - **Flow**: Pipe flow rates
   - **Velocity**: Flow velocities
   - **Head Loss**: Friction losses

### 3. Export Results
1. Click **Export** in the Results panel
2. Choose a format:
   - **JSON**: For further analysis
   - **CSV**: For spreadsheet applications
   - **PDF**: For reports

## 💬 Chat with AI About Your Network

### 1. Open AI Chat
1. Click the **Chat** icon in the left sidebar
2. Select your configured AI provider
3. Start a conversation about your hydraulic project

### 2. Sample Questions to Try
```
Analyze the pressure distribution in this network
```

```
What are the potential issues with pipe P-101?
```

```
Suggest improvements for the pump efficiency
```

```
Generate a summary report for this analysis
```

### 3. Context-Aware Responses
Boorie automatically provides context about:
- Current network data
- Recent simulation results
- Project specifications
- Regional standards (if configured)
- Relevant technical documentation retrieved through the RAG-powered Wisdom Center

## 🔧 Basic Calculations

### 1. Pipe Sizing Calculator
1. Navigate to **Tools** → **Hydraulic Calculator**
2. Select **Pipe Sizing**
3. Enter parameters:
   - **Flow Rate**: 100 L/s
   - **Velocity Limit**: 2.0 m/s
   - **Material**: PVC
4. Click **Calculate**
5. Review the recommended pipe diameter (Darcy-Weisbach / Hazen-Williams)

### 2. Pump Selection
1. Select the **Pump Selection** calculator
2. Enter system requirements:
   - **Flow Rate**: 150 L/s
   - **Head**: 50 m
   - **Efficiency**: 80%
3. View the pump curve and power requirements

### 3. Tank Sizing
1. Choose the **Tank Volume** calculator
2. Specify demand patterns and storage requirements
3. Get optimized tank dimensions

See [Engineering Calculations](Engineering-Calculations.md) for the full formula reference.

## 📊 Project Management

### 1. Add Documents
1. Go to **Project** → **Documents**
2. Click **Upload Document**
3. Add relevant files:
   - Technical specifications
   - Design drawings
   - Regulatory documents
   - Photos

### 2. Team Collaboration
1. Navigate to **Project** → **Team**
2. Add team members with email addresses
3. Set permissions:
   - **Viewer**: Read-only access
   - **Editor**: Can modify the project
   - **Admin**: Full project control

### 3. Version Control
1. All changes are automatically tracked
2. View project history in **Project** → **History**
3. Restore previous versions if needed

See [Project Management](Project-Management.md) for more on team workflows and document handling.

## 🌍 Customization

### 1. Language Settings
1. Go to **Settings** → **General**
2. Select your preferred language:
   - **English**: International standards
   - **Español**: Latin American standards
   - **Català**: European standards

### 2. Regional Standards
1. Navigate to **Settings** → **Standards**
2. Choose your region:
   - **Mexico**: NOM standards
   - **Colombia**: Technical regulations
   - **Spain**: UNE standards
   - **International**: ISO standards

See [Regional Standards](Regional-Standards.md) for details on compliance checking.

### 3. Theme and Display
1. **Settings** → **Appearance**
2. Choose a theme:
   - **Light**: Default professional theme
   - **Dark**: Reduced eye strain
   - **Auto**: Follows system preference

## 🔍 Troubleshooting Quick Fixes

### Common Issues

#### AI Provider Not Responding
1. Check your internet connection
2. Verify the API key is correct
3. Check the provider's service status
4. Try a different provider

#### WNTR Analysis Fails
1. Verify the Python environment: `./check-python-wntr.js` (source checkouts) or check **Settings** → **WNTR** in the packaged app
2. Check the network file format
3. Look for invalid node/pipe data
4. Try with a sample file first

#### Network Not Displaying
1. Check the file format (must be `.inp`)
2. Verify coordinate data exists for geographic view
3. Try zooming out (the network might be very small/large)
4. Check for import errors in the console

#### Performance Issues
1. Close unnecessary applications
2. Check available RAM (4GB minimum recommended)
3. Reduce network size for testing
4. Disable unnecessary features temporarily

For more detail, see the full [Troubleshooting](Troubleshooting.md) guide.

### Getting Help
- 📚 Full documentation: see [Home](Home.md)
- 🐛 Report issues: [GitHub Issues](https://github.com/Boorie-AI/boorie_cliente/issues)
- 💬 Ask questions: [GitHub Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)

## 🎯 Next Steps

### Explore Advanced Features
1. **[WNTR Integration](WNTR-Integration.md)**: Deep dive into water network analysis
2. **[AI Integration](AI-Integration.md)**: Advanced AI workflows
3. **[Project Management](Project-Management.md)**: Complex project handling

### Learn Hydraulic Engineering with Boorie
1. **[Engineering Calculations](Engineering-Calculations.md)**: Formula reference
2. **[Regional Standards](Regional-Standards.md)**: Compliance guidelines
3. **[Architecture Overview](Architecture-Overview.md)**: How Boorie is built under the hood

### Join the Community
1. **Contributing**: Fork the repository, create a feature branch, and open a pull request against [github.com/Boorie-AI/boorie_cliente](https://github.com/Boorie-AI/boorie_cliente)
2. **[Discussions](https://github.com/Boorie-AI/boorie_cliente/discussions)**: Ask questions and share feedback
3. **[Issues](https://github.com/Boorie-AI/boorie_cliente/issues)**: Report bugs or request features

---

**Congratulations!** 🎉 You've completed the quick start guide. You're now ready to use Boorie for professional hydraulic engineering projects.

**Estimated completion time**: 15-30 minutes

**What you've learned**:
- ✅ Basic Boorie navigation
- ✅ AI provider configuration
- ✅ Project creation and management
- ✅ Network import and visualization
- ✅ Hydraulic simulation basics
- ✅ AI-powered analysis
- ✅ Basic troubleshooting

Boorie is licensed under the MIT License.
