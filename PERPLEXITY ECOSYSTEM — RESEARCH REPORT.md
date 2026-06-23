# PERPLEXITY ECOSYSTEM — RESEARCH REPORT
## Date: 2026-04-05 | Agent: Perplexity Deep Research | Sources: 40+

### Executive Summary
- Perplexity now exposes a unified Sonar API with four primary models (sonar, sonar-pro, sonar-reasoning, sonar-deep-research/sonar-reasoning-pro), priced per million input and output tokens, plus explicit cost components for citations and search queries in async deep research responses.[^1][^2][^3]
- Individual subscriptions (Free, Pro, Max) use query- and run-based quotas rather than token caps; official help docs describe Pro and Max in terms of weekly Pro Search queries and monthly Research runs, with Max offering an order-of-magnitude higher limits than Pro.[^4][^5]
- Third‑party pricing analyses converge on sonar-pro at about $3 per million input tokens and $15 per million output tokens with a 200k token context window, making Sonar competitive but more expensive than Anthropic for long, output-heavy generations.[^6][^1]
- Deep Research via sonar-deep-research is exposed through an async API that returns explicit usage metrics (prompt, completion, reasoning, citations, search queries) and cost fields, enabling precise cost tracking and integration into claude-project’s research.db.[^7][^3]
- Pro and Max subscriptions are increasingly differentiated by hard caps on Deep Research and Labs (Create files and apps) runs; community reports describe Pro at roughly 20–25 Deep Research runs per month versus effectively “unlimited” on Max, with significant user backlash to the stealth downgrade.[^8][^9][^5]
- Perplexity Computer has matured into a multi-agent orchestration environment with Custom Skills, a Model Council (GPT‑5.4, Claude Opus 4.6, Gemini 3.1 Pro in parallel), and long-running tasks, with Personal Computer extending this to a dedicated Mac mini that acts as a 24/7 digital worker.[^10][^11][^12][^13]
- Spaces and Memory together provide project-like containers and a cross-conversation memory engine with ~95% recall in internal tests, including admin controls and per-user memory management; this is conceptually analogous to Claude Projects plus ENGRAM.[^14][^15][^16][^17]
- Sonar uses an OpenAI-compatible chat completions interface (including streaming, JSON mode, and search controls), so existing OpenAI/Anthropic client code can route to Perplexity by changing base_url and model IDs, and Sonar is already integrated into LlamaIndex, LiteLLM, and LangChain-style stacks.[^2][^18][^19][^20]
- The mcp-server-perplexity / server-perplexity-ask MCP servers expose Sonar as an MCP tool (perplexity-ask) that Claude Code can call for live web search and research, configured with PERPLEXITY_API_KEY and model environment variables.[^21][^22][^23][^24][^25]
- For claude-project specifically, the highest-leverage pattern is: Perplexity (Sonar + Deep Research) for web-grounded evidence and citations, Claude for reasoning and code generation, and Ollama for local, token-intensive preprocessing, with Perplexity integrated via MCP for interactive use and via sonar-deep-research async API for queued research jobs.[^26][^20][^27][^7]

### Section 1 — Search Credit and Cost Model

Perplexity’s consumer-facing products (Free/Pro/Max) are priced as flat monthly subscriptions with hidden internal token economics, while the Sonar API exposes explicit per-token and per-request costs. Third‑party breakdowns and aggregators agree that, as of early 2026, Sonar API pricing is primarily token-based, with separate cost fields surfaced for research-related activities like citations and search queries in async responses.[^28][^29][^3][^1][^6][^4]

#### Sonar API Pricing

Perplexity’s own documentation lists four primary Sonar models exposed via the chat completions API: sonar, sonar-pro, sonar-deep-research, and sonar-reasoning-pro (often documented jointly with sonar-reasoning). External pricing guides consolidate Perplexity API pricing as follows (per million tokens, January–April 2026):[^30][^20][^31][^28][^1][^6][^2]

| Model | Input pricing (USD / 1M) | Output pricing (USD / 1M) | Context window | Best‑fit use case |
|---|---|---|---|---|
| sonar | ~1.00 | ~1.00 | 128k | Standard web-grounded search + synthesis[^28][^1] |
| sonar-pro | 3.00 | 15.00 | 200k | Higher quality, deeper search + synthesis[^28][^1][^6] |
| sonar-reasoning | 1.00 | 5.00 | 128k | Reasoning‑heavy tasks with basic search[^1] |
| sonar-reasoning-pro | 2.00 | 8.00 | 128k | Complex multi-step reasoning[^28][^1] |
| sonar-deep-research | 2.00–3.00 (est.) | 8.00–10.00 (est.) | 128k | Multi-step deep research with intensive retrieval[^28][^1] |

The async Sonar API schema explicitly returns a usage object that includes prompt_tokens, completion_tokens, total_tokens, and a nested cost object with input_tokens_cost, output_tokens_cost, total_cost, reasoning_tokens_cost, request_cost, citation_tokens_cost, and search_queries_cost, plus metrics like citation_tokens, num_search_queries, and reasoning_tokens. This makes it possible to track not only token-based spending but also how much is being spent on search queries and citations for deep research jobs.[^3]

For short Q&A calls (sonar or sonar-pro), cost is dominated by token usage; request_cost remains small relative to token_cost at realistic sizes (a few thousand tokens). For sonar-deep-research, search_queries_cost and citation_tokens_cost become non-trivial because each run may spawn dozens of searches and produce long, citation-rich outputs.[^19][^1][^26][^3]

#### Consumer Subscription Economics

Perplexity’s help-center article “Which Perplexity Subscription Plan is right for you?” provides the clearest official quota table, describing Pro Searches, Research Queries, and Browser Agent (Comet Assistant) Queries in terms of weekly or monthly limits per plan, rather than tokens. In that matrix, Pro Searches start at 3 per day on the free tier, scaling up to roughly 400 per week on higher tiers, while Research Queries are capped at 1 per month for free users and up to 500 per month for the highest enterprise tier.[^4]

Third‑party analyses and community reporting paint a more nuanced picture of how those quotas are enforced in practice. ScreenApp’s February 2026 pricing review reports that Sonar Deep Research is billed at $2–$8 per million tokens plus $5 per 1,000 search queries on the API side, while consumer Enterprise Max includes “unlimited research queries” as part of a $325/user/month plan. Another article summarizing the same table interprets individual Enterprise Max as offering unlimited research and 4,000 Pro Searches per week, versus Enterprise Pro at 50 research queries per month and 400 Pro Searches per week.[^29][^28][^4]

Community posts suggest that, for individual Pro subscribers, Perplexity has recently tightened Deep Research caps to around 20–25 runs per month and Labs “Create files and apps” executions to a similar range, with Max positioned at roughly 10x those limits or marketed as “unlimited” for these modes. Several users report that these changes rolled out in early 2026 without prominent in-product disclosures, contributing to confusion around the true value of Pro versus Max.[^9][^5][^8]

#### Research Mode Cost Equivalence

A single Deep Research run is computationally heavier than a standard sonar-pro query, as it performs multiple search-and-read cycles and maintains an expanded retrieval context before synthesizing a long, citation-rich report. The async Sonar docs show that Deep Research responses include search_results arrays (each with title, url, date, snippet) and citations fields, and usage metrics reflecting dozens of search queries per request in typical cases.[^20][^7][^26][^3]

Assuming 20–40 search queries and a final synthesis of 3–6k tokens input plus 2–5k tokens output, a sonar-deep-research run likely consumes on the order of 10–20k total tokens and incurs a search_queries_cost component priced at roughly $5 per 1,000 searches, making per-run API costs in the low cents range for moderate jobs. On the subscription side, the opportunity cost of one Deep Research run is much higher because of strict monthly caps on Pro and the implicit value of “unlimited” on Max.[^28][^1][^26][^3]

From a claude-project perspective, Sonar Deep Research runs should be treated as a premium resource: cheap enough per API call to use liberally for critical tasks, but scarce on a Pro subscription account where interactive Deep Research might also consume the same quota.

### Section 2 — Subscription Tier Limits

Official documentation and independent pricing breakdowns allow a reasonably detailed reconstruction of Perplexity’s effective limits per subscription tier, though exact numbers change frequently and vary somewhat between individual and enterprise plans.[^32][^29][^28][^4]

#### Individual Free, Pro, Max

Perplexity’s Free tier offers basic search and synthesis with limited daily queries, access to standard models only, and substantially restricted file uploads. Testing-based reviews report that Free users see 5–20 queries per day depending on complexity and current demand, with no Deep Research access and no Labs projects.[^32][^29][^28]

Perplexity Pro is typically priced around $20/month (occasional regional variations and promotions exist) and adds:[^29][^28][^32]
- Access to premium models (Claude Sonnet/Opus, GPT‑5.x, Gemini Pro, Sonar Pro) in Pro Search and Labs.
- Research mode (Deep Research) with a capped number of monthly runs (roughly 20–25, based on multiple user reports).[^5][^8][^9]
- Significantly higher Pro Search query limits, on the order of 300–500/day or about 400/week under “average use.”[^33][^4]
- Labs access for creating files and apps, again with a monthly cap (~20–25 projects/month as of early 2026).[^9][^4]
- File uploads for analysis, multi-modal inputs, and Spaces access.

Perplexity Max, whose individual pricing has moved into the $150–$200/month range (reports vary, with some bundles listing Max-equivalent access at $167/month), layers on:[^34][^35][^32]
- Effectively unlimited Pro Searches and Labs projects for individual usage patterns.[^34][^33][^32]
- Unlimited or very high Deep Research caps, often marketed simply as “unlimited research” though internal safety and fair-use constraints still apply.[^5][^28][^32]
- Priority access to frontier models, including GPT‑5.2/5.4, Claude 4.6 Opus, Gemini 3.1 Pro, and Sora 2 Pro video generation.[^27][^32]
- Access to advanced Computer capabilities including Model Council and higher long-running task limits.[^13][^27]
- Higher file upload sizes and more total files per Space.

#### Enterprise Pro and Enterprise Max

Enterprise Pro and Max pricing is typically quoted as $40/user/month and $325/user/month respectively, with annualized options. Enterprise Pro raises Pro Search and Research quotas significantly over individual Pro—e.g., 400 Pro Searches per week and 50 Research queries per month, plus elevated Browser Agent (Comet) quotas—while Enterprise Max offers “unlimited” Research and up to 4,000 Pro Searches per week per seat according to the help-center matrix.[^28][^4][^32][^29][^5]

Enterprise plans add admin dashboards, SSO (SAML/OIDC), granular permission controls for Memory and data retention, and contractual data privacy guarantees including options to disable training on organizational content. Enterprise Max also includes the strongest support SLAs and early access to new Computer and Labs features.[^15][^16]

#### Sonar API Billing and Limits

Sonar API is billed separately from consumer subscriptions and follows a standard usage-based model: developers provision an API key, are charged per million tokens by model, and receive invoice-style billing or prepaid credit usage. Sonar APIs also expose rate limits in HTTP headers (e.g., X-RateLimit-Limit, X-RateLimit-Remaining, Retry-After), though specific numbers depend on account and are often documented in developer dashboards rather than static docs.[^30][^19][^20]

Most sources agree there is no meaningful “free tier” for production Sonar use beyond limited evaluation credits; ongoing use rapidly transitions to paid, with minimum monthly spending thresholds determined by Perplexity’s sales terms. Async deep research endpoints (/v1/async/sonar) are subject to stricter rate limits than simple chat completions due to their higher computational overhead.[^1][^7][^26][^3][^28]

### Section 3 — Multi-Interface Bridging

Perplexity’s consumer subscriptions and Sonar API are logically separate: subscription quotas govern usage of the web and native interfaces, while Sonar API usage is billed separately and does not draw down Pro/Max quotas. This separation allows a developer to exhaust one without affecting the other—for example, running heavy Sonar API workloads in a backend while still using a Pro account interactively in the browser.[^4][^28]

There is currently no supported way to route subscription quota through an API-like interface; Sonar API always bills usage via API metering, and web usage always consumes subscription quota even if both are associated with the same Perplexity account email. However, both can be used concurrently: a Pro or Max user can run Sonar API calls from server-side code or MCP tools while also interacting with Perplexity in the browser.[^30][^28]

#### Sonar API Capabilities vs Web Interface

The Sonar API provides direct access to web-grounded chat completions, including support for search modes, domain and recency filters, citation returns, images, and related questions. The async Sonar API extends this to deep research tasks by allowing the sonar-deep-research model to run long-lived jobs with extensive search and synthesis, returning results when ready along with detailed usage and search_result metadata.[^2][^7][^19][^26][^3][^30]

Some Perplexity web features are not yet fully exposed via API, notably:
- Perplexity Computer’s multi-step, tool-using agent environment and Custom Skills.[^36][^13]
- Labs workflows for creating files and apps with complex multi-stage flows.
- Perplexity Pages as a first-class artifact type.

However, the core of Pro Search and Deep Research is accessible via Sonar’s chat and async endpoints.

#### OpenAI-Compatible Interface and LiteLLM

Perplexity’s API is intentionally compatible with the OpenAI chat completions interface. Official docs and tutorials show using the standard OpenAI client libraries (e.g., openai in Python or TypeScript) with base_url set to https://api.perplexity.ai and model set to sonar-pro or other Sonar variants. This compatibility extends to streaming, with stream=True returning SSE-style incremental deltas.[^18][^19][^2]

LlamaIndex’s Perplexity integration confirms supported models, context lengths, and streaming behavior, reinforcing that Sonar conforms closely to OpenAI’s chat semantics. LiteLLM and similar routing layers support Perplexity by treating it as an OpenAI-compatible backend with specific model strings.[^31][^20]

Example LiteLLM config (YAML-style) for claude-project:

```yaml
model_list:
  - model_name: perplexity-sonar-pro
    litellm_params:
      model: sonar-pro
      api_base: https://api.perplexity.ai
      api_key: os.environ["PERPLEXITY_API_KEY"]
```

#### Language-Client Examples

Python (using OpenAI-compatible SDK):[^18][^19]

```python
from openai import OpenAI
import os

client = OpenAI(api_key=os.environ["PERPLEXITY_API_KEY"], base_url="https://api.perplexity.ai")

messages = [
    {"role": "system", "content": "You are a web-grounded research assistant."},
    {"role": "user", "content": "Summarize current Perplexity pricing and limits."},
]

resp = client.chat.completions.create(
    model="sonar-pro",
    messages=messages,
    temperature=0.1,
)
print(resp.choices.message.content)
```

TypeScript/Node.js:[^19][^18]

```ts
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.PERPLEXITY_API_KEY!,
  baseURL: "https://api.perplexity.ai",
});

const resp = await client.chat.completions.create({
  model: "sonar-pro",
  messages: [
    { role: "system", content: "You are a web-grounded research assistant." },
    { role: "user", content: "Explain how Sonar pricing works." },
  ],
});

console.log(resp.choices.message.content);
```

As a Claude tool within claude-project, Sonar can be exposed via MCP (see Section 5) or via a direct tool_use that proxies messages to this API.

### Section 4 — Search Mode Selection Guide

Perplexity offers multiple interaction modes in the web interface—Best (default search), Pro Search, Research (Deep Research), Reasoning, Labs, and Computer—that trade off speed, depth, and cost. Choosing the right mode is analogous to choosing between different Anthropic models and KV caching strategies in Claude.

#### Default Search (Best)

Best mode is the default conversational search, optimized for fast, concise answers with citations to a small set of high-quality sources. It adapts internal model choice based on query complexity, typically routing simple facts to lightweight models and more complex questions to Sonar Pro or equivalent frontier models.[^27]

Perplexity marketing often refers to Best mode as “unlimited” for Pro and Max, but free users experience tight caps (5–20/day), and internal fair use policies can throttle excessive automated querying even on paid tiers. Best mode is ideal for quick fact-checks, simple programming questions, and low-stakes retrieval where a 1–2 paragraph answer suffices.[^33][^29][^28]

#### Pro Search

Pro Search is a toggle that instructs Perplexity to perform deeper retrieval, reading more sources and often using stronger models for synthesis. While exact numbers vary, reviewers report that Pro Search typically reads “dozens” of pages instead of a handful, and tends to include more detailed citations and context.[^27][^28][^4]

Pro Search counts against a separate Pro Searches quota (e.g., 400/week on high tiers), and free users get only a few Pro Searches per day. It is best used when you need a richer answer than Best mode but do not require the full planning and multi-step exploration of Deep Research.[^4]

#### Research Mode (Deep Research)

Research mode (formerly branded Deep Research) is Perplexity’s multi-step research planner and synthesizer. It plans, executes multiple search queries, reads and filters sources, and then produces a structured report. Perplexity’s async Sonar documentation and community announcements indicate that a Deep Research run can involve dozens of search queries, with results streamed or returned asynchronously through sonar-deep-research.[^7][^26][^20][^3][^27]

Features include:[^14][^26][^20]
- Multi-step planning: iterative queries and document selection.
- Extensive source coverage: web, news, blogs, selected academic repositories.
- Document upload integration: uploaded PDFs and files can be indexed and incorporated into the research.
- Code sandbox: for some tasks, Deep Research can spin up a code environment to run calculations or data summaries.
- Output formats: markdown-style reports, often convertible to Perplexity Pages.

Research mode is powered, on higher tiers, by a combination of Sonar Deep Research and frontier reasoning models (e.g., Claude 4.6 Thinking / Opus for Max, slightly lower-tier reasoning for Pro), with a context window of at least 128k for synthesis. It is quota-limited (see Section 2), so tasks routed here should be high-value, multi-source investigations.[^13][^20][^31][^27]

#### Reasoning Mode

Reasoning mode focuses on chain-of-thought reasoning and problem-solving rather than broad retrieval. It is often backed by sonar-reasoning or sonar-reasoning-pro and may de-emphasize web search in favor of detailed step-by-step reasoning. Reasoning mode is useful for math, algorithms, debugging, or architecture design tasks where external sources add limited value.[^20][^1]

#### Labs Mode

Perplexity Labs is described as a streamlined environment for creative and experimental workflows, including code generation, multi-step tools, and creating files and apps. Labs integrates LLM tools and per-task sandboxes to produce artifacts like spreadsheets, slides, code repositories, or mini apps, often backed by the same Sonar and frontier models available in Pro.[^32][^27][^4]

Labs is constrained by “Create files and apps” quotas, which have been tightened recently for Pro (e.g., ~20–25/month) while Max offers effectively unlimited Labs usage. It is best used when you want Perplexity to generate tangible artifacts (files, apps) as part of a workflow rather than just text.[^9][^5][^4]

#### Computer Mode

Computer is Perplexity’s agentic environment where the AI can operate tools, browse the web, interact with external systems via MCP, and run long-running workflows. It introduces:[^36][^13][^27]
- Built-in tools (finance providers, code execution, browsing, file creation).
- Custom Skills: reusable instruction sets that define workflows or styles.[^13][^36]
- Model Council: simultaneous runs of GPT‑5.4, Claude Opus 4.6, and Gemini 3.1 Pro with orchestrator-driven synthesis, initially Max-only.[^13][^27]
- Long-running tasks: jobs that can run for hours or days, with state persisted and resumable.

Computer is the right mode when you need autonomous execution over time, integration with external data sources via MCP, or multi-model consensus.

#### Task → Mode Mapping

For claude-project, tasks can be mapped to Perplexity modes as follows:

| Task type | Recommended mode | Rationale |
|---|---|---|
| Single fact, quick verification | Best | Fast, low quota impact, sufficient depth[^27] |
| Tech doc lookup, simple multi-source summary | Pro Search | Deeper retrieval without full research overhead[^4][^27] |
| Multi-hour literature review, competitive analysis | Research | Plans, searches, and synthesizes across dozens of sources[^7][^26] |
| Math/algorithm reasoning, code-level debugging | Reasoning | Prioritizes chain-of-thought over retrieval[^1][^20] |
| Generate spreadsheet/app from data | Labs | File/app creation workflows with quotas[^4][^32] |
| Multi-step automation with external tools (MCP, APIs) | Computer | Agent tools, Custom Skills, long-running jobs[^13][^36] |

### Section 5 — Sub-Agent Integration Architecture

Perplexity supports both inbound MCP (Perplexity consuming external tools) and outbound MCP (Sonar exposed as a tool to other assistants), making it straightforward to treat Perplexity as a sub-agent in multi-agent pipelines.[^25][^13]

#### Perplexity MCP Integration (Inbound)

Perplexity’s MCP server documentation describes how to connect MCP-compliant tools to Perplexity Computer so that Computer can call them during tasks. Supported tiers include Pro, Max, and Enterprise, with PerplexityXPC (a helper application) used to bridge local machines and MCP servers, enabling access to local files, databases, and homelab systems.[^25][^10]

In the Perplexity interface, MCP tools appear under Sources or in the Computer Skills/tool list, and can be toggled on a per-task basis. Official examples highlight using MCP to pull data from internal APIs, knowledge bases, or databases, effectively turning Perplexity Computer into an orchestrator for local and remote tools.[^25][^36]

#### Perplexity as a Claude Tool via MCP

The npm package mcp-server-perplexity (and its alias server-perplexity-ask) provides an MCP server that calls the Sonar API and exposes a perplexity-ask tool to MCP clients like Claude Desktop or claude-project. Documentation and example configs show that it requires:[^22][^23][^24][^21]
- PERPLEXITY_API_KEY environment variable.
- API base URL (default https://api.perplexity.ai/chat/completions or /v1/sonar depending on version).[^21][^22]
- Optional env vars to choose models for ask, research, and reasoning (e.g., PERPLEXITY_ASK_MODEL=sonar-pro, PERPLEXITY_RESEARCH_MODEL=sonar-deep-research, PERPLEXITY_REASON_MODEL=sonar-reasoning-pro).[^21]

Claude Desktop configuration snippet (claude_desktop_config.json):[^23][^22]

```json
{
  "mcpServers": {
    "perplexity-ask": {
      "command": "npx",
      "args": ["-y", "server-perplexity-ask"],
      "env": {
        "PERPLEXITY_API_KEY": "YOUR_API_KEY_HERE",
        "BASE_URL": "https://api.perplexity.ai/chat/completions"
      }
    }
  }
}
```

For claude-project’s CLI or environment, the equivalent command is the one noted in your HANDOFF:

```bash
claude mcp add --global perplexity-search \
  -e PERPLEXITY_API_KEY=YOUR_KEY \
  -- npx -y server-perplexity-ask
```

The perplexity-ask tool typically accepts a messages array analogous to OpenAI/Anthropic chat messages and returns Sonar responses with citations and search_results preserved, enabling Claude to incorporate them into its reasoning.[^24][^22][^23]

#### Sonar API as an Agent Tool (Non-MCP)

Instead of MCP, claude-project can define a custom tool that makes HTTPS requests to Sonar’s chat or async endpoints. The tool schema would accept a query, optional mode (standard vs research), and configuration options (domain filters, recency filters, JSON mode) and return text and structured metadata.[^3][^2][^7]

Key Sonar response fields useful for downstream reasoning include:[^3]
- message.content: synthesized answer.
- citations: list of citation IDs.
- search_results: list of documents with title, url, date, snippet, and source type.
- usage.cost: granular cost breakdown and usage metrics.

Claude can then treat search_results as evidence nodes in its own synthesis, optionally following citation URLs for deeper context.

#### Perplexity Pages as Output Format

Perplexity Pages are shareable, web-hosted versions of research outputs. Public documentation mainly describes them as an export option from Research and Labs rather than an API-managed object. There is currently no widely documented API for programmatically creating or updating Pages, so they are best treated as a UI-level artifact for now.[^27]

#### Community Integrations

Open-source projects already integrate Sonar into LangChain/LangGraph-like stacks and LlamaIndex, typically treating it as a web-grounded LLM. Some MCP server repos (e.g., samwang0723/mcp-perplexity) provide additional tooling and patterns for Perplexity-as-a-tool in different clients.[^24][^31][^19][^20]

For claude-project, the most robust path is to rely on the maintained mcp-server-perplexity package for interactive use and direct Sonar API calls for queued research jobs.

### Section 6 — Perplexity Computer Capabilities

Perplexity Computer is an agentic environment designed to execute complex tasks using tools, long-running processes, and multi-model orchestration, similar in ambition to Claude Code but with stronger baked-in web search and multi-model features.[^13][^27]

#### Architecture and Tools

Computer operates as a managed agent layer connected to a tool ecosystem that includes web browsing, finance data providers (e.g., SEC filings and vendor APIs), code execution, and file generation. It runs in Perplexity’s cloud infrastructure but can be extended to local environments via Personal Computer, which uses a Mac mini to host always-on agents that bridge local files and apps with Perplexity’s servers.[^37][^11][^12][^38][^10][^27][^13]

The code execution environment supports typical data science stacks (Python with libraries such as pandas, numpy, and plotting libraries) and can access the internet, enabling Computer to perform data analysis, build dashboards, and generate reports programmatically. Computer can also create files in common formats (spreadsheets, presentations, PDFs, code files) as outputs of workflows, especially when invoked via Labs-like flows.[^38][^27]

#### Custom Skills

Custom Skills, introduced in early 2026, allow users to define reusable instruction sets that tell Computer how to perform recurring tasks. Skills can be created via a conversational interface (“Create with Perplexity”) or through more structured configuration, and once defined, they automatically activate when relevant queries are issued in Computer.[^36][^13]

Skills are stored per user or per Space context and behave like playbooks—e.g., “Generate a weekly company brief with KPIs and a 3-sentence outlook,” or “Draft LinkedIn posts in my voice, ending with a question.” For claude-project, a Custom Skill could encode something like: “When given a .claude/queue research task, call Sonar Deep Research, summarize, and save a report to a specific location,” though programmatic file-writing into a homelab may still require MCP connectors.[^36][^13]

#### Model Council

Model Council runs GPT‑5.4, Claude Opus 4.6, and Gemini 3.1 Pro in parallel for a given prompt, then uses an orchestrator model to synthesize areas of agreement and disagreement. It is Max-only and incurs higher compute cost but delivers more robust outputs for high-stakes decisions, like security reviews or investment analysis.[^27][^13]

From a claude-project angle, Model Council duplicates some of the multi-model comparison work you might otherwise script yourself. However, it is not currently exposed via API, so it is mainly relevant for manual use in the Perplexity UI rather than programmatic pipelines.

#### Personal Computer

Personal Computer extends Computer by running a dedicated Mac mini as a 24/7 agent host, merging local apps and files with Perplexity’s cloud agent. It is positioned as a “digital worker” that never sleeps, capable of handling ongoing tasks like email triage, CRM hygiene, or continuous monitoring.[^11][^39][^12][^37][^10]

Articles describe Personal Computer as orchestrating up to 19 different models and integrating with tools such as Gmail, Slack, GitHub, Notion, and Salesforce. Pricing and rollout details are still emerging, but it is clearly aimed at power users and organizations rather than casual individual usage.[^39][^10]

For Dexter’s homelab, Personal Computer could theoretically replace some local agents, but its Mac-only hardware requirement and closed nature may limit its appeal relative to self-hosted Ollama agents.

#### Computer vs Claude Code

At a capability level:

| Task category | Perplexity Computer | Claude Code |
|---|---|---|
| Web-grounded research | Native, strong; integrated with Sonar search | Requires tools/APIs; no built-in search |
| Multi-model orchestration | Model Council (Max) | Manual multi-model prompts via API |
| Code execution | Built-in sandbox with tools and data sources | Code-first environment, deep control, files and repos |
| Long-running tasks | Built-in, hours to months, with UI monitoring | Requires external orchestrator (queue, cron) |
| Integration with local systems | Personal Computer + MCP | MCP filesystem, MCP tools, CLI integration |
| Fine-grained dev control | Limited; opinionated flows | High; direct access to code, configs, repos |

For claude-project, Claude Code remains the core for arbitrary code and pipeline definition, while Computer may be useful as an external agent for some workflows but is less programmable in a git-centric, text-first way.

### Section 7 — Spaces, Memory, Context Persistence

Perplexity’s Spaces and Memory features collectively approximate Claude Projects and ENGRAM, providing persistent context containers and cross-conversation recall.[^16][^17][^15][^14]

#### Spaces

Spaces are project-like containers where users can group conversations, files, and custom instructions around a specific topic (e.g., a course, research project, or client). Users with Pro (and up) can create Spaces via the left-hand navigation, add sources (file uploads, pasted content, links), and define additional instructions like “explain answers in an ELI5 way.”[^17][^40]

Each Space becomes a knowledge hub: queries inside the Space draw from its uploaded files alongside the web, and Spaces can be shared for group work in educational and team contexts. Enterprise Max supports up to 5,000 files per Space according to pricing breakdowns, while Pro/Max individual limits are lower but still substantial (dozens to hundreds of files per Space).[^40][^15][^17][^32]

Spaces do not currently expose a direct API for listing or querying contents, but Sonar Deep Research and Computer can operate within a Space in the UI, effectively treating its files as part of the retrieval corpus.

#### Memory System

Perplexity’s Memory feature (formerly Personal Search) stores user preferences, interests, and key facts between conversations. An improved memory engine rolled out in early 2026 reportedly increased recall accuracy to 95% while halving the number of memories created, emphasizing quality over quantity.[^16][^14]

Memory works via two mechanisms:[^16]
- Memories: structured entries storing preferences, interests, tools, work info, etc.
- Search history: references to past questions and answers.

Users can view and manage memories in Settings → Personalization → Memory, search or delete specific memories, or clear all; organizations can control whether memories are created or referenced via admin controls in Enterprise Memory for Organizations. Deleted memories may be retained for up to 30 days for safety and debugging, but are not used in future answers.[^15][^16]

Memory is global to the user account but is often used in combination with Spaces to narrow context; Enterprise settings allow disabling memory entirely for compliance.[^15]

#### Conversation History and Files

Perplexity maintains thread histories that users can revisit, search, and continue from. Questions can reference earlier parts of the same conversation, and Perplexity may implicitly reference prior searches when helpful.[^17][^16]

Supported file types include documents, PDFs, images, audio (for transcription or frame extraction), and code files for analysis. File size and total count limits scale with subscription tier, with Enterprise Max offering the highest caps.[^32][^15][^27]

For claude-project, Spaces + Memory can be thought of as a Perplexity-side context store, complementary to ENGRAM for Claude. There is no straightforward programmatic read/write to Spaces yet, so integration is currently at the “user uses Spaces in the UI” level rather than a pipeline component.

### Section 8 — API Ecosystem and Package Inventory

Perplexity’s API ecosystem centers on Sonar but includes multiple SDKs, integrations, and MCP servers that can be leveraged directly in claude-project.[^2][^19][^20][^30]

#### Official API and Features

The primary endpoint for chat completions is documented at https://api.perplexity.ai/v1/sonar (and compatible /chat/completions variants). Authentication uses a Bearer token (PERPLEXITY_API_KEY) in the Authorization header. Sonar supports:[^18][^2][^30][^3]
- Models: sonar, sonar-pro, sonar-deep-research, sonar-reasoning, sonar-reasoning-pro, and sometimes r1-1776 for offline-like behavior.[^31][^20][^2]
- Parameters: messages, max_tokens, temperature, top_p, presence/frequency penalties, search_mode, search_domain_filter, search_recency_filter, return_citations, return_images, return_related_questions, json_mode, and streaming flags.[^19][^2][^30]
- Streaming: SSE style via stream=true or streaming methods in SDKs.[^20][^19]
- Async research: /v1/async/sonar for long-running sonar-deep-research tasks, returning status and full usage/cost metadata.[^7][^3]

#### SDKs and Language Integrations

Perplexity does not ship separate official SDKs; instead it leverages OpenAI-compatible clients. Tutorials use the openai client in Python and TypeScript, configured with base_url https://api.perplexity.ai and model set to Sonar variants.[^2][^18][^19]

LlamaIndex and similar frameworks provide built-in Perplexity LLM classes, listing supported models and context lengths, and exposing streaming and tool-calling facilities. These wrappers are useful for higher-level RAG or graph-based workflows that include Sonar.[^31][^20]

#### MCP Packages

The npm package mcp-server-perplexity (published mid‑2025) provides an MCP server exposing a perplexity-ask tool for Sonar. Configuration supports Docker or NPX usage, BASE_URL overrides, and environment variables for model selection and API keys.[^22][^23]

The LobeHub documentation describes a similar Perplexity Ask MCP Server image (mcp/perplexity-ask) with configuration for PERPLEXITY_ASK_MODEL, PERPLEXITY_RESEARCH_MODEL, and PERPLEXITY_REASON_MODEL. Additional community MCP projects like samwang0723/mcp-perplexity exist, but mcp-server-perplexity is sufficient for claude-project integration.[^24][^21]

#### Community Packages and Rate Limiting

LlamaIndex, various price calculators, and blog posts document best practices for Sonar rate limiting and scaling, including respect for Retry-After headers and designing backoff strategies for 429 responses. For high-frequency pipelines, using async/streaming patterns and controlling max_tokens per request is key to staying within budgets.[^19][^20]

### Section 9 — Programmable Integration Architecture

Perplexity can be used as a programmable infrastructure component via Sonar API and MCP, fitting naturally into claude-project’s queue → research → synthesize loop.[^26][^7][^20][^19]

#### Authentication and Key Management

Sonar API keys are created from the Perplexity developer dashboard and used as Bearer tokens in Authorization headers. Keys should be stored in environment variables (PERPLEXITY_API_KEY) or secrets managers; some organizations group keys into API groups for usage tracking and access control, though public docs emphasize per-account keys more than group management.[^30][^2][^19]

There is no evidence of model-scoped keys; model access is determined by account permissions. Rotating keys follows the standard pattern: create a new key, deploy it, then revoke the old one.[^30]

#### Async Deep Research Pipeline

Programmable Deep Research uses the /v1/async/sonar endpoint with model set to sonar-deep-research. The client submits a request with messages, search configuration, and optional JSON mode, receives an async request object with id and status, and then polls or lists async results until completion.[^26][^7][^3]

The response contains a response field with a standard chat.completion-like object (choices, message, citations, search_results) and usage metrics and costs, which can be logged into research.db for auditing and budgeting.[^7][^3]

A claude-project pipeline might look like:
- Queue task .claude/queue/perplexity-research-*.md describes topic and constraints.
- Worker script calls Sonar async with model=sonar-deep-research and a composed prompt.
- Worker polls /v1/async/sonar until status=COMPLETED, then saves response.message.content and search_results into research.db.
- Subsequent Claude job reads the stored report and sources, then synthesizes or codes against them.

#### Handling Latency and Handoff

Deep Research jobs can take 2–4 minutes to complete, mirroring UI behavior. In claude-project, this argues for an asynchronous worker model rather than blocking a single Claude session; the pipeline should enqueue follow-up synthesis tasks only after research results are stored.[^26][^27]

For handoff, Claude prompts should concisely embed Perplexity’s findings and citations without dumping the entire report verbatim. A common pattern is:
- Pass a high-level summary plus an indexed list of key claims and associated URLs.
- Optionally attach the full report as a file or ENGRAM chunk and instruct Claude to reference it as needed.

#### Combining Perplexity, Claude, and Ollama

A hybrid architecture leveraging each system’s strengths might be:
- Perplexity Sonar/Deep Research: external web search, real-time data, multi-source research with citations.[^28][^20][^7]
- Claude (Haiku/Sonnet/Opus): reasoning, code generation, architecture design, execution within Claude Code.[^19]
- Ollama / local LLMs: token-heavy preprocessing (e.g., mass document chunking, local summarization), privacy-sensitive tasks, and cheap bulk operations.

Handoff patterns:
- Perplexity → Claude: send curated extracts with URLs and citations; Claude uses them as ground truth for reasoning.
- Claude → Perplexity: when Claude detects a need for fresh data, it calls the perplexity-ask MCP tool or a Sonar tool to fetch updated information.
- Claude/Ollama interplay: local models handle heavy context expansion or narrow summarization, feeding reduced context into Claude or Perplexity to minimize external token spend.

### Section 10 — Synthesis: Recommended Perplexity Role in claude-project

Given current capabilities and pricing, Perplexity is best positioned as the search and research backbone of claude-project rather than a replacement for Claude Code. Its strengths lie in web-grounded answers, Deep Research, and Computer’s agentic environment, while Claude excels at orchestrated coding, customizable tools, and fine-grained prompt and model control.[^20][^28][^7][^26]

Recommended roles:
- Use Perplexity Sonar and Deep Research via API for all tasks that require up-to-date information, citation-backed research, or multi-source synthesis.
- Use Claude for all code generation, architecture decisions, and internal pipeline logic, treating Perplexity outputs as external datasets.
- Use Ollama for bulk preprocessing and privacy-sensitive offline work, summarizing documents before they ever reach Perplexity or Claude.

Estimated costs: For a research-heavy solo workflow (e.g., 50–100 Deep Research runs/month plus daily Sonar queries), Sonar API spend is likely in the low tens of dollars per month, while Max subscription at $150–$200/month may be overkill unless Computer and Model Council are central to your workflow. For Dexter’s current ~$2/month Anthropic spend, adding modest Sonar usage is financially reasonable, while Max may be justified only if Deep Research caps on Pro are consistently exhausted.[^6][^1][^5][^28]

Operationally, the immediate next step is to install the mcp-server-perplexity MCP server via the claude mcp add command, verify the perplexity-ask tool in Claude Code, and then implement a queue worker that uses Sonar async for queued research jobs.

### Section 11 — Head-to-Head: Perplexity vs Claude

The mirrored vectors highlight where Perplexity and Claude differ and where each has an advantage for claude-project.

| Capability | Perplexity | Claude | Winner |
|---|---|---|---|
| Token / cost economics | Explicit per-token API costs + opaque subscription quotas; Deep Research has granular cost breakdown.[^28][^1][^3] | Pure token-based billing across tiers; clear per-model pricing and count_tokens for pre-flight estimation (from Claude research). | Claude for modeling, Perplexity for research-specific cost metrics |
| Session / usage limits | Subscription caps on Pro Searches, Deep Research, Labs; Max “unlimited” with fair-use constraints.[^4][^32][^5] | Clear message and token limits per tier with overage via API (from Claude research). | Claude for predictability, Perplexity Max for high research throughput |
| Sub-agent architecture | Computer + MCP, Custom Skills, Personal Computer, Model Council.[^25][^13][^36] | Claude Code + MCP, filesystem tools, ENGRAM (from Claude research). | Claude for code-centric pipelines, Perplexity for search-centric agents |
| Local inference bridging | Personal Computer (Mac mini) for always-on agents; MCP to local tools.[^10][^39][^12] | Native MCP filesystem and process tools to integrate with local LLMs and services. | Claude for DIY homelab/Ollama, Perplexity for managed Mac-based agent |
| Pre-flight cost estimation | Async Sonar usage includes cost fields but no separate count_tokens endpoint.[^3] | count_tokens endpoint and stable pricing for pre-flight cost estimates (from Claude research). | Claude |
| Package / SDK ecosystem | OpenAI-compatible; LlamaIndex, LiteLLM, MCP servers (mcp-server-perplexity, etc.).[^22][^19][^20] | Official SDKs, richer npm/PyPI ecosystem for Anthropic (from Claude research). | Slight Claude edge, but Perplexity strong where OpenAI-compatible clients are already used |
| Programmable interface | Sonar chat + async research, rich usage/cost metadata, search controls.[^2][^7][^3] | Anthropic Messages API with tools, streaming, function calling (from Claude research). | Rough parity; Perplexity ahead for search-grounded tasks |
| Context persistence | Spaces + Memory engine with 95% recall; project-like organization.[^14][^15][^16][^17] | Projects + ENGRAM with explicit context files and versioning (from Claude research). | Depends: Claude for explicit, git-tracked context; Perplexity for automatic personalization |
| Agentic capabilities | Computer, Custom Skills, Model Council, Personal Computer.[^13][^36][^27] | Claude Code environment, filesystem, arbitrary tools (from Claude research). | Claude for dev workflows; Perplexity for no-code/low-code agent workflows |

For claude-project, the evidence supports a complementary architecture: Perplexity is the search and research substrate, Claude is the orchestration and coding engine, and Ollama anchors local heavy-lift computation.

---

## References

1. [Perplexity API Pricing 2026: From $1/1M Tokens [4 Models] - Burnwise](https://www.burnwise.io/ai-pricing/perplexity) - Perplexity pricing starts at $1/1M tokens. Compare all 4 models with real costs. Updated January 202...

2. [Create Chat Completion - Perplexity API](https://docs.perplexity.ai/api-reference/sonar-post) - Generate a chat completion response for the given conversation.

3. [Create Async Chat Completion](https://docs.perplexity.ai/api-reference/async-sonar-post) - Submit an asynchronous chat completion request.

4. [Which Perplexity Subscription Plan is right for you?](https://www.perplexity.ai/help-center/en/articles/11187416-which-perplexity-subscription-plan-is-right-for-you) - Extended access to Pro Search · Limited amount Create files and apps queries every 30 days · Access ...

5. [Perplexity Users Rebel Over Sudden Usage Caps - AI CERTs News](https://www.aicerts.ai/news/perplexity-users-rebel-over-sudden-usage-caps/) - Few AI tools inspired fan loyalty faster than Perplexity’s Deep Research mode. However, many Perplex...

6. [Sonar Pro API Pricing 2026 - Costs, Performance & Providers](https://pricepertoken.com/pricing-page/model/perplexity-sonar-pro) - Sonar Pro pricing: $3.00/M input. Compare with 0 similar models, see benchmarks, and find the cheape...

7. [Create an Async Chat Completion (Sonar) - Perplexity Knowledge](https://www.withone.ai/knowledge/perplexity/conn_mod_def::GJ6CZhlw03k::e46CEqjNTEqKVz-hX2SWUQ)

8. [Perplexity Pro imposes low monthly cap on deep research - Facebook](https://www.facebook.com/groups/1711665766899082/posts/2011037000295289/) - Perplexity just launched a $200/month subscription. And the AI world is about to split in half. Whil...

9. [Otman MECHBAL GRACIA's Post - LinkedIn](https://www.linkedin.com/posts/otmanm_perplexity-pro-plan-limits-reduced-to-25-activity-7424789840598061056-tjWX) - Perplexity Pro plan limits reduced to 25 Deep Research runs, and 25 Create files and apps (Labs) per...

10. [Perplexity unveils Personal Computer, a 24/7 Mac mini-based agent ...](https://insights.marvin-42.com/articles/perplexity-unveils-personal-computer-a-247-mac-mini-based-agent-layer-for-local-work) - Perplexity said on March 11, 2026 that Personal Computer extends its Computer product with a continu...

11. [Perplexity just turned a Mac mini into a 24/7 AI employee ...](https://www.indiatoday.in/amp/technology/news/story/perplexity-just-turned-a-mac-mini-into-a-247-ai-employee-that-never-sleeps-2880767-2026-03-12) - Perplexity has unveiled a concept that could turn a Mac mini into an always-running AI system capabl...

12. [Perplexity's Personal Computer is a cloud-based AI agent running ...](https://9to5mac.com/2026/03/11/perplexitys-personal-computer-is-a-cloud-based-ai-agent-running-on-mac-mini/) - Apple’s Mac mini is back in the AI headlines. Last month, Perplexity released its own version of the...

13. [What We Shipped - March 6, 2026 - Perplexity Changelog](https://www.perplexity.ai/changelog/what-we-shipped---march-6-2026) - Custom Skills in Computer. Teach Perplexity Computer how to handle any task once, and it remembers f...

14. [Perplexity Changelog - upgraded Deep Research](https://www.perplexity.ai/changelog/what-we-shipped---february-6th-2026) - Perplexity now both creates richer memories and is more effective at recalling details from the past...

15. [Memory for Enterprise Organizations | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/13654357-memory-for-enterprise-organizations) - All memory data is encrypted. · Deleted memories may be retained for up to 30 days for safety, debug...

16. [Memory | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/10968016-memory) - Memory (sometimes referred to as Personal Search) is a feature that allows Perplexity to remember de...

17. [A student's guide to using Perplexity Spaces](https://www.perplexity.ai/hub/blog/a-student-s-guide-to-using-perplexity-spaces) - Perplexity Spaces is a tool that helps you organize, search, and create content from your course mat...

18. [Perplexity Releases Sonar - Berto Mill - Substack](https://bertovmill.substack.com/p/perplexity-releases-sonar) - What it means for businesses of all sizes

19. [Perplexity API Web Application...](https://zuplo.com/learning-center/perplexity-api) - Learn how to integrate the Perplexity API with real-time search and citations. Covers Sonar models, ...

20. [Perplexity | LlamaIndex OSS Documentation - LlamaParse](https://developers.llamaindex.ai/python/framework/integrations/llm/perplexity/)

21. [Perplexity Ask MCP Server | MCP Servers · LobeHub](https://lobehub.com/mcp/ppl-ai-perplexity-ask) - An MCP server implementation that integrates the Sonar API to provide Claude with unparalleled real-...

22. [mcp-server-perplexity on NPM](https://libraries.io/npm/mcp-server-perplexity) - Enhanced MCP server with comprehensive Perplexity API parameter support for advanced development ass...

23. [mcp-server-perplexity](https://www.npmjs.com/package/mcp-server-perplexity) - Enhanced MCP server with comprehensive Perplexity API parameter support for advanced development ass...

24. [MCP server for Perplexity.ai](https://github.com/samwang0723/mcp-perplexity) - MCP server for Perplexity.ai. Contribute to samwang0723/mcp-perplexity development by creating an ac...

25. [Perplexity MCP Serverdocs.perplexity.ai › docs › getting-started › integrations › mcp-server](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) - Connect AI assistants to Perplexity's search and reasoning capabilities using the Model Context Prot...

26. [New Async Mode for Sonar Deep Research! - Announcements](https://community.perplexity.ai/t/new-async-mode-for-sonar-deep-research/424) - We’re thrilled to announce a major enhancement to our Sonar Deep Research model - an asynchronous AP...

27. [Perplexity AI Tips and Tricks: 2026 Power User Guide](https://perplexityaimagazine.com/perplexity-hub/perplexity-ai-tips-tricks-2026-guide/) - Master Perplexity AI tips for Pro Search, slash commands, and multi-model research for developers an...

28. [Perplexity Pricing 2026: Pro $20/mo, Enterprise $40/user & Sonar ...](https://screenapp.io/blog/perplexity-pricing) - How much is Perplexity AI? Pro costs $20/month, Enterprise $40/user/month. Compare all Perplexity pl...

29. [Perplexity Pricing in 2026 for Individuals, Orgs & Developers - Finout](https://www.finout.io/blog/perplexity-pricing-in-2026) - Perplexity AI is a conversational search and answer engine that uses large language models (LLMs) to...

30. [Sonar API - Perplexity](https://docs.perplexity.ai/docs/sonar/quickstart) - Get started with Perplexity's Sonar API for web-grounded AI responses. Make your first API call in m...

31. [Perplexity¶](https://docs.llamaindex.ai/en/latest/examples/llm/perplexity/)

32. [Perplexity Subscription Plans 2026: Full Price & Features Comparison](https://www.glbgpt.com/hub/perplexity-subscription-plans/) - Confused about Perplexity pricing? This verified 2026 guide breaks down Perplexity Free vs Pro vs Ma...

33. [Perplexity Pro vs Max Features 2026: Ultimate Comparison](https://www.glbgpt.com/hub/perplexity-pro-vs-max-features-2026/) - Max provides unlimited queries, Labs projects, early feature access, and Comet AI, while Pro has lim...

34. [What Is Included in Perplexity Pro and Max Subscription? (2026 ...](https://www.glbgpt.com/hub/what-is-included-in-perplexity-pro-and-max-subscription-2026-complete-breakdown/) - Research Limits, Unlimited searches (no daily caps) ; Labs Projects, Unlimited Labs usage ; AI Model...

35. [Is Perplexity Max Worth $200...](https://www.glbgpt.com/hub/perplexity-price-in-2025/) - Compare Perplexity’s pricing and capabilities with other AI tools, and learn how its real-time, cita...

36. [How to use Computer Skills | Perplexity Help Center](https://www.perplexity.ai/help-center/en/articles/13914413-how-to-use-computer-skills) - Skills are reusable instruction sets that teach Perplexity Computer how to perform specific tasks. T...

37. [Perplexity's Personal Computer is a Mac mini running an AI OS](https://www.macworld.com/article/3086893/perplexitys-personal-computer-is-a-mac-mini-running-an-ai-os.html) - Macs are quietly becoming the AI agent PC of choice.

38. [9 INSANE Perplexity Computer Use Cases (do anything) - YouTube](https://www.youtube.com/watch?v=JTRCptpReaE) - ... Custom skills 8:28 - #5 Persistent memory 9:55 - #6 Data analysis + dashboards 11:41 - #7 Docume...

39. [Perplexity Personal Computer Runs AI Agents 24/7 on Mac Mini](https://www.creativeainews.com/blog/perplexity-personal-computer-mac-mini-agent/) - Perplexity launched Personal Computer at its Ask 2026 conference in San Francisco on March 11. The s...

40. [How to Use Perplexity Spaces: 1-Min Guide - Storylane](https://www.storylane.io/tutorials/how-to-use-perplexity-spaces) - On Perplexity's main dashboard, go to the left-side panel and click 'Spaces'. · After that, tap 'New...

