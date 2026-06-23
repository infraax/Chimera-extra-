# Multi-Model Connector Orchestration Geodesic
### A Buildable Architecture for Four-Model AI Mesh — NL Operator Stack, May 2026

***

## TL;DR — Recommended Architecture in 5 Bullets

1. **Claude is the orchestrator, not a peer.** Claude Max with MCP is the only model with a mature, programmatic connector runtime (353 live directory connectors as of April 2026). Route all orchestration logic — task decomposition, context assembly, synthesis — through Claude Code running on the Mac M3.[^1]
2. **LiteLLM proxy on the Raspberry Pi is the model router.** It presents a single OpenAI-compatible API surface, maps capability-tagged requests to the right backend (Perplexity Sonar, xAI Grok, Gemini via Vertex AI EU), enforces rate-limit budgets, and emits OpenTelemetry spans for every call.[^2][^3]
3. **Supabase is the data bus.** A single `orchestration_runs` table with JSONB columns holds task state, per-model outputs, and routing decisions. Claude reads and writes via the official Supabase MCP server (OAuth, no PAT required). Other models write via LiteLLM callback hooks.[^4]
4. **Each model owns exactly one connector domain.** Perplexity → web/document research (Sonar API), Grok → X/social signal, Gemini → long-context document analysis (≥128K tokens), Claude → code, Workspace, synthesis. Duplicate connectors (Notion, GitHub, Google Drive) are disabled in all models except the canonical owner defined in the routing matrix.
5. **Trust chain is Firebase UID → LiteLLM API key → per-model scoped tokens.** No cookie-authenticated wrappers in the primary path; they are breakglass fallbacks only. GDPR Article 28 DPAs exist with Anthropic (Standard Contractual Clauses) and Google Workspace (EU data residency via Vertex AI).[^5][^6]

***

## 1. Per-Model Connector Inventory (May 2026)

### 1.1 Claude (Anthropic)

Claude's connector ecosystem is the most mature of the four models, built on MCP as a first-class runtime.

| Dimension | Detail |
|---|---|
| **System name** | Anthropic Connectors Directory (MCP) |
| **Directory size** | 353 verified connectors as of April 2026[^1]; directory opened November 2025 |
| **Top categories** | Productivity (88), Financial Services (41), Data (33), Sales & Marketing (29), Code & Dev Tools (27)[^1] |
| **Auth model** | OAuth 2.0 for directory connectors; API key or PAT for custom MCP servers; OAuth via dynamic client registration (no PAT required for Supabase[^4]) |
| **Programmatic path** | stdio MCP (Claude Desktop / Code), streamable-HTTP remote MCP, Claude Code CLI with `claude mcp add` |
| **Rate limits** | Max plan: doubled 5-hour rolling caps as of May 6, 2026; weekly caps +50% through July 13, 2026; peak-hour throttle removed[^7] |
| **Data residency** | Standard Contractual Clauses for EU transfers; Consumer plans: 30-day retention (opted-out), 5-year (opted-in, post-October 2025)[^8][^6] |
| **Exclusive connectors** | Claude Code CLI, Cowork integration, Suggested Connectors in-chat recommendations[^9] |
| **Notable MCP servers** | Supabase (official), Cloudflare (official, 13 servers[^10]), GitHub, Notion, Google Drive, Linear, Tavily, Consensus, Perplexity (via `@perplexity-ai/mcp-server`[^11]) |

**Perplexity-as-MCP for Claude** is production-ready via the official `@perplexity-ai/mcp-server` npm package. Install with:

```bash
claude mcp add perplexity --env PERPLEXITY_API_KEY="your_key" -- npx -y @perplexity-ai/mcp-server
```

This gives Claude direct access to Sonar search, reasoning, and deep research endpoints as MCP tools.[^11]

**Gemini-as-MCP for Claude** is available via `@jacob/gemini-cli-mcp`, which wraps the Gemini CLI with OAuth (Google account, no API key required). Claude can call Gemini as a tool for long-context delegation:[^12]

```json
{
  "mcpServers": {
    "gemini": {
      "command": "npx",
      "args": ["-y", "@jacob/gemini-cli-mcp"],
      "env": {
        "GEMINI_MODEL": "gemini-2.5-pro",
        "GEMINI_THINKING_ENABLED": "true"
      }
    }
  }
}
```

### 1.2 Perplexity (Pro)

Perplexity's connector surface is intentionally narrow and research-focused.[^13]

| Dimension | Detail |
|---|---|
| **System name** | Perplexity Connectors + MCP (remote and local) |
| **First-party connectors** | Google Drive, Dropbox (file connectors for Pro[^14]); GitHub, Notion, Linear, Outlook (Enterprise Pro add-ons[^15]); Crunchbase (API key-linked[^13]) |
| **Custom MCP** | "Bring Your Own Connector" via remote MCP (Streamable HTTP or SSE, HTTPS required) — available as of March 13, 2026 for Pro/Max/Enterprise[^16][^17] |
| **Auth model** | OAuth 2.0 for first-party connectors; API key or OAuth 2.0 for custom remote MCP[^17] |
| **Mac local MCP** | Available via PerplexityXPC helper; supports stdio MCP servers[^18][^19] |
| **Sonar API** | REST API, OpenAI-compatible chat completions format; `sonar`, `sonar-pro`, `sonar-reasoning-pro`, `sonar-deep-research` models |
| **Rate limits (Tier 0)** | `sonar-deep-research`: 5 RPM; `sonar-pro`/`sonar-reasoning-pro`/`sonar`: 50 RPM each; async endpoints: 5 RPM[^20] |
| **Context window** | sonar/sonar-reasoning: 127K; sonar-pro/sonar-deep-research: 128–200K[^21] |
| **Pricing** | Sonar: $1/$1 per 1M tokens; Sonar Pro: $3/$15; Sonar Deep Research: $2/$8[^21] |
| **Data residency** | US-hosted; files stored in AWS S3, encrypted at rest and in transit; not used for model training[^14] |
| **Exclusive capability** | Sonar's citation-grounded web research is not replicated in any other model's native API |

**GDPR note**: Perplexity files are stored in AWS S3 (US). For NL-based GDPR compliance, pass only non-personal query strings to the Sonar API. Do not route user-identifying data through Perplexity unless a DPA is in place.[^14]

### 1.3 Grok (xAI / SuperGrok)

Grok launched its Connectors system on May 6, 2026, adding OAuth-based integrations.[^22]

| Dimension | Detail |
|---|---|
| **System name** | Grok Connectors (built-in + catalog + custom MCP) |
| **Built-in connectors** | Gmail & Google Calendar, Google Drive, OneDrive, Outlook Mail & Calendar, Microsoft Teams, SharePoint, Salesforce[^23] |
| **Catalog connectors** | Box, Canva, Gamma, GitHub, Linear, Notion, S&P Global, Vercel[^23] |
| **Custom MCP** | "Bring Your Own MCP" — add any MCP server URL via grok.com/connectors; server must be publicly reachable (Cloudflare Tunnel or ngrok for homelab)[^23] |
| **Auth model** | OAuth for all built-in and catalog connectors; custom MCP server-defined auth |
| **xAI API** | OpenAI-compatible REST (`https://api.x.ai/v1`); also compatible with Anthropic SDK by changing base URL[^24]; LiteLLM native support (`xai/grok-4`[^3]) |
| **Rate limits** | Tier-based (spend-driven, resets never downgrade); Grok 4 example at lower tiers: 60 RPM, 16K TPM[^25]; higher tiers scale exponentially[^26] |
| **Context windows** | Grok 4: 256K (standard pricing to 128K); Grok 4.1 Fast: 2M tokens[^27] |
| **Data residency** | US-hosted; no EU region option for Grok consumer/API (as of May 2026) |
| **Exclusive capability** | Native X/Twitter integration (real-time posts, DMs, trending, spaces); DeeperSearch cross-references X signal |

**agent-twitter-client-mcp**: For Claude to access X/Grok natively without going through grok.com UI, this MCP server wraps the `agent-twitter-client` package and exposes tweet operations and Grok chat as MCP tools. Auth via cookie string (SSO cookie + optional x-challenge/x-signature). This is the bridging path for X-data into Claude's context.[^28][^29]

### 1.4 Gemini (Pro/Advanced — Google)

Gemini's integration surface spans consumer (Google AI Pro), API (Gemini API), and enterprise (Vertex AI + Workspace).

| Dimension | Detail |
|---|---|
| **System name** | Gemini Extensions (consumer), Gemini CLI Extensions (developer), Vertex AI Gemini (enterprise/GDPR) |
| **Consumer extensions** | Workspace (Gmail, Docs, Drive, Sheets, Calendar, Meet), YouTube, Google Maps, Google Flights, Google Hotels |
| **CLI extensions** | 70+ at launch (October 2025); Atlassian Rovo, Canva, Confluent, Dynatrace, Elastic, Figma, Shopify, Stripe, Snyk, Harness, Postman[^30][^31] |
| **First-party CLI extensions** | Cloud Run, GKE, Firebase, BigQuery, Cloud SQL, Looker, Flutter, Code Review[^30] |
| **Auth model** | Consumer: Google account OAuth; CLI: Google account OAuth (no API key for `@jacob/gemini-cli-mcp`[^12]); Vertex AI: GCP service account / ADC |
| **Custom extension / MCP** | Each extension wraps one or more MCP servers with a "playbook" (contextual instructions)[^32][^30] |
| **Context window** | Gemini 3.1 Pro: 2M tokens (consumer + Vertex AI)[^33] |
| **API pricing** | Gemini 3.1 Pro: $2–$12 per 1M tokens (same as predecessor models[^33]) |
| **Data residency (GDPR)** | Google AI Pro (consumer API): no EU region; **Vertex AI Gemini in `europe-west1`**: full EU residency, GDPR-compliant[^5][^34] |
| **Exclusive capability** | 2M-token context window (longest of any model in the stack); Workspace write-back (draft Gmail, edit Docs) |

**Critical GDPR note**: For NL compliance, Gemini calls must route through **Vertex AI in `europe-west1`**, not the consumer Gemini API. This requires a GCP project. Google Workspace Gemini features do comply with GDPR via Google's DPA.[^35][^5]

***

## 2. Handoff Pattern Ranking

Seven patterns are evaluated against five dimensions (1 = worst, 5 = best):

| Pattern | Reliability | Latency | Maintainability | Security | Viability (May 2026) | Verdict |
|---|---|---|---|---|---|---|
| **Native API chaining** (REST between services via LiteLLM proxy) | 5 | 5 | 4 | 4 | 5 | **Primary path** |
| **Database broker** (Supabase JSONB bus) | 4 | 3 | 5 | 5 | 5 | **State persistence layer** |
| **Custom MCP proxy** (Perplexity-as-MCP, Gemini-as-MCP for Claude) | 4 | 4 | 4 | 4 | 5 | **Tool-call delegation** |
| **Filesystem handoff** (Tailscale-shared storage) | 3 | 2 | 3 | 3 | 4 | **Large artifact pass (docs >1MB)** |
| **Webhook/event bus** (n8n self-hosted) | 3 | 3 | 4 | 3 | 4 | **Async triggers and fan-out** |
| **Browser automation** (Playwright) | 1 | 1 | 1 | 2 | 3 | **Breakglass only** |
| **Cookie-authenticated wrappers** (clewdr, python-gemini-api, grok-api) | 2 | 3 | 1 | 1 | 3 | **Breakglass only** |

**Rationale for ranking:**

- **Native API chaining** via LiteLLM achieves sub-millisecond proxy overhead on a Pi-class device with the sidecar architecture shipped in LiteLLM Q1 2026. LiteLLM natively supports xAI (`xai/grok-4`), Perplexity, Anthropic, and Gemini (Vertex AI), making it the most reliable single-hop routing layer.[^3][^2]
- **Custom MCP proxies** are the cleanest delegation model: Claude calls `perplexity_search()` as a tool and the MCP server handles Sonar API authentication transparently. The `@jacob/gemini-cli-mcp` gives Claude long-context delegation without any API key rotation overhead.[^12][^11]
- **Cookie wrappers** (`python-gemini-api`, `grok-api`) violate provider ToS, break on frontend updates, and constitute unauthorized automation. Cookie sessions expire unpredictably. Use only when the official API is unavailable for a specific feature. The python-gemini-api package is explicitly flagged as reverse-engineered.[^36][^37][^38]

***

## 3. Chain of Trust

### Authentication Flow Map

```
Firebase UID (source of truth)
    │
    ├─► LiteLLM API key (stored in Supabase KV, retrieved by Pi service)
    │       ├─► ANTHROPIC_API_KEY → Claude API (not Max subscription; see below)
    │       ├─► PERPLEXITY_API_KEY → Sonar REST API
    │       ├─► XAI_API_KEY → xAI REST API (OpenAI-compatible)
    │       └─► GCP Service Account → Vertex AI Gemini (europe-west1)
    │
    └─► MCP server tokens (per-connector, scoped)
            ├─► Supabase MCP: OAuth (browser-based, dynamic client reg)
            ├─► Cloudflare MCP: API token (scoped to Workers/KV/D1)
            ├─► GitHub MCP: PAT (repo/issues scope)
            ├─► Perplexity MCP (for Claude): PERPLEXITY_API_KEY env var
            └─► Gemini CLI MCP (for Claude): Google OAuth (auto-login)
```

### Session Lifecycle Details

**Claude Max subscription**: The Claude Max web subscription cannot be exposed as an API directly. Claude Code, however, uses the Anthropic API independently and can be configured to use a `ANTHROPIC_API_KEY` (separate from the Max subscription). For budget-sensitive workloads on the Pi, route through LiteLLM with the API key; use Claude Code on the M3 for interactive orchestration sessions. There is no official sanctioned way to proxy the Max subscription as an API endpoint.[^39]

**Perplexity session**: The Sonar API uses API keys, not session cookies. This is stable and does not require browser automation. The custom MCP connector on Perplexity's platform (for connecting external tools *to* Perplexity) uses OAuth 2.0 or API key. No cookie lifecycle to manage.[^17]

**Grok / xAI API**: Bearer token API key (`XAI_API_KEY`), not session-based. The web UI connectors (Google Workspace, GitHub, Notion) use OAuth flows at grok.com and are separate from the API. For the orchestration mesh, use the API key path exclusively.[^23]

**Gemini Vertex AI**: GCP Application Default Credentials (ADC) via service account JSON. Refresh handled automatically by the Google client libraries. The consumer Gemini API tokens are not region-locked and should be avoided for GDPR-sensitive payloads.[^5]

### GDPR Data Flow Obligations

When one model's output flows into another's context, GDPR Article 28 applies if the output contains personal data. The following controls apply:[^40]

| Data crossing | Risk | Mitigation |
|---|---|---|
| User query → Perplexity Sonar | Low-Medium | Strip PII before dispatch; Sonar does not train on API data[^14] |
| Grok API call with user content | Medium | Grok has no EU data residency option; avoid routing personal data to xAI API; use for public X-signal only |
| Gemini consumer API with user docs | High | **Mandatory**: Route through Vertex AI `europe-west1`[^5]; activate data protection settings in Google Cloud Console |
| Claude API with any user data | Low | Anthropic SCCs cover EU transfers; Consumer plans have opt-out for training (30-day retention default post-October 2025[^8]); API calls not subject to consumer training policy |
| Cross-service context assembly in Supabase | Medium | Supabase EU region (`eu-central-1` Frankfurt) ensures data residency; RLS policies enforce row-level access[^41] |

Key principle: **The orchestration bus (Supabase) must be in the EU region.** This is the single chokepoint where all model outputs converge, and it must satisfy Article 44-49 requirements for cross-border transfers.

***

## 4. Routing Matrix — Connector Ownership Decisions

### Canonical Owner by Connector Category

| Connector Category | Owner | Runner-up | Decision Rationale |
|---|---|---|---|
| **Web research / search** | Perplexity (Sonar Pro) | Grok (DeeperSearch) | Sonar produces citation-grounded results; dedicated search API; Claude's Tavily MCP is backup only |
| **X / Twitter data** | Grok (native) | None viable | Only Grok has authenticated access to full X data, DMs, Spaces, real-time trending; agent-twitter-client-mcp is a workaround with fragility caveats[^28] |
| **Long-context documents (>128K tokens)** | Gemini (Vertex AI, 2M ctx) | Grok 4.1 Fast (2M ctx) | Gemini has EU data residency option; mandatory for GDPR-sensitive docs; use Grok 4.1 Fast for non-personal large docs if cost is a concern[^27] |
| **Google Workspace (Docs, Sheets, Gmail, Drive)** | Gemini (native) | Claude (MCP) | Gemini has write-back into Workspace natively; Claude MCP has read capability but weaker write path; for GDPR-sensitive Workspace data, Gemini through Google's DPA is cleaner |
| **Code repositories (GitHub)** | Claude (MCP) | Grok (Connectors) | Claude Code is the primary coding agent; GitHub MCP server is deeply integrated into Claude Code's workflow[^42] |
| **Notion** | Claude (MCP) | Grok (Connectors), Perplexity (Enterprise) | Claude Directory has Notion; disable Grok Notion connector to avoid duplicate writes; disable Perplexity Notion (Enterprise feature anyway) |
| **Linear** | Claude (MCP) | Grok (Connectors) | Claude MCP Directory has Linear; Grok Connectors also has Linear — **disable Grok Linear connector** |
| **Code execution / sandbox** | Claude (Code sandbox) | Gemini (CLI extensions) | Claude Code has a native sandbox; Gemini CLI has Firebase/Cloud Run integration for deploy |
| **Scientific / academic search** | Perplexity (Sonar) | Claude (Consensus MCP) | Sonar synthesizes from academic sources with citations; Consensus MCP on Claude is an alternative for pure paper search |
| **Financial / market data** | Grok (S&P Global connector) | Perplexity (Sonar for financial news) | Grok has S&P Global as a catalog connector[^23]; Perplexity Sonar for real-time financial news synthesis |
| **Cloudflare infrastructure** | Claude (MCP) | None | Cloudflare's official MCP server (8 sub-servers) connects only to Claude-compatible MCP clients[^43][^10] |
| **Supabase / database** | Claude (MCP) | None | Official Supabase MCP server with OAuth; other models access data via LiteLLM callbacks writing to Supabase, not via MCP[^4] |
| **Firebase** | Claude (via Gemini CLI MCP → Firebase extension) | None | Firebase extension in Gemini CLI; delegated to Gemini CLI MCP from Claude |

### Duplications — What to Disable Where

| Connector | Has in Claude | Has in Grok | Has in Perplexity | Has in Gemini | Canonical | Disable in |
|---|---|---|---|---|---|---|
| Google Drive | ✓ MCP | ✓ Built-in | ✓ Pro | ✓ Native | **Gemini** (write-back) | Claude (read-only redundant), Grok, Perplexity |
| GitHub | ✓ MCP | ✓ Catalog | ✓ Enterprise | ✓ CLI ext | **Claude** (coding primary) | Grok, Perplexity, Gemini |
| Notion | ✓ Directory | ✓ Catalog | ✓ Enterprise | — | **Claude** | Grok |
| Linear | ✓ Directory | ✓ Catalog | ✓ Enterprise | — | **Claude** | Grok |
| Gmail / Calendar | — | ✓ Built-in | — | ✓ Native | **Gemini** | Grok (disable to avoid conflicting writes) |
| OneDrive / SharePoint | — | ✓ Built-in | — | — | **Grok** (only owner) | N/A |
| Web search | ✓ Tavily MCP | ✓ Web search | ✓ Sonar | ✓ Grounding | **Perplexity** | Disable Tavily on Claude (use only for Claude-local fallback), disable Grok web search for research queries |

### Gaps — Single-Model-Only Capabilities

- **X/Twitter real-time data**: Grok only (no other model has authenticated access)
- **2M-token context with EU residency**: Gemini Vertex AI only (Grok 4.1 Fast has 2M but no EU region)
- **Cloudflare infrastructure management**: Claude MCP only
- **Citation-grounded web synthesis API**: Perplexity Sonar only
- **Claude Code agentic coding**: Claude only (no equivalent in other models' APIs)

***

## 5. Reference Architectures Applicable to This Stack

### LiteLLM as Model Router (Primary Recommendation)

LiteLLM proxy supports all four providers natively and has sub-millisecond overhead on modest hardware. Deploy on the Raspberry Pi as a Docker container.[^44][^2][^3]

**LiteLLM config (`litellm_config.yaml`):**

```yaml
model_list:
  # Perplexity — web research
  - model_name: perplexity/sonar-pro
    litellm_params:
      model: perplexity/sonar-pro
      api_key: os.environ/PERPLEXITY_API_KEY

  # xAI Grok — X signal, real-time
  - model_name: xai/grok-4
    litellm_params:
      model: xai/grok-4
      api_key: os.environ/XAI_API_KEY
      api_base: https://api.x.ai/v1

  # Gemini — long-context docs (EU Vertex AI)
  - model_name: gemini/gemini-3.1-pro
    litellm_params:
      model: vertex_ai/gemini-3.1-pro
      vertex_project: os.environ/GCP_PROJECT_ID
      vertex_location: europe-west1  # GDPR-required

  # Claude — orchestration, coding, synthesis
  - model_name: anthropic/claude-opus-4
    litellm_params:
      model: claude-opus-4-20250514
      api_key: os.environ/ANTHROPIC_API_KEY

router_settings:
  routing_strategy: usage-based-routing-v2  # cost + latency aware
  
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  database_url: os.environ/SUPABASE_LITELLM_URL  # log spend to Supabase

litellm_settings:
  callbacks: ["supabase_logger"]  # custom callback
  set_verbose: false
```

**Web search via LiteLLM** (`v1.81.0+`): LiteLLM intercepts web search tool calls and routes them to Perplexity automatically:[^44]

```yaml
litellm_settings:
  web_search_provider: perplexity
  web_search_api_key: os.environ/PERPLEXITY_API_KEY
```

### Orchestration Flow — The Geodesic Target

The following Python snippet implements the coordinated "research X across all four models and synthesize" flow described in the problem statement. It runs on the Mac M3, with Claude as the orchestrator calling other models via MCP tools (which call LiteLLM, which calls the actual providers).

**Claude MCP server config (`~/.claude/claude.json` additions):**

```json
{
  "mcpServers": {
    "perplexity": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@perplexity-ai/mcp-server"],
      "env": { "PERPLEXITY_API_KEY": "${PERPLEXITY_API_KEY}" }
    },
    "gemini": {
      "command": "npx",
      "args": ["-y", "@jacob/gemini-cli-mcp"],
      "env": {
        "GEMINI_MODEL": "gemini-2.5-pro",
        "GEMINI_THINKING_ENABLED": "true",
        "GEMINI_AUTO_LOGIN": "true"
      }
    },
    "xai-grok": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "agent-twitter-client-mcp"],
      "env": {
        "TWITTER_USERNAME": "${TWITTER_USERNAME}",
        "TWITTER_PASSWORD": "${TWITTER_PASSWORD}",
        "TWITTER_COOKIES": "${TWITTER_COOKIES}"
      }
    },
    "supabase": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server-supabase@latest"],
      "env": { "SUPABASE_ACCESS_TOKEN": "${SUPABASE_ACCESS_TOKEN}" }
    },
    "cloudflare": {
      "type": "streamable-http",
      "url": "https://bindings.mcp.cloudflare.com/mcp"
    }
  }
}
```

**Orchestration system prompt (paste into Claude Code or Claude.ai):**

```
You are the orchestration layer for a four-model research mesh.

When asked to "research X across all models":
1. Call perplexity_search(query=X, model="sonar-pro") — web sweep with citations
2. Call grok_chat(query="What is X trending on X/Twitter right now?") — X signal
3. Call gemini_query(prompt="Analyze these documents about X: [DOCS]") for any docs >50K tokens
4. Synthesize all outputs into a single structured response

Route connector calls:
- Web search → always perplexity_search tool
- X/Twitter data → always grok tools
- Files >128K tokens → always gemini tool
- Code, GitHub, Cloudflare, Supabase → native Claude MCP tools
- Google Docs/Sheets write-back → gemini tool

Log each step to Supabase: table=orchestration_runs, columns=run_id, step, model, input_tokens, output_preview, latency_ms, timestamp
```

### n8n for Async Fan-Out

For non-interactive workloads (scheduled research sweeps, webhook-triggered analysis), n8n self-hosted on the TUF/RTX 2060 is the async coordinator. n8n 1.x supports MCP both as an input (making n8n workflows callable by Claude) and as an output (n8n calling MCP tools).[^45][^46][^47]

```
Trigger (webhook / schedule)
    → n8n Perplexity node (Sonar API)
    → n8n xAI node (Grok API)
    → n8n HTTP Request → Vertex AI Gemini (EU)
    → n8n Supabase node (write results)
    → n8n Anthropic node (Claude synthesizes stored outputs)
    → n8n output (Slack / webhook / file)
```

***

## 6. Concrete Implementation Path

### Step 1: Identity Broker — Firebase Schema Additions

Add these fields to the Firebase user document to fix cross-service handoff:

```javascript
// Firestore: /users/{uid}/service_tokens
{
  uid: "firebase_uid",
  anthropic_api_key_ref: "supabase://secrets/anthropic_key",  // pointer, not value
  perplexity_api_key_ref: "supabase://secrets/perplexity_key",
  xai_api_key_ref: "supabase://secrets/xai_key",
  gcp_service_account_ref: "supabase://secrets/gcp_sa_json",
  litellm_master_key_ref: "supabase://secrets/litellm_key",
  
  // Connector ownership registry
  connector_routing: {
    web_search: "perplexity",
    twitter_signal: "grok",
    long_context_docs: "gemini",
    code_repos: "claude",
    notion: "claude",
    google_workspace: "gemini"
  },
  
  // GDPR flags
  gdpr_nl_resident: true,
  gemini_route: "vertex_ai_eu",  // enforce EU routing
  data_retention_consent: {
    anthropic: "opt_out",  // 30-day retention
    perplexity: "api_only"
  },
  
  last_token_rotation: "2026-05-26T00:00:00Z"
}
```

Store actual secrets in **Supabase Vault** (encrypted at rest, row-level security), not in Firebase. Firebase holds pointers; Supabase holds values.[^41]

### Step 2: Routing Layer — LiteLLM on Pi

**Trade-off analysis:**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **LiteLLM on Pi** | Supports all 4 providers; sub-ms overhead[^2]; OpenTelemetry built-in; spend logging to Supabase | Python runtime; Pi thermal under heavy load | **Recommended** |
| Custom Python service | Full control; no dependency | High maintenance; rebuild rate limiting | Fallback |
| MCP proxy only | Zero extra infra | Claude-only; no cross-model routing | Insufficient alone |
| OpenRouter SaaS | Zero ops | Data leaves NL infrastructure; GDPR risk; no custom routing logic | GDPR non-starter |

**Deploy LiteLLM on Pi (Docker):**

```bash
# On Raspberry Pi, Tailscale IP: 100.x.x.pi
docker run -d \
  --name litellm \
  -p 4000:4000 \
  -v $(pwd)/litellm_config.yaml:/app/config.yaml \
  --env-file .env \
  ghcr.io/berriai/litellm:main-latest \
  --config /app/config.yaml \
  --port 4000 \
  --detailed_debug false

# .env contains:
# PERPLEXITY_API_KEY=...
# XAI_API_KEY=...
# ANTHROPIC_API_KEY=...
# GCP_PROJECT_ID=...
# LITELLM_MASTER_KEY=...
# SUPABASE_LITELLM_URL=postgresql://...
```

Configure Claude Code and all orchestration scripts to use `http://100.x.x.pi:4000` as the base URL. Claude Code supports custom base URLs via `ANTHROPIC_BASE_URL` environment variable.[^48]

### Step 3: Data Bus — Supabase Schema

Deploy Supabase project in **eu-central-1 (Frankfurt)** region. This single configuration decision satisfies GDPR Article 44 for all cross-model data flows.

```sql
-- Core orchestration table
CREATE TABLE orchestration_runs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  run_id TEXT NOT NULL,                    -- human-readable task ID
  step INTEGER NOT NULL,                   -- sequence within run
  model TEXT NOT NULL,                     -- perplexity|grok|gemini|claude
  task_description TEXT,
  input_token_count INTEGER,
  output_preview TEXT,                     -- first 500 chars only
  output_storage_path TEXT,               -- Supabase Storage path for full output
  latency_ms INTEGER,
  status TEXT DEFAULT 'pending',           -- pending|running|complete|error
  error_message TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  completed_at TIMESTAMPTZ,
  gdpr_pii_stripped BOOLEAN DEFAULT FALSE  -- audit flag
);

-- Index for run assembly
CREATE INDEX idx_runs_run_id ON orchestration_runs(run_id, step);

-- Full outputs (large context docs, model responses)
-- Stored in Supabase Storage bucket: 'orchestration-outputs'
-- Path convention: /{run_id}/{step}-{model}.json

-- Token budget tracker (prevent runaway costs)
CREATE TABLE token_budgets (
  model TEXT PRIMARY KEY,
  daily_limit_tokens INTEGER,
  used_today INTEGER DEFAULT 0,
  reset_at TIMESTAMPTZ,
  alert_threshold_pct INTEGER DEFAULT 80
);

INSERT INTO token_budgets VALUES
  ('perplexity', 500000, 0, NOW() + INTERVAL '1 day', 80),
  ('grok', 200000, 0, NOW() + INTERVAL '1 day', 80),
  ('gemini', 2000000, 0, NOW() + INTERVAL '1 day', 80),
  ('claude', 300000, 0, NOW() + INTERVAL '1 day', 80);

-- RLS: only service role can write; authenticated read for observability
ALTER TABLE orchestration_runs ENABLE ROW LEVEL SECURITY;
```

**Cloudflare KV** (alternative for ephemeral state): Use for short-lived handoff tokens (< 1 hour TTL) and routing decisions that don't need persistence. KV is faster than Supabase for hot-path reads.[^49]

```javascript
// Cloudflare Worker: write handoff token
await env.ORCHESTRATION_KV.put(
  `handoff:${runId}:${step}`,
  JSON.stringify({ output_preview, storage_path, model, timestamp }),
  { expirationTtl: 3600 }
);
```

**Filesystem via Tailscale** (large artifact path): For documents >1MB that would be expensive to store in Supabase, write to a shared NFS path on the Mac M1 (NAS role) and pass the Tailscale-local path as the handoff reference. Only nodes on the Tailscale mesh can resolve this path.

### Step 4: Connector Deduplication — Concrete Disable List

Based on the routing matrix, disable these connectors to eliminate ambiguity and prevent duplicate API calls:

**In Claude (Admin Settings → Connectors):**
- Disable: Tavily web search (Perplexity MCP is canonical for web research)
- Disable: Any Google Drive MCP connector (Gemini is canonical for Workspace)
- **Keep**: Supabase MCP, Cloudflare MCP, GitHub MCP, Notion MCP, Linear MCP, Perplexity MCP, Gemini CLI MCP, agent-twitter-client-mCP

**In Grok (grok.com/connectors):**
- Disable: GitHub connector (Claude is canonical for code)
- Disable: Notion connector (Claude is canonical)
- Disable: Linear connector (Claude is canonical)
- Disable: Google Drive connector (Gemini is canonical)
- **Keep**: Gmail, Google Calendar, OneDrive, Outlook, Teams, SharePoint, Salesforce, S&P Global, Vercel, Box

**In Perplexity (Settings → Connectors):**
- Disable: GitHub connector if Enterprise (Claude is canonical)
- **Keep**: Google Drive, Dropbox (file search remains useful for Perplexity-native research queries)

**In Gemini / Google AI Studio:**
- **Keep all** (Gemini's extensions are Workspace-native and don't conflict)
- When calling Gemini via `@jacob/gemini-cli-mcp` from Claude, use `gemini-2.5-pro` model which does not load browser extensions anyway

### Step 5: Observability — End-to-End Chain Verification

**Three-layer observability stack:**

**Layer 1: LiteLLM native telemetry** — writes spend, latency, model, and token counts to Supabase via the `database_url` callback. This covers all API-path calls automatically.[^2]

**Layer 2: OpenTelemetry for MCP** — MCP servers that support OTEL (including the Grafana MCP server and custom implementations) emit spans with `gen_ai.tool.name`, `mcp.method.name`, and `mcp.session.id` attributes. Route to Grafana Tempo or a local Jaeger instance (Jaeger v2 natively ingests OTLP and supports GenAI semantic conventions):[^50][^51][^52]

```bash
# On Mac M1 (always-on homelab node)
docker run -d \
  --name jaeger \
  -p 16686:16686 -p 4317:4317 \
  jaegertracing/jaeger:2.x

# In each MCP server's env:
OTEL_EXPORTER_OTLP_ENDPOINT=http://100.x.x.m1:4317
OTEL_EXPORTER_OTLP_INSECURE=true
```

**Layer 3: Sentry for error surfacing** — wrap the orchestration Python service and LiteLLM callbacks with Sentry SDK. The combination of Sentry (errors) + Jaeger (traces) + Supabase (spend logs) gives full chain visibility.

**Verification query — "Did the chain complete?":**

```sql
-- Check a specific run completed all expected steps
SELECT 
  run_id,
  COUNT(*) as steps_completed,
  ARRAY_AGG(model ORDER BY step) as model_sequence,
  SUM(latency_ms) as total_latency_ms,
  MAX(status) as final_status
FROM orchestration_runs
WHERE run_id = 'research-run-001'
GROUP BY run_id;
-- Expected: steps_completed=4, model_sequence={perplexity,grok,gemini,claude}
```

**Cloudflare AI Gateway** (optional additional layer): Route Vertex AI and xAI calls through Cloudflare AI Gateway for rate limit management and request logging without any code changes — just point the base URL to the gateway endpoint.[^43]

***

## 6. Open Questions

The following could not be resolved from public documentation and require empirical testing:

1. **Claude Max subscription as API proxy**: Whether `clewdr` or similar tools remain functional for routing Claude Max web sessions as API endpoints is unclear as of May 2026. All such tools are ToS-violating and Anthropic actively updates the web frontend. The only sanctioned path is the Anthropic API with a separate API key (which does not draw from the Max subscription budget). This is the single largest architectural constraint for a solo Max subscriber.[^53]

2. **Grok DeeperSearch vs Sonar Pro for hybrid X+web queries**: Which produces higher-quality synthesis when the query explicitly combines X signal with web research has not been benchmarked for this specific use case. Testing both with the same prompt and comparing citation density and factual accuracy would determine whether DeeperSearch should be a primary path or backup.

3. **`@jacob/gemini-cli-mcp` stability with Gemini 3.1 Pro**: The package was built against earlier Gemini CLI versions. Whether it correctly handles the 2M-token context window and the latest authentication flow for the production Gemini 3.1 Pro model needs verification. The package description mentions `gemini-2.5-pro` as default — test against latest model names.[^12]

4. **agent-twitter-client-mcp longevity**: This MCP server authenticates via Twitter cookies (SSO string). X's authentication surface has changed repeatedly. The cookie-based path may break without warning. An alternative is using the official xAI API to call Grok with web search enabled (`search_parameters: { mode: "auto" }`), which surfaces X data without direct Twitter cookie auth.[^54][^28]

5. **LiteLLM Pi thermal performance under concurrent model calls**: The sub-millisecond overhead benchmarks were conducted on 4-CPU/8GB RAM instances. A Raspberry Pi 5 (4 cores, 8GB RAM option) should be within spec, but concurrent calls to 4 providers simultaneously during a research sweep may saturate the network interface. Test with `ab -n 100 -c 10` before relying on the Pi as the sole routing node. Failover to the Mac M1 if needed.[^2]

6. **Perplexity remote MCP for non-Mac platforms**: As of the March 2026 changelog, the "Bring Your Own Connector" feature was rolling out. Local MCP on Perplexity is Mac-only. If Windows/Linux clients in the homelab need to call Perplexity with custom MCP tools, verify whether remote MCP (HTTPS-based) is fully available for Pro plan as of May 2026.[^16][^19]

7. **GDPR DPA status with xAI for EU residents**: xAI does not have an EU data residency option and there is no published DPA comparable to Google's or Anthropic's SCCs. For an NL-based operator processing any personal data through the Grok API, a legal review is needed. The safest interpretation is to treat the Grok API as a US transfer under the EU-US Data Privacy Framework — but xAI's participation status in the DPF is unconfirmed in public documentation.[^40]

---

## References

1. [organic discovery of apps in Claude is now live. to compete, you ...](https://x.com/elliot_garreffa/status/2049099361372762228)

2. [Achieving Sub-Millisecond Proxy Overhead - LiteLLM Docs](https://docs.litellm.ai/blog/sub-millisecond-proxy-overhead) - Our Q1 performance target and architectural direction for achieving sub-millisecond proxy overhead o...

3. [Community Integrations - xAI Docs](https://docs.x.ai/docs/resources/community-integrations) - Integrations provided by the developer community that supports xAI API

4. [MCP Server | Supabase Features](https://supabase.com/features/mcp-server) - Connect your AI tools using the official Supabase Model Context Protocol (MCP) server.

5. [Restrict compute to Europe region - Gemini API](https://discuss.ai.google.dev/t/restrict-compute-to-europe-region/66914) - We need to ensure that calls to Gemini API process only within the EU (for GDPR/data residency compl...

6. [Claude Pro Data Privacy: Complete 2025 Guide to Security ... - AIonX](https://aionx.co/claude-ai-reviews/claude-pro-data-privacy/) - When you pay for an AI assistant in 2026, data privacy is no longer optional. With Anthropic's Octob...

7. [Claude Code Limits: 5-Hour Caps Doubled in May 2026 - Verdent AI](https://www.verdent.ai/guides/claude-code-limits-doubled-may-2026) - Anthropic doubled Claude Code's 5-hour limits and bumped weekly caps 50% through July 13. Plan-by-pl...

8. [Updates to Consumer Terms and Privacy Policy - Anthropic](https://www.anthropic.com/news/updates-to-our-consumer-terms) - We're now giving users the choice to allow their data to be used to improve Claude and strengthen ou...

9. [Connectors directory - Claude.ai Documentation](https://claude.com/docs/connectors/directory) - Browse verified MCP integrations for Claude

10. [Thirteen new MCP servers from Cloudflare you can use today](https://blog.cloudflare.com/thirteen-new-mcp-servers-from-cloudflare/) - You can now connect to Cloudflare's first publicly available remote Model Context Protocol (MCP) ser...

11. [Perplexity MCP Server](https://docs.perplexity.ai/guides/mcp-server) - Connect AI assistants to Perplexity's search and reasoning capabilities using the Model Context Prot...

12. [Gemini CLI MCP-Server | MCP Servers · LobeHub](https://lobehub.com/de/mcp/jacob-gemini-cli-mcp) - MCP-Server und CLI-Wrapper für Google's Gemini CLI mit Unterstützung für OAuth-Authentifizierung. Er...

13. [Perplexity integrations you should know about in 2026 - Partner Fleet](https://www.partnerfleet.io/blog/perplexity-integrations-you-should-know-about-in-2026) - What you will find are targeted, high-signal integrations, APIs, and connectors that embed Perplexit...

14. [File App Connectors for Perplexity Pro subscribers](https://www.perplexity.ai/help-center/en/articles/11185364-file-app-connectors-for-perplexity-pro-subscribers) - Ask any question, and Perplexity searches through your files to give an accessible, conversational, ...

15. [Perplexity AI Rolls Out Connectors for Pro Users, Linking ... - Instagram](https://www.instagram.com/reel/DOsxCu2ioPr/) - Perplexity Enterprise brings AI-powered results, team collaboration, and API integration making your...

16. [What We Shipped - March 13, 2026 - Perplexity Changelog](https://www.perplexity.ai/changelog/what-we-shipped---march-13-2026) - Bring Your Own Connector. Pro, Max, and Enterprise subscribers can now connect Perplexity to any ext...

17. [Adding Custom Remote Connectors | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors) - Connect Perplexity to external data sources and tools using MCP remote connectors

18. [Perplexity for Mac now supports MCP, and you should check it out](https://9to5mac.com/2025/07/25/perplexity-for-mac-now-supports-mcp-and-you-should-check-it-out/) - The Perplexity app for macOS is getting even more useful, thanks to the addition of MCP support. Her...

19. [Local and Remote MCPs for Perplexity | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/11502712-local-and-remote-mcps-for-perplexity) - Model Context Protocol (MCP) servers let you connect your tools and apps to answer questions on Perp...

20. [Rate Limits and Usage Tiers](https://docs.perplexity.ai/guides/usage-tiers)

21. [Perplexity API Pricing (Updated 2026) – All Models & Token Costs](https://pricepertoken.com/pricing-page/provider/perplexity) - Complete Perplexity API pricing guide for 2026. Compare all models with per-token costs, context len...

22. [Grok AI Launches Connectors for Workflow Integration | MEXC News](https://www.mexc.com/en-NG/news/1078193) - xAI debuts Grok Connectors, integrating apps like Google Workspace, Notion, and GitHub into its AI c...

23. [Connectors - Grok - xAI Docs](https://docs.x.ai/grok/connectors) - Connect Grok to your tools and data sources with prebuilt connectors or bring your own custom MCP se...

24. [Welcome to the xAI documentation](https://docs.x.ai/api/integrations) - Learn how to use our products and services

25. [Grok 4: Everything You Should Know About xAI's New Model](https://yourgpt.ai/blog/updates/grok-4) - Context window up to 128K: Standard pricing applies. · Above 128K: Higher rates; contact support@x.a...

26. [Rate Limits - xAI Docs](https://docs.x.ai/developers/rate-limits) - Every xAI API team has per-model rate limits on two dimensions: requests per minute (RPM) and tokens...

27. [Grok AI Context Window, Token Limits, and Memory - Data Studios](https://www.datastudios.org/post/grok-ai-context-window-token-limits-and-memory-architecture-reply-ceilings-and-best-practices-f) - This article presents a detailed breakdown of Grok's context window sizes, token output limits, memo...

28. [GitHub - ryanmac/agent-twitter-client-mcp: A Model Context Protocol (MCP) server that integrates with X using the @elizaOS `agent-twitter-client` package, allowing AI models to interact with Twitter without direct API access.](https://github.com/ryanmac/agent-twitter-client-mcp) - A Model Context Protocol (MCP) server that integrates with X using the @elizaOS `agent-twitter-clien...

29. [agent-twitter-client-mcp | Model Context Protocol](https://model-context-protocol.com/servers/ai-model-twitter-interaction-mcp-server) - A Model Context Protocol (MCP) server that integrates with X using the @elizaOS `agent-twitter-clien...

30. [Google's Open Source Gemini CLI Extensions Let Developers Build ...](https://www.infoq.com/news/2025/10/gemini-cli-extensions/) - Google's Gemini CLI Extensions launch an open-source framework empowering developers to create and s...

31. [Big News: Gemini CLI Extensions and geminicli.com #10718 - GitHub](https://github.com/google-gemini/gemini-cli/discussions/10718) - Hey community, today we're announcing Gemini CLI extensions, a new framework that allows you to cust...

32. [Gemini CLI Extensions: The Complete Developer's Guide to AI ...](https://dev.to/sienna/gemini-cli-extensions-the-complete-developers-guide-to-ai-powered-command-line-customization-g2b) - Gemini CLI extensions represent a paradigm shift in command-line development tools. Launched in Octo...

33. [Gemini Advanced: API access - Complete Guide - AIonX](https://aionx.co/gemini-advanced-reviews/gemini-advanced-api-access/) - This page explains what's included in Google AI Pro, what costs extra, how the Gemini API differs fr...

34. [GDPR Compliance and Data Handling Questions Regarding Gemini ...](https://discuss.ai.google.dev/t/gdpr-compliance-and-data-handling-questions-regarding-gemini-file-search/125707) - Hello everyone, I am currently evaluating the Gemini File Search feature for a production use case a...

35. [Generative AI in Google Workspace Privacy Hub](https://knowledge.workspace.google.com/admin/gemini/generative-ai-in-google-workspace-privacy-hub) - Learn more about Google Cloud's commitment to EU AI Act support. How does Gemini comply with the EU'...

36. [grok-api](https://pypi.org/project/grok-api/) - A simple Python wrapper for interacting with the unofficial Grok API.

37. [python-gemini-api](https://pypi.org/project/python-gemini-api/1.1.1/) - The python package that returns Response of Google Gemini through API.

38. [dsdanielpark/Gemini-API: The unofficial python package ...](https://github.com/dsdanielpark/Gemini-API) - The unofficial python package that returns response of Google Gemini through cookie values. - dsdani...

39. [Claude Code and LiteLLM Proxy Update : r/ClaudeAI - Reddit](https://www.reddit.com/r/ClaudeAI/comments/1kzt5c3/claude_code_and_litellm_proxy_update/) - You just create a config for litellm where you create a model named the version of sonnet that Claud...

40. [Current state of OpenAI/Anthropic API compliance for EU healthcare?](https://www.reddit.com/r/gdpr/comments/1q11m46/current_state_of_openaianthropic_api_compliance/) - Instead, key GDPR challenges relate to risk assessments (involving health data will tend to make pro...

41. [Building a Supabase MCP Server for AI Agents - Pylar AI](https://www.pylar.ai/blog/building-supabase-mcp-server-for-ai-agents) - Learn how to build a Supabase MCP server for AI agents. Use RLS policies, sandboxed views, and MCP t...

42. [Claude Desktop MCP Setup (2026): Add Servers & Configure Tools](https://natoma.ai/blog/how-to-enabling-mcp-in-claude-desktop) - Set up MCP servers in Claude Desktop for GitHub, Slack, Jira, and more. Covers local config, hosted ...

43. [Cloudflare MCP Server - GitHub](https://github.com/cloudflare/mcp-server-cloudflare) - Model Context Protocol (MCP) is a new, standardized protocol for managing context between large lang...

44. [v1.81.0-stable - Claude Code - Web Search Across All Providers](https://docs.litellm.ai/release_notes/v1.81.0/v1-81-0) - LiteLLM automatically intercepts web search requests and executes them server-side using your config...

45. [Multi-Agent Orchestration with n8n in 2025: From Concept ...](https://medium.com/@angelosorte1/multi-agent-orchestration-with-n8n-in-2025-from-concept-to-practical-ai-systems-8fc6996468b2) - Coordinate multiple AI agents with n8n for practical, ethical, and scalable workflows in 2025 and be...

46. [Self-hosted AI Starter Kit - n8n Docs](https://docs.n8n.io/hosting/starter-kits/ai-starter-kit/) - Use n8n's curated self-hosted AI Starter Kit to get a list of AI elements to quickly start building ...

47. [Advanced AI Workflow Automation Software & Tools - n8n](https://n8n.io/ai/) - Automate your company's workflows with n8n's AI automation software. Maximize your workflows with ou...

48. [How to Use a Different LLM with Claude Code (2025 Guide) - Morph](https://www.morphllm.com/use-different-llm-claude-code) - Run Claude Code with GPT-4, Gemini, Qwen, DeepSeek, or local models. Step-by-step setup for LiteLLM,...

49. [Overview · Cloudflare Workers AI docs](https://developers.cloudflare.com/workers-ai/) - Workers AI allows you to run AI models in a serverless way, without having to worry about scaling, m...

50. [How Jaeger is evolving to trace AI agents with OpenTelemetry | CNCF](https://www.cncf.io/blog/2026/05/26/how-jaeger-is-evolving-to-trace-ai-agents-with-opentelemetry/) - This OpenTelemetry integration provides the necessary data foundation for more advanced tracing feat...

51. [Observability (metrics, tracing, and logs) | Grafana documentation](https://grafana.com/docs/grafana/latest/developer-resources/mcp/developer/observability-metrics-and-tracing/) - The MCP server can expose Prometheus metrics and supports OpenTelemetry distributed tracing and log ...

52. [MCP Server Tracing with OpenTelemetry :: PyData London 2026](https://pretalx.com/pydata-london-2026/talk/APYSNR/) - You will learn how distributed tracing captures the hierarchical relationship between agent conversa...

53. [Claude Max Subscription proxy API to OpenClaw (Clawdbot) - ai](https://university.tenten.co/t/claude-max-subscription-proxy-api-to-openclaw-clawdbot/2150) - 要想將 Claude 的網頁版訂閱（如 Claude Pro/Team，你提到的 “Max Plan” 可能是指高級訂閱或 Opus 模型的使用權）作為 API 提供給你的 Clawdbot (Ope...

54. [mseep/agent-twitter-client-mcp - NPM](https://www.npmjs.com/package/@mseep/agent-twitter-client-mcp) - MCP server for Twitter integration using agent-twitter-client. Latest version: 0.1.0, last published...

