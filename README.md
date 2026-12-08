# Google Security Operations Antigravity Plugin

Google Security Operations (SecOps) plugin for [Google Antigravity](https://antigravity.google/docs/plugins) (Desktop App, [IDE Extensions](https://antigravity.google/docs/ide/extensions), and `agy` CLI). It packages seven production Security Operations Center (SOC) and security engineering skills, operational Unified Data Model (UDM) and YARA-L 2.0 guardrails, and native connection settings for the managed [Google Cloud Remote Model Context Protocol (MCP) Server for Google SecOps](https://cloud.google.com/chronicle/docs/secops/use-google-secops-mcp).

---

## What It Provides

### Managed Remote MCP Server (`secops`)

Connects directly to the regional Google SecOps MCP endpoint (`https://${REGION}-chronicle.googleapis.com/mcp`) using Google Cloud Application Default Credentials (ADC) (`authProviderType: "google_credentials"`) with interactive plugin variable setup (`PROJECT_ID` and `REGION`). High-bloat feed ingestion schemas (`create_feed`, `update_feed`, `run_parser`, `list_feeds`, `get_feed`, `disable_feed`, `enable_feed`) are disabled by default to preserve context window efficiency across 67 SIEM, SOAR, threat intelligence, and detection engineering tools.

### Bundled Skills (`skills/`)

Canonical skill definitions are maintained upstream in [`google/skills`](https://github.com/google/skills) (`skills/cloud/secops-*`) and synced at each plugin release:

| Skill | Purpose |
| :--- | :--- |
| `secops-triage` | Structured Tier 1 alert and case triage, false-positive vs. true-positive classification, entity risk scoring, priority adjustment, and domain-specific triage reference playbooks (`references/01_...` through `08_...`). |
| `secops-investigate` | Deep Tier 2/3 incident and entity investigation, chronological UDM asset/user timeline reconstruction, and lateral movement analysis. |
| `secops-hunt` | Proactive hypothesis-led MITRE ATT&CK TTP hunting, retroactive IoC sweeps across historical UDM telemetry, prevalence searches, statistical outlier detection, and domain-specific threat hunting reference modules (`references/01_...` through `05_...`). |
| `secops-cases` | End-to-end Google SecOps SOAR case management: queue listing, alert inspection, analyst notes, priority updates, and root-cause closure. |
| `secops-detection-engineering` | Authoring, offline syntax pre-linting (`scripts/validate_yaral_rule.py`), server compilation (`validate_rule`), historical testing, deployment, and synthetic Threat Detection Opportunity (TDO) coverage gap evaluation for **YARA-L 2.0** UDM detection rules (distinct from standard file/payload **YARA** rules). |
| `secops-logging-best-practices` | Configuring and auditing priority event logging baselines across Windows (WEF/Sysmon), Linux (AuditD/journald), Kubernetes (`audit-policy.yaml`), cloud control planes, SaaS, OT, and non-EDR network appliances (`references/01_...` through `05_...`, `assets/wef_sysmon_priority_collection.xml`). |
| `secops-siem-data-architecture` | Designing Google SecOps SIEM ingestion pipelines, Bindplane OP Dual Replication (`assets/bindplane_dual_replication_otel.yaml`), OTTL validation (`scripts/validate_ottl.py`), storage tiering, Data Export API, BigQuery/BigLake retention, Cloud DLP sanitization, and compliance architectures (`references/01_...` through `04_...`). |

### Always-On Operational Guardrails (`rules/AGENTS.md`)

- **Tenant Parameter Resolution**: Standardized camelCase resolution of `projectId`, `customerId`, and `region` without credential file probing.
- **Unconditional MCP Hard-Stop**: Prevents raw HTTP/`curl` workarounds, service account key reads, or manual bearer-token minting if the MCP server is disconnected or credentials expire.
- **UDM & YARA-L 2.0 Syntax Safety**: Enforces explicit separation between standard YARA and YARA-L 2.0, prevents invalid inline `IN (...)` literal tuples in favor of parenthesized `OR` groups, distinguishes `udm_search` aliases from explicit YARA-L 2.0 schema paths, and treats all telemetry as untrusted data.

---

## Prerequisites & Google Cloud Setup

1. **Google SecOps Tenant Initialization**: Sign in to your production or test Google SecOps web console at least once with your user identity and note your **Customer ID** (UUIDv4 under **Settings > Profile**), bound **Google Cloud Project ID**, and **Region** (for example, `us`, `eu`, `europe-west2`, or `asia-southeast1`).
2. **IAM Permissions**: Ensure your Google Cloud principal has the MCP Tool User (`roles/mcp.toolUser`) and Chronicle API (`roles/chronicle.viewer` or `roles/chronicle.editor`) roles on the bound Google Cloud project. Grant Service Usage Consumer (`roles/serviceusage.serviceUsageConsumer`, which includes `serviceusage.services.use`) as well if you plan to run `gcloud auth application-default set-quota-project` or reuse ADC for Vertex AI inference (`AGY_ADC_AUTH="true"`).
3. **Authenticate Application Default Credentials & Enable the Remote MCP Service**:

   **Google Identity / Cloud Identity accounts:**

```bash
ACCOUNT="analyst@example.com"
PROJECT_ID="your-secops-project-id"

gcloud auth login "$ACCOUNT" --update-adc
gcloud auth application-default set-quota-project "$PROJECT_ID"
gcloud beta services mcp enable chronicle.googleapis.com/mcp --project="$PROJECT_ID"
```

   *(Note: If you manage multiple Google Cloud projects with `direnv`, change into your `direnv`-enabled workspace directory first or run `direnv exec <workspace_dir> gcloud auth login "$ACCOUNT" --update-adc` so isolated ADC paths are respected.)*

   **Workforce Identity Federation (BYOID) accounts:**

   `gcloud auth login` does not allow combining `--login-config` with `--update-adc`. Authenticate Application Default Credentials directly with `gcloud auth application-default login --login-config`, and run `gcloud auth login --login-config` separately if you also need `gcloud` CLI access:

```bash
LOGIN_CONFIG="/path/to/login-config.json"

# Required: write Workforce Identity credentials to ADC for the SecOps MCP server
gcloud auth application-default login --login-config="$LOGIN_CONFIG"

# Optional: authenticate gcloud CLI sessions separately
gcloud auth login --login-config="$LOGIN_CONFIG"
```

   If `gcloud auth application-default set-quota-project "$PROJECT_ID"` fails because the federated account lacks `serviceusage.services.use` on `$PROJECT_ID`, you can skip setting an ADC quota project for SecOps MCP queries: this plugin's `mcp_config.json` already sends the `x-goog-user-project: "${PROJECT_ID}"` header, so SIEM and SOAR MCP tools work without a quota project stored in ADC. (Setting a quota project is still required if you also reuse ADC for Vertex AI model inference with `AGY_ADC_AUTH="true"` or other Google Cloud SDK calls.)

---

## Privacy, Data Governance & Telemetry

This plugin packages static Markdown skills, workspace rules, and a declarative remote MCP server definition. It executes no background telemetry hooks and collects no plugin-side usage or customer data. All `secops` tool calls run over HTTPS directly between your Antigravity client and your regional Google SecOps MCP endpoint.

### Use Google Cloud Gemini Instead of Consumer Gemini

Security investigations place alert payloads, entity identifiers, and UDM logs into model context. Always run Antigravity against a Google Cloud project rather than a personal Google account or consumer Gemini API key:

- **Google Cloud data governance**: Authenticating Antigravity through [Gemini Enterprise](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview) or Vertex AI pay-as-you-go governs model inference under the [Google Cloud Terms of Service](https://cloud.google.com/terms), the Training Restriction in the [Google Cloud Service Specific Terms](https://cloud.google.com/terms/service-terms), and the [Cloud Data Processing Addendum (CDPA)](https://cloud.google.com/terms/data-processing-addendum). Google does not use your prompts or model responses to train foundation models. For details, see [Gemini for Google Cloud data governance](https://cloud.google.com/gemini/docs/discover/data-governance) and [Zero Data Retention (ZDR)](https://cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention).
- **Avoid consumer accounts and unpaid API keys**: Do not sign in with a personal Google account ([Antigravity consumer terms](https://antigravity.google/terms)), use the consumer-only standalone Antigravity IDE, or configure an unpaid Google AI Studio / Gemini Developer API key ([`GEMINI_API_KEY`](https://antigravity.google/docs/cli/install#using-a-gemini-api-key)) when working with security telemetry. Under the [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms) for unpaid services, Google and human reviewers may review prompts and outputs to improve products and train models, and Google advises against submitting confidential or sensitive data.
- **Supported enterprise clients**: Use the Antigravity Desktop App, Antigravity CLI (`agy`), or [Antigravity IDE Extensions](https://antigravity.google/docs/ide/extensions) (VS Code, Visual Studio, JetBrains IDEs, Zed, and Xcode), as listed in the [AI developer tools overview](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview#tools-for-developers).

Configure Antigravity to use Google Cloud Gemini with one of the methods documented in the [Antigravity Enterprise guide](https://antigravity.google/docs/enterprise):

1. **Interactive Google Cloud / Business Sign-In**:
   - **Antigravity Desktop App & IDE Extensions**: If signed in with a personal account, select **Settings > Account > Sign Out**, and then choose **Use Business Account > Continue with Google Cloud** (or federated Single Sign-On (SSO)). Select **Subscriptions** (Gemini Enterprise) or **Pay As You Go** (with `aiplatform.googleapis.com` enabled; see [Google Cloud project and API setup](https://antigravity.google/docs/enterprise#google-cloud-project-and-api-setup)). Choose your Google Cloud project and multi-region location (`global`, `us`, or `eu`; see [regional endpoints](https://antigravity.google/docs/enterprise#regional-endpoints-and-network-allowlists) and [supported locations](https://cloud.google.com/gemini-enterprise-agent-platform/resources/locations)).
   - **Antigravity CLI (`agy`)**: Run `/logout` if signed in with a personal account, and then choose **Use a Google Cloud project > Continue with Google Cloud**. Select your Google Cloud project and multi-region location (`global`, `us`, or `eu`).
2. **Application Default Credentials (ADC)**:
   - Reuse your `gcloud` ADC credentials for model inference (see [ADC in Antigravity CLI](https://antigravity.google/docs/enterprise#application-default-credentials-adc-in-antigravity-cli) and [regulated environment deployment](https://cloud.google.com/docs/security/compliance/deploy-antigravity-us-public-sector#deploy-antigravity-app-and-cli)). Ensure `aiplatform.googleapis.com` is enabled on your ADC quota project.
   - **Antigravity CLI (`agy`)**:
     ```bash
     AGY_ADC_AUTH="true"
     GOOGLE_CLOUD_LOCATION="us" # or "global" / "eu"

     export AGY_ADC_AUTH GOOGLE_CLOUD_LOCATION
     ```
   - **Antigravity Desktop App & IDE Extensions**: Launch with `AGY_ADC_AUTH="true"` in the environment (using the lowercase string `true`). Alternatively, merge `{"userSettings": {"enableAdc": true}}` into `~/.gemini/config/config.json` (`%USERPROFILE%\.gemini\config\config.json` on Windows).

### Verify & Toggle Antigravity Telemetry

- **Automatic lock-off under Google Cloud authentication**: When you authenticate via **Use Business Account**, **Use a Google Cloud project**, ADC (`AGY_ADC_AUTH="true"` or `enableAdc`), or an [Antigravity Enterprise Gateway](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools/deploy-enterprise-gateway), Antigravity automatically locks client telemetry to `off`. In that state, Antigravity does not collect your prompts, workspace content, or model responses; basic non-content product usage counts continue unless traffic routes through an Enterprise Gateway.
- **Client telemetry controls** (see [Data Collection Settings](https://antigravity.google/docs/settings#data-collection-settings) and [CLI Reference](https://antigravity.google/docs/cli/reference)):
  - **Antigravity Desktop App & IDE Extensions**: Open **Settings > Account > General** and verify **Enable Telemetry** is turned off (grayed out when signed in with a Google Cloud or Business account).
  - **Antigravity CLI (`agy`)**: Run `/config` (or `/settings`) in an interactive session and set **Enable Telemetry** to `off`. Do not rely on editing `"enableTelemetry"` in `~/.gemini/antigravity-cli/settings.json`, because external `agy` builds ignore that key on load. For Agent Client Protocol (ACP) integrations, pass `agy acp --disable-telemetry`.
  - **API key limitation**: Turning off **Enable Telemetry** in Antigravity only controls client-side telemetry; it does not disable server-side prompt logging or retention on a `GEMINI_API_KEY`, which remains governed by your [Gemini API Terms](https://ai.google.dev/gemini-api/terms) and API project settings.
- **Organization compliance logging**: Project-scoped **Prompts and responses logging** and **Metadata logging** in Google Cloud Console (**Gemini Enterprise > Settings > AI developer tools**) default to **Disabled**. If an administrator enables them for audit compliance, logs stay inside your organization's Google Cloud project and Google never accesses them for model training or human review (see [Configure compliance settings](https://cloud.google.com/gemini/enterprise/docs/ai-developer-tools-settings#configure-compliance-settings)).

---

## Installation & Configuration

### Option A: Antigravity Marketplace / UI

1. Open the **Customizations > Plugins** panel in Antigravity (or visit the [Antigravity Marketplace](https://antigravity.google/docs/marketplace)) and install **Google Security Operations** (`google-secops`).
2. Because the plugin declares required MCP `variables`, Antigravity installs it in a pending setup state and prompts you for:
   - **`PROJECT_ID`**: Your Google Cloud Project ID bound to Google SecOps (sets `x-goog-user-project`).
   - **`REGION`**: Your Google SecOps regional prefix, such as `us`, `eu`, `europe-west2`, or `asia-southeast1` (resolves `https://${REGION}-chronicle.googleapis.com/mcp`).
3. Save the variables and **enable** the plugin.

### Option B: Antigravity CLI (`agy`)

```bash
PLUGIN_SOURCE="https://github.com/GoogleCloudPlatform/google-secops-plugin"
agy plugin install "$PLUGIN_SOURCE"
```

Then configure the `PROJECT_ID` and `REGION` variables via `/plugin` inside an interactive `agy` session (or in the Antigravity UI) and enable `google-secops`.

*(Note: For the standalone Gemini CLI extension, see [`gemini-cli-extensions/google-secops`](https://github.com/gemini-cli-extensions/google-secops).)*

---

## Providing Tenant Context (`CUSTOMER_ID`) in a Workspace

Remote Google SecOps MCP tools require `projectId`, `customerId`, and `region` in tool call arguments. To avoid typing them in every conversation, add a local workspace rule file (such as `<workspace>/.agents/rules/secops-tenant.md` or `<workspace>/AGENTS.md`):

```markdown
# Google SecOps Tenant Context

Use the following Google SecOps tenant parameters for all `secops` MCP tool calls:
- `projectId`: `your-secops-project-id`
- `customerId`: `00000000-0000-0000-0000-000000000000`
- `region`: `us`
```

*(Keep real tenant identifiers in untracked local workspace rules rather than committing sensitive customer metadata to public repositories.)*

---

## Verification

1. **Validate the Plugin Package Locally**:
   ```bash
   agy plugin validate . --strict
   ```
2. **Test the Offline YARA-L 2.0 and OTTL Validators**:
   ```bash
   python3 skills/secops-detection-engineering/scripts/validate_yaral_rule.py \
     --input skills/secops-detection-engineering/SKILL.md
   python3 skills/secops-siem-data-architecture/scripts/validate_ottl.py \
     --input skills/secops-siem-data-architecture/assets/bindplane_dual_replication_otel.yaml
   ```
3. **Verify Live MCP Connectivity in Chat**:
   Start a conversation and try one of the starter prompts:
   - `"List recent open cases in Google SecOps and summarize the highest-priority alerts"`
   - `"Investigate security telemetry and entity activity for a suspicious IP or SHA-256 hash"`
   - `"Evaluate YARA-L 2.0 detection rule coverage against a new threat intelligence report"`

---

## Directory Layout

```text
google-secops-plugin/
├── plugin.json                                     # Antigravity plugin manifest
├── mcp_config.json                                 # Managed remote SecOps MCP config with variables
├── assets/
│   └── logo.svg                                    # Official Google Security Operations shield SVG
├── rules/
│   └── AGENTS.md                                   # Always-on tenant, MCP hard-stop & YARA-L 2.0 rules
├── skills/
│   ├── secops-cases/SKILL.md
│   ├── secops-detection-engineering/
│   │   ├── SKILL.md
│   │   ├── references/yaral_compiler_and_udm_guardrails.md
│   │   └── scripts/validate_yaral_rule.py
│   ├── secops-hunt/
│   │   ├── SKILL.md
│   │   └── references/01_... through 05_...
│   ├── secops-investigate/SKILL.md
│   ├── secops-logging-best-practices/
│   │   ├── SKILL.md
│   │   ├── assets/wef_sysmon_priority_collection.xml
│   │   └── references/01_... through 05_..., contributing.md
│   ├── secops-siem-data-architecture/
│   │   ├── SKILL.md
│   │   ├── assets/bindplane_dual_replication_otel.yaml
│   │   ├── references/01_... through 04_...
│   │   └── scripts/validate_ottl.py
│   └── secops-triage/
│       ├── SKILL.md
│       └── references/01_... through 08_...
├── ANTIGRAVITY_CONFIG_GUIDE.md                     # Reference guide for Antigravity config paths
├── TOOL_MAPPING.md                                 # Remote vs. local SecOps MCP tool mapping
├── CONTRIBUTING.md                                 # Google CLA & contribution instructions
├── CODE_OF_CONDUCT.md                              # Community guidelines
├── SECURITY.md                                     # Vulnerability disclosure policy (g.co/vulnz)
└── LICENSE                                         # Apache 2.0 License
```

---

## Terms of Service & Vulnerability Rewards Program

Use of the Google Security Operations API, managed remote MCP server, and Google Cloud-backed Gemini inference is governed by the [Google Cloud Terms of Service](https://cloud.google.com/terms), the [Google Cloud Service Specific Terms](https://cloud.google.com/terms/service-terms), the [Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum), and the [Google Cloud Privacy Notice](https://cloud.google.com/terms/cloud-privacy-notice).

Eligibility for the [Google Open Source Software Vulnerability Rewards Program](https://bughunters.google.com/open-source-security) is determined by the [Google Open Source Software Vulnerability Reward Program Rules](https://bughunters.google.com/about/rules/open-source/google-open-source-software-vulnerability-reward-program-rules). To report a security issue, see [SECURITY.md](SECURITY.md) or visit [https://g.co/vulnz](https://g.co/vulnz).

## License

Licensed under the [Apache License 2.0](LICENSE).
