# Antigravity Configuration & Installation Locations Guide

This document summarizes installation methods, configuration paths, Google Cloud authentication settings, telemetry controls, and caching locations across the enterprise-supported Google Antigravity clients: **Antigravity Desktop App**, **[Antigravity IDE Extensions](https://antigravity.google/docs/ide/extensions)**, and **Antigravity CLI (`agy`)**.

> **Important for Google SecOps deployments**: Only the Antigravity Desktop App, Antigravity IDE Extensions (VS Code, Visual Studio, JetBrains IDEs, Zed, and Xcode), and Antigravity CLI (`agy`) support Google Cloud enterprise authentication ([AI developer tools overview](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview#tools-for-developers)). The standalone Antigravity IDE (VS Code fork) is consumer-only and must not be used with production security telemetry.

---

## Quick Reference: Path Comparison

| Resource / Scope | Antigravity Desktop App | Antigravity IDE Extensions | Antigravity CLI (`agy`) |
| :--- | :--- | :--- | :--- |
| **Installation** | Desktop installer (`https://antigravity.google/download`) | IDE Marketplace (`https://antigravity.google/docs/ide/extensions`) | `curl -fsSL https://antigravity.google/cli/install.sh \| bash` |
| **Client Settings** | In-App **Settings** Panel | Extension **Antigravity Settings** Panel | `~/.gemini/antigravity-cli/settings.json` (`/config` or `/settings`) |
| **Google Cloud / ADC Auth** | **Use Business Account**, `AGY_ADC_AUTH="true"`, or `~/.gemini/config/config.json` (`enableAdc`) | **Use Business Account**, `AGY_ADC_AUTH="true"`, or `~/.gemini/config/config.json` (`enableAdc`) | **Use a Google Cloud project** (`gcp.project`, `gcp.location`) or `AGY_ADC_AUTH="true"` |
| **Telemetry Toggle** | **Settings > Account > General > Enable Telemetry** | **Settings > Account > General > Enable Telemetry** | `/config` (`/settings`) > **Enable Telemetry** (`agy acp --disable-telemetry` for ACP) |
| **Global MCP Config** | `~/.gemini/config/mcp_config.json` | `~/.gemini/config/mcp_config.json` | `~/.gemini/config/mcp_config.json` |
| **Global Skills** | `~/.gemini/config/skills/` | `~/.gemini/config/skills/` | `~/.gemini/config/skills/` |
| **Global Plugins** | `~/.gemini/config/plugins/` | `~/.gemini/config/plugins/` | `~/.gemini/config/plugins/` |
| **Global Rules** | `~/.gemini/config/rules/*.md`, `GEMINI.md` | `~/.gemini/config/rules/*.md`, `GEMINI.md` | `~/.gemini/config/rules/*.md`, `GEMINI.md` |
| **Project Customizations Root** | `<workspace-root>/.agents/` | `<workspace-root>/.agents/` | `<workspace-root>/.agents/` |
| **Project MCP Config** | `<workspace-root>/.agents/mcp_config.json` | `<workspace-root>/.agents/mcp_config.json` | `<workspace-root>/.agents/mcp_config.json` |
| **Project Skills** | `<workspace-root>/.agents/skills/` | `<workspace-root>/.agents/skills/` | `<workspace-root>/.agents/skills/` |
| **Project Plugins** | `<workspace-root>/.agents/plugins/` | `<workspace-root>/.agents/plugins/` | `<workspace-root>/.agents/plugins/` |
| **Project Rules** | `GEMINI.md`, `AGENTS.md`, `.agents/rules/` | `GEMINI.md`, `AGENTS.md`, `.agents/rules/` | `GEMINI.md`, `AGENTS.md`, `.agents/rules/` |
| **App State / Artifacts** | `~/.gemini/antigravity/` | `~/.gemini/antigravity/` (or `~/.gemini/bin/agy`) | `~/.gemini/antigravity-cli/` |
| **MCP Tool Cache** | `~/.gemini/antigravity/mcp/` | `~/.gemini/antigravity/mcp/` | `~/.gemini/antigravity-cli/mcp/` |

---

## 1. Antigravity Desktop Application

Antigravity Desktop App is the standalone desktop command center designed for autonomous agent orchestration, parallel subagents, and background missions.

### Installation
* Downloaded and installed as a standalone desktop application via [antigravity.google/download](https://antigravity.google/download).
* OS-specific application data directories:
  * **Linux:** `~/.config/Antigravity/` and `~/.local/share/Antigravity/`
  * **macOS:** `~/Library/Application Support/Antigravity/`
  * **Windows:** `%APPDATA%\Antigravity\` and `%LOCALAPPDATA%\Antigravity\`

### Global Configurations
* **Base Global Directory:** `~/.gemini/`
* **User & ADC Config:** `~/.gemini/config/config.json` (`%USERPROFILE%\.gemini\config\config.json` on Windows; set `{"userSettings": {"enableAdc": true}}` to authenticate via Google Cloud Application Default Credentials (ADC))
* **Model Context Protocol (MCP) Server Definitions:** `~/.gemini/config/mcp_config.json`
* **Global Customizations & Skills:** `~/.gemini/config/skills/<skill_name>/SKILL.md`
* **Global Plugins:** `~/.gemini/config/plugins/<plugin_name>/`
* **Internal Application State & Artifacts:** `~/.gemini/antigravity/` (stores session transcripts, artifacts, knowledge bases)
* **MCP Server Schema Cache:** `~/.gemini/antigravity/mcp/<server_name>/` *(Note: If an MCP server is uninstalled, delete its cache here to prevent stale tool listings).*

### Project / Workspace Configurations
* **Workspace Customizations Directory:** `<project-root>/.agents/`
* **Workspace MCP Servers:** `<project-root>/.agents/mcp_config.json`
* **Workspace Skills:** `<project-root>/.agents/skills/<skill_name>/SKILL.md`
* **Workspace Rules:** `<project-root>/GEMINI.md`, `<project-root>/AGENTS.md`, `<project-root>/.agents/rules/*.md`

### Management, Google Cloud Auth & Telemetry
* Configure MCP servers via the GUI **Settings** panel or the **Agent Panel** (`...` > **Manage MCP Servers** > **View raw config**).
* Sign in with a corporate Google Cloud account via **Use Business Account > Continue with Google Cloud** (or launch with `AGY_ADC_AUTH="true"` / `enableAdc: true`).
* Verify or toggle client telemetry under **Settings > Account > General > Enable Telemetry** (automatically locked off for Business and ADC accounts; see [Data Collection Settings](https://antigravity.google/docs/settings#data-collection-settings)).

---

## 2. Antigravity IDE Extensions (and Consumer-Only Standalone IDE)

[Antigravity IDE Extensions](https://antigravity.google/docs/ide/extensions) bring autonomous agent capabilities and enterprise Google Cloud governance into Visual Studio Code, Visual Studio, JetBrains IDEs, Zed, and Xcode.

### Installation
* Install from your editor's extension marketplace (see [Antigravity IDE Extensions](https://antigravity.google/docs/ide/extensions)).
* In restricted or regulated environments where auto-download is blocked, copy the `agy` binary to `~/.gemini/bin/agy` on macOS/Linux or `%USERPROFILE%\.gemini\bin\agy.exe` on Windows (see [regulated environment deployment](https://cloud.google.com/docs/security/compliance/deploy-antigravity-us-public-sector#configure-ide-extensions)).

### Global Configurations
* **Base Global Directory:** `~/.gemini/`
* **User & ADC Config:** `~/.gemini/config/config.json` (`%USERPROFILE%\.gemini\config\config.json` on Windows; supports `{"userSettings": {"enableAdc": true}}`, reading quota project and optional `"location"` from `~/.config/gcloud/application_default_credentials.json`)
* **Global MCP Servers:** `~/.gemini/config/mcp_config.json`
* **Global Skills:** `~/.gemini/config/skills/`
* **Global Plugins:** `~/.gemini/config/plugins/`

### Project / Workspace Configurations
* **Project Customizations Directory:** `<project-root>/.agents/`
* **Project MCP Servers:** `<project-root>/.agents/mcp_config.json`
* **Project Skills:** `<project-root>/.agents/skills/`
* **Project Rules:** `GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md`

### Management, Google Cloud Auth & Telemetry
* Open the **Antigravity** panel and **Antigravity Settings** inside your IDE to sign in via **Use Business Account** (or verify ADC project binding) and confirm **Settings > Account > General > Enable Telemetry** is off.
* *(Standalone Antigravity IDE note: The separate standalone Antigravity IDE stores state under `~/.gemini/antigravity-ide/`, but it is a consumer-only application and does not support Google Cloud enterprise authentication.)*

---

## 3. Antigravity CLI (`agy`)

The Antigravity CLI is a fast, terminal-based Go application that replaces the legacy Gemini CLI for headless execution, automated evaluations, and terminal-first workflows.

### Installation
```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

### Global Configurations
* **CLI Preferences & Settings:** `~/.gemini/antigravity-cli/settings.json` stores CLI preferences such as theme, default models, and sandbox flags. Signing in via **Use a Google Cloud project** also records `gcp.project` and `gcp.location` here. External `agy` builds ignore `"enableTelemetry"` in `settings.json`, so configure telemetry interactively instead.
* **Global MCP Server Configuration:** `~/.gemini/config/mcp_config.json` *(Dedicated MCP config file separated from `settings.json`).*
* **Global Skills:** `~/.gemini/config/skills/`
* **Global Plugins:** `~/.gemini/config/plugins/`
* **CLI MCP Cache:** `~/.gemini/antigravity-cli/mcp/`

### Project / Workspace Configurations
* **Workspace Customizations Directory:** `<project-root>/.agents/`
* **Workspace MCP Servers:** `<project-root>/.agents/mcp_config.json`
* **Workspace Skills:** `<project-root>/.agents/skills/`
* **Workspace Plugins:** `<project-root>/.agents/plugins/`
* **Workspace Rules:** `GEMINI.md`, `AGENTS.md`, `.agents/rules/*.md`

### Managing, Authenticating & Migrating
* **Google Cloud Authentication:** Run `/logout` if signed into a personal account, and select **Use a Google Cloud project > Continue with Google Cloud**. Alternatively, set `AGY_ADC_AUTH="true"` and optional `GOOGLE_CLOUD_LOCATION` (`us`, `eu`, or `global` by default) to authenticate via ADC (see [Antigravity Enterprise guide](https://antigravity.google/docs/enterprise)). Avoid consumer `GEMINI_API_KEY` authentication for security telemetry.
* **Interactive Settings & Telemetry:** Run `/config`, `/settings`, or `/plugin` within an interactive session to configure plugin variables. In the same menu, confirm **Enable Telemetry** is `off` (automatically locked off under Google Cloud or ADC authentication). For Agent Client Protocol (ACP) sessions, pass `agy acp --disable-telemetry`.
* **CLI Flags:** Override settings per invocation (e.g., `agy --sandbox`, `agy --model <name>`).
* **Legacy Gemini Extension Migration:** Run `agy plugin import gemini` to automatically scan `~/.gemini/extensions/` and migrate them to `~/.gemini/config/plugins/`.
* **Plugin Commands:**
  * `agy plugin validate <dir> --strict`
  * `agy plugin list`
  * `agy plugin install <source>`
  * `agy plugin enable <name>` / `agy plugin disable <name>`

---

## Antigravity Plugin Directory Structure

For packages intended as Antigravity Plugins, every skill directory name must match the `name` field in its `SKILL.md` frontmatter, and plugin-scoped always-on rules reside in `rules/AGENTS.md`:

```text
google-secops-plugin/
├── plugin.json                 # Antigravity plugin manifest (no agent-plugins.org $schema when using MCP variables)
├── mcp_config.json             # Managed remote MCP server definition with interactive variables
├── assets/
│   └── logo.svg                # Square vector plugin icon
├── rules/                      # Plugin-scoped rules
│   └── AGENTS.md               # Plain Markdown always-on operational rules
├── skills/                     # Plugin skills (folder name matches SKILL.md name)
│   ├── secops-cases/SKILL.md
│   ├── secops-detection-engineering/SKILL.md
│   ├── secops-hunt/SKILL.md
│   ├── secops-investigate/SKILL.md
│   └── secops-triage/SKILL.md
├── README.md
└── TOOL_MAPPING.md
```
