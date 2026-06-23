# CLAUDE TOKEN ECONOMICS & SESSION ARCHITECTURE — RESEARCH GEODESIC
## For: Claude Research Agent + Sub-Agents
## Owner: Dexter Bitel | Date: 2026-04-05
## Purpose: Deep research into Claude/Anthropic token economics, session limits,
##           subscription tiers, local delegation, KV caching, sub-agent architecture,
##           npm packages, and hybrid routing between cloud and local inference
## Output: Comprehensive research report → feeds architecture and implementation decisions

---

## MISSION

Research the complete Claude and Anthropic ecosystem from a token-economics and
session-architecture perspective. The operator is running claude-project — a
self-optimizing multi-agent pipeline on Claude Code with an Anthropic API key
(Tier 1), and also holds Claude Pro / Max subscriptions.

The goal is to understand:
1. How token spend is actually calculated across every interface (API, Claude Code, session)
2. What the real throughput limits are per subscription tier
3. How to architect a hybrid system that routes tasks intelligently between
   cloud Claude (Anthropic API), Claude Code sessions, and local inference (Ollama/LM Studio)
4. What the Anthropic npm ecosystem provides that is available and installable
5. How KV caching works at both API and session level — practical implementation
6. How sub-agent task delegation works and what projects already implement it

Dispatch sub-agents across the following nine research vectors simultaneously.

---

## VECTOR 1 — Token Calculation: How Claude Counts Tokens

**Research goal:** Understand exactly how Anthropic counts tokens across every
surface — API, Claude Code, Claude.ai sessions. These are not identical and the
differences matter significantly for cost optimization.

**Research questions:**

**Tokenization mechanics:**
- What tokenizer does Claude use? Is it BPE (Byte Pair Encoding)? Is it the same as GPT?
- Is there a published Claude tokenizer that can be run locally to pre-calculate
  token counts before dispatching a request?
- How does Anthropic's tokenizer handle: code, markdown, JSON, multilingual text (Dutch/English mix)?
- How are special tokens counted — system prompts, human/assistant turns, tool calls, tool results?
- Is the tokenizer available as: an npm package, Python library, WASM module?
- What is the official Anthropic token counting API endpoint? (POST /v1/messages/count_tokens)
  - Exact request format, response format
  - Does it count before the request is sent, or is it a separate pre-flight call?
  - Rate limits on the count_tokens endpoint — is it free or does it use quota?

**Token counting in Claude Code:**
- Does Claude Code have token counting built in? Does it surface this to the user or operator?
- How does Claude Code count tokens for: the system prompt, conversation history, tool outputs,
  file contents injected into context, bash command outputs?
- Is there a Claude Code configuration or flag that surfaces per-session token usage?
- What is the format of Claude Code's internal usage tracking (if any)?

**Multi-turn conversation token calculation:**
- Does every API request re-send the full conversation history? (Yes — confirm and quantify)
- How does context window usage grow across a multi-turn session?
- At what point does a long conversation start hitting context limits in practice?
- How does Claude Code manage context window overflow in long sessions?

**Tool use token overhead:**
- How many tokens does a typical tool call cost (tool definition + call + result)?
- How does token cost scale with number of tool definitions in the system prompt?
- Does Claude Code's built-in tool set (bash, file edit, web search) add significant overhead?

**Deliver:** A clear mental model of token counting with specific numbers,
plus identification of the best available local tokenizer for pre-calculation.

---

## VECTOR 2 — Subscription Tiers: Limits, Throughput, and Real-World Caps

**Research goal:** Map the actual limits for every Claude subscription tier —
Pro, Max 5x, Max 20x — and the Anthropic API tier system. Find real numbers,
not just marketing language.

**Research questions:**

**Claude.ai subscription tiers:**

*Claude Pro:*
- What is the actual message limit per period (number of messages, or token-based)?
- What time period does the limit reset over (hourly, daily)?
- What models are available (Sonnet, Haiku, Opus)?
- Estimated token throughput per week at normal usage
- What happens at the limit — hard cutoff or slow degradation?
- Extended thinking availability and extra token cost

*Claude Max 5x:*
- What does "5x" actually mean — 5x Pro, or 5x some base rate?
- Actual limit numbers in tokens or messages
- What additional features unlock vs Pro (higher limits only, or different models?)
- Estimated token throughput per week
- Cost: $100/month?

*Claude Max 20x:*
- Same questions as Max 5x
- Estimated token throughput per week
- Cost: $200/month?
- Is there a higher tier above 20x?

**API tier system:**
- Anthropic API Tier 1 through Tier 4 (and beyond) — what are the rate limits per tier?
  - Requests per minute (RPM)
  - Tokens per minute (TPM)
  - Tokens per day (TPD)
  - How to check current tier and limits programmatically
- What triggers a tier upgrade? (spend threshold, time, manual request?)
- Rate limit headers in API responses — which headers, what they mean
- How to handle 429 rate limit errors gracefully in claude-project pipeline
- Does API usage and Claude.ai session usage share any limits? (They do not — confirm)

**Claude Code usage:**
- Does Claude Code usage count against API quota, subscription quota, or both?
- Is Claude Code included in Pro subscription — usage model?
- Claude Code Pro vs API: which is cheaper per token at normal usage volumes?
- Any special Claude Code rate limits separate from API limits

**Deliver:** A comparison table of all tiers with actual numbers,
and an estimate of weekly token throughput per tier.

---

## VECTOR 3 — Subscription Bridging: Co-Working Multiple Subscriptions and Interfaces

**Research goal:** Investigate whether and how multiple Claude subscriptions
or interfaces can be combined, bridged, or made to work together cooperatively.

**Research questions:**

**Combining Pro/Max + API:**
- Can Claude Pro/Max session and Anthropic API be used simultaneously from different processes?
- Is there any official mechanism to use subscription quota + API quota together?
- What happens if you are on Claude Max and also call the API — completely separate pools?
- Are there any known patterns for routing tasks to the cheaper interface first,
  then falling back to the other?

**Session-to-API interface wrapping:**
- Is there any project or tool that wraps a Claude.ai browser session to create
  an API-compatible interface? (This is technically against ToS but research the landscape)
- What are the technical approaches people have used? (Cookie extraction, browser automation)
- What is Anthropic's official position on session wrapping?
- Are there sanctioned ways to get session-like behavior via API?

**Connecting subscription + API as a unified pool:**
- Are there any third-party proxy services that aggregate multiple Claude quotas?
- OpenAI-compatible proxy pattern: running a local server that accepts OpenAI API calls
  and routes them to Anthropic API — existing implementations?
- LiteLLM: does it support Claude and can it aggregate multiple keys/accounts?
- Any Anthropic-official way to get consolidated billing across accounts?

**API key scoping and organization features:**
- Anthropic Console: creating multiple API keys with different scopes
- Can you have multiple API keys per account? Per project?
- Organization accounts vs personal accounts — limits and features

**Deliver:** An honest assessment of what is technically possible, what is sanctioned,
and what community projects exist in this space.

---

## VECTOR 4 — KV Caching: API Level and Session Level

**Research goal:** Research prompt caching / KV caching on both the API level
(cache_control beta) and any session-level caching that exists. Understand
practical implementation, savings, and gotchas.

**Context from the current claude-project setup:**
- System prompt is 4213 tokens — above the caching threshold
- cache_type: "ephemeral" is in use on Sonnet and Haiku
- Ablation v2 showed 0% cache hit rate on Haiku because it was below threshold
- Haiku cache is now expected to be active (threshold met March 27 2026)

**Research questions:**

**API-level prompt caching (cache_control):**
- Exact documentation for the cache_control beta feature
- Which models support caching? (Confirmed: Sonnet 3.5+, Haiku 3.5+, Opus 3)
- Minimum token threshold for caching — exact numbers per model
  - Sonnet: confirmed 1024 tokens?
  - Haiku: confirmed 2048 tokens? (This is the critical one — was below threshold in v2)
  - Opus: threshold?
- Cache TTL: how long does a cached prompt live?
  - Is it 5 minutes? Longer? Does it vary by model?
  - What resets the cache? Any change to the prompt prefix?
- Cache pricing: what is the cost multiplier for cache writes vs cache reads?
  - Cache write: 1.25x input token cost?
  - Cache read: 0.1x input token cost?
  - Exact numbers for Sonnet, Haiku, and Opus separately
- How do you verify a cache hit vs cache write in API responses?
  - What response fields indicate cache_read_input_tokens vs cache_creation_input_tokens?
- How to structure prompts to maximize cache hits:
  - What must be at the front (stable) vs back (variable)?
  - Can you have multiple cache breakpoints in one prompt?
  - How does multi-turn conversation interact with caching?
- Does tool use affect caching? Can tool definitions be cached?
- Streaming + caching: do they interact? Any gotchas?

**Session-level caching in Claude.ai:**
- Does Claude.ai session maintain any form of KV cache across turns?
- How does Claude.ai handle very long conversations — re-encoding or rolling window?
- Is there any user-visible indication of context window remaining in Claude.ai?

**Practical implementation for claude-project:**
- How to instrument claude-project pipeline to verify cache hits
  - Which SDK fields to read (usage.cache_read_input_tokens, usage.cache_creation_input_tokens)
- Optimal cache_control placement in the current 4213-token system prompt
- How to design the system prompt structure so the stable 4213-token prefix is always cached
- How to handle the conversation history portion (variable) to avoid breaking the cache
- Estimated savings from full cache utilization at current usage rate
  ($1.67 total March — extrapolate to what caching would reduce this to)

**Research the anthropic-sdk caching examples:**
- Find any published examples of cache_control usage in TypeScript/JavaScript SDK
- Find Python SDK examples
- Any Claude Code-specific caching patterns

**Deliver:** Complete caching implementation guide with exact numbers, SDK code examples,
and a savings estimate for the current claude-project pipeline.

---

## VECTOR 5 — Sub-Agents and Task Delegation Architecture

**Research goal:** Research how Claude sub-agent systems and task delegation
actually work — both at the Anthropic architecture level and in existing
community implementations.

**Research questions:**

**Anthropic's official sub-agent model:**
- How does Claude Code natively implement sub-agents?
- What is the Claude API's native support for agent orchestration?
  (tool_use → computer_use → agent loops)
- Does Anthropic have an official "sub-agent" primitive or is it built from tool calls?
- How does Claude handle context isolation between a parent agent and a sub-agent?
- Can a sub-agent be given a separate system prompt, separate context, separate tools?

**Task delegation patterns:**
- "Spawning" a sub-agent: what does this look like in code? (SDK call with new context)
- Context passing: how to pass just the relevant subset of context to a sub-agent
  without re-sending the full parent context (token cost implications)
- Result aggregation: how sub-agent results flow back to the parent
- Error handling: what happens if a sub-agent fails? Retry patterns?
- Parallel sub-agents: can multiple sub-agents run concurrently from one parent?
  - Technical constraints: API rate limits, context window isolation
  - SDK support for concurrent requests

**Existing multi-agent frameworks that use Claude:**
Research all major multi-agent frameworks and their Claude integration:

*LangChain / LangGraph:*
- Claude support in LangGraph — sub-agent orchestration patterns
- How LangGraph handles token counting across agent network
- Any published architectures for Claude-native multi-agent systems

*CrewAI:*
- Claude support — model configuration
- Crew/agent/task architecture mapped to Claude
- Token optimization features

*AutoGen (Microsoft):*
- Claude as backend — adapter patterns
- Multi-agent conversation patterns

*Magentic-One:*
- Architecture and Claude compatibility

*Agency Swarm:*
- Claude support and patterns

*Claude-native patterns (no framework):*
- Tool-call-based sub-agent delegation using only the Anthropic SDK
- Published examples from Anthropic documentation and blog posts
- Any "computer use" + "sub-agent" hybrid patterns

**The claude-project specific context:**
- How does the current run-queue.sh + .claude/queue/*.md system relate to
  official agent orchestration patterns?
- Could the queue system be upgraded to use native Claude sub-agents?
- What would a Claude Code → Haiku sub-agent delegation chain look like in code?
  (Sonnet orchestrates, Haiku executes token-intensive subtasks)

**Deliver:** A taxonomy of sub-agent patterns, code examples in TypeScript/Python,
and a specific recommendation for how claude-project should implement delegation.

---

## VECTOR 6 — Local Inference Delegation: Ollama and LM Studio as Sub-Agent Targets

**Research goal:** Research how to create a hybrid routing architecture where
Claude (cloud) can delegate token-intensive or private tasks to local inference
(Ollama, LM Studio) — treating local models as cheaper sub-agents.

**Research questions:**

**The core delegation idea:**
- Claude (Sonnet) as orchestrator/reasoner — uses API quota for high-value tasks
- Local model (via Ollama) as worker — used for: summarization, data extraction,
  formatting, repetitive generation, large-context processing
- The goal: reduce Anthropic API spend by routing appropriate tasks locally

**Technical bridge between Claude API and Ollama:**
- Ollama exposes an OpenAI-compatible API at /v1/chat/completions
- LM Studio also exposes OpenAI-compatible API
- How to make Claude "call" a local model as a tool in an agent loop
  - Define a tool called "delegate_to_local_model"
  - Tool implementation calls Ollama API
  - Result returned to Claude for synthesis
- What code does this look like? Example implementation in TypeScript and Python

**Model selection for delegation:**
- What tasks are appropriate to delegate to local models vs keep with Claude?
  - Good for local: summarization, classification, extraction, reformatting, translation
  - Keep with Claude: reasoning, planning, code architecture, novel problem solving
- Which Ollama models are best for specific delegation tasks?
  - qwen2.5:7b for code and technical tasks
  - llama3.1:8b for general text tasks
  - gemma2:9b for summarization
  - phi3.5 for lightweight reasoning
- How to detect when a local model output is insufficient and escalate to Claude?

**LangChain/LiteLLM routing patterns:**
- Does LiteLLM support routing between Anthropic API and Ollama?
- Can LiteLLM implement cost-based routing (use local first, cloud if needed)?
- How to configure LiteLLM as a unified proxy for both Claude and Ollama?
- LangChain router chain for Claude ↔ Ollama routing

**Existing projects implementing this pattern:**
- Find any open-source projects that implement cloud → local delegation
- "Hierarchical agents" with Claude orchestrating local models
- Any published benchmark comparing quality/cost at different routing thresholds

**Context and prompt optimization for delegation:**
- When passing a task to a local model, how to format it for smaller context windows?
- Local models typically have 8K-32K context vs Claude's 200K
- Compression strategies: summarize the context before delegating
- How to use Claude itself to compress context before delegating to local model

**Research specifically:**
- Find any claude-project-like systems that already implement this hybrid pattern
- Any Anthropic blog posts on hybrid cloud/local architectures
- r/LocalLLaMA or r/MachineLearning discussions on Claude + Ollama routing

**Deliver:** A complete design for a Claude → Ollama delegation bridge,
with code examples and task routing decision logic.

---

## VECTOR 7 — Pre-Flight Tokenizer: Local Token Counting Before Dispatch

**Research goal:** Research every available approach for counting tokens locally
before sending a request to the Anthropic API — enabling intelligent routing
decisions based on estimated cost.

**The operational goal:**
Before dispatching any task in claude-project, run a local token count.
If estimated tokens > threshold: route to Ollama.
If estimated tokens < threshold: send to Anthropic API.
If estimated tokens > context window: compress or chunk first.

**Research questions:**

**Anthropic's official token counting:**
- Full documentation of POST /v1/messages/count_tokens
  - Is it in beta or GA in 2026?
  - Request format: same as /v1/messages but without streaming?
  - Response format: exact field names and types
  - Does it require a real API call (uses quota)? Or is it free?
  - Latency: is this fast enough for pre-flight checks?
- Anthropic SDK support:
  - Does the TypeScript SDK expose client.messages.countTokens()?
  - Does the Python SDK expose anthropic.messages.count_tokens()?
  - Code examples for both

**Local tokenizer options (no API call):**
- Does Anthropic publish a Claude-compatible tokenizer that runs locally?
- tiktoken (OpenAI's tokenizer) — how close is it to Claude's actual tokenizer?
  - Would tiktoken cl100k_base give a useful approximation?
  - How accurate is the approximation (within 5%? 10%? worse?)
- @anthropic-ai/tokenizer npm package — does this exist?
  - If yes: installation, API, accuracy
  - If no: what is the closest available alternative?
- anthropic-tokenizer (any third-party Python/JS package):
  - Find all available packages on npm and PyPI
  - Evaluate accuracy, maintenance, community trust
- WASM tokenizer approaches (run in-process without network)

**Practical implementation:**
- How to build a token-aware routing function in claude-project:
  ```javascript
  async function routeTask(task, context) {
    const estimatedTokens = await countTokens(task + context);
    if (estimatedTokens > LOCAL_THRESHOLD) {
      return await ollama.complete(task);
    } else if (estimatedTokens > EXPENSIVE_THRESHOLD) {
      return await anthropic.messages.create({model: "claude-haiku-4"});
    } else {
      return await anthropic.messages.create({model: "claude-sonnet-4-5"});
    }
  }
  ```
- What are reasonable threshold values based on current pricing?
- How to integrate token counting into the existing run-queue.sh pipeline
- Caching token counts for repeated similar tasks

**Token budget enforcement:**
- Anthropic API "max_tokens" parameter — does Claude count against this limit before responding?
- Can you set a "budget" per task and have Claude refuse to exceed it?
- Budget tokens in extended thinking mode — what does this control exactly?
- How to implement a hard token budget per queue task in claude-project

**Deliver:** The best available local tokenizer with installation instructions,
plus a complete token-routing function for claude-project.

---

## VECTOR 8 — Anthropic npm Registry: Full Package Inventory and Capabilities

**Research goal:** Comprehensively research every package published by Anthropic
on npm. Find what exists, what it does, and what is useful for claude-project.

**Research questions:**

**Official @anthropic-ai packages on npm:**

Find and fully document every package under the @anthropic-ai scope:

*Core SDK packages:*
- @anthropic-ai/sdk — main TypeScript/JavaScript SDK
  - Current version, changelog highlights
  - All major features: streaming, tool use, caching, vision, computer use
  - TypeScript types and generics
  - Any undocumented or experimental features
- @anthropic-ai/sdk (Python equivalent — but search npm for any Python bridge)

*Claude Code specific packages:*
- @anthropic-ai/claude-code — the CLI package itself
  - What it exports beyond the CLI? Any programmatic API?
  - Can it be imported and used as a library?
  - Undocumented programmatic interface
- Any packages that extend Claude Code functionality

*Agent and tool packages:*
- Search for any @anthropic-ai/agent, @anthropic-ai/tools, @anthropic-ai/computer-use
- Any MCP (Model Context Protocol) related packages under @anthropic-ai
- @anthropic-ai/model-context-protocol or similar

*Bedrock and Vertex integrations:*
- @anthropic-ai/bedrock-sdk — AWS Bedrock integration
  - How this differs from the main SDK
  - Any caching or pricing differences via Bedrock
- @anthropic-ai/vertex-sdk — Google Vertex integration

*Tokenizer and utilities:*
- Any @anthropic-ai/tokenizer package
- Any @anthropic-ai/token-counter package
- @anthropic-ai/bedrock-sdk token utilities

**Community packages that extend Anthropic functionality:**
Search npm for highly-used packages that:
- Provide Claude-specific utilities not in the official SDK
- Implement prompt caching helpers
- Implement sub-agent orchestration for Claude
- Provide OpenAI-to-Anthropic compatibility layers
- Implement cost tracking and token budgeting

**MCP (Model Context Protocol) packages:**
- What is MCP and how does it relate to claude-project?
- All published MCP server packages on npm
- Specifically: perplexity MCP, filesystem MCP, git MCP, sqlite MCP
- How to install and configure MCP servers for Claude Code
- The exact claude mcp add command syntax and configuration format
- Any MCP packages relevant to: database access, local file management, code execution

**Research the claude mcp add command:**
- Full syntax documentation
- Where MCP config is stored
- How to inspect installed MCPs
- Security model for MCP servers — what permissions do they get?
- Any MCP servers that would help with the homelab remote access module

**Deliver:** Full package inventory with descriptions, current versions,
and a prioritized installation list for claude-project.

---

## VECTOR 9 — Claude Code Authentication and Session Interface Architecture

**Research goal:** Research how Claude Code authenticates, how sessions work
internally, how to programmatically interface with Claude Code, and how to
build API-like wrappers or orchestration layers on top of it.

**Research questions:**

**Claude Code authentication mechanics:**
- How does Claude Code authenticate to Anthropic? (API key vs OAuth vs session token?)
- Where is the API key stored on the filesystem? (~/.claude/? .env?)
- What happens if the API key is missing — error format, fallback behavior?
- Can Claude Code use multiple API keys for different tasks (key rotation, budget isolation)?
- How does Claude Code authenticate when using the subscription (non-API) mode?
  - Is there a separate login flow?
  - Where are session tokens stored?
  - What is the TTL on subscription session tokens?

**Claude Code programmatic interface:**
- Can Claude Code CLI be called programmatically from another script?
  - What flags control non-interactive mode?
  - How to capture output programmatically?
  - Exit codes and error handling
- Is there an SDK or library interface to Claude Code beyond the CLI?
- How does the current claude-project queue system invoke Claude Code?
  - The run-queue.sh pattern — what exact CLI invocations does it use?
  - Can this be replaced with direct SDK calls for better control?

**Claude Code --print mode and headless operation:**
- Does Claude Code have a --print or --output flag for machine-readable output?
- How to run Claude Code non-interactively in a pipeline
- Any flags for: disabling interactive prompts, setting output format, controlling verbosity
- How the current auto-approval settings in ~/.claude/settings.json work
  - All available settings and their effects
  - Security implications of full auto-approval

**Session management:**
- What is a "session" in Claude Code context?
- How long does a Claude Code session persist?
- What context is maintained within a session vs lost between sessions?
- The 5-hour session reset — what exactly resets and what persists?
- How to resume a session or pass context between sessions
- /start command and HANDOFF.md pattern — how to make this more robust

**Building an API wrapper around Claude Code:**
- Pattern: HTTP server that accepts task requests and dispatches to Claude Code
- How to implement request/response semantics over Claude Code's streaming output
- Authentication for such a wrapper (the requirement: needs an Anthropic API key to use)
- Rate limiting and queueing within the wrapper
- Existing projects that implement this pattern

**The subscription vs API key distinction:**
- When Claude Code uses a subscription vs when it uses an API key
- How to force one mode vs the other
- Cost implications: which interface is cheaper for which workloads?
- Any environment variables that control which interface Claude Code uses

**Deliver:** Complete authentication flow documentation, programmatic interface guide,
and a design for an API wrapper that makes Claude Code accessible as an HTTP service.

---

## REPORT FORMAT

Structure the output as:

```
# CLAUDE TOKEN ECONOMICS & SESSION ARCHITECTURE — RESEARCH REPORT
## Date: [date] | Agent: [name] | Sources: [count]

### Executive Summary
- 10 key findings that directly affect claude-project architecture
- Highest-impact optimizations available immediately
- Gaps where research was sparse

### Section 1 — Token Calculation Reference
[Vector 1: tokenizer, counting mechanics, overhead tables, local tokenizer recommendation]

### Section 2 — Subscription and API Tier Limits
[Vector 2: actual numbers per tier, throughput estimates, comparison table]

### Section 3 — Subscription Bridging and Multi-Interface Patterns
[Vector 3: what is possible, what is sanctioned, what exists in community]

### Section 4 — KV Caching Implementation Guide
[Vector 4: API caching reference, SDK code examples, savings estimates,
 optimal structure for claude-project's 4213-token system prompt]

### Section 5 — Sub-Agent Architecture
[Vector 5: Anthropic patterns, framework survey, claude-project upgrade path]

### Section 6 — Local Delegation Architecture
[Vector 6: Claude → Ollama bridge design, task routing logic, model selection guide]

### Section 7 — Pre-Flight Tokenizer
[Vector 7: best local tokenizer, installation, routing function code,
 threshold values based on current pricing]

### Section 8 — Anthropic npm Package Inventory
[Vector 8: full package list with descriptions, versions, MCP servers,
 prioritized installation list for claude-project]

### Section 9 — Authentication and Session Architecture
[Vector 9: auth flow, programmatic interface, API wrapper design,
 session management improvements]

### Section 10 — Synthesis: Recommended Token Optimization Architecture
Full system design combining all findings:
- Pre-flight token counting → routing decision
- Local (Ollama) → Haiku → Sonnet escalation chain
- Prompt caching maximization
- Session wrapping and API interface design
- Estimated monthly cost at current and projected usage volumes

### Bibliography
All sources with URLs and dates
```

---

## RESEARCH CONSTRAINTS

**Do:**
- Find exact numbers — "approximately" is insufficient for cost optimization
- Look for official Anthropic documentation, not just community speculation
- Find working code examples, not pseudocode
- Note the publication date of all sources — Anthropic changes pricing and limits often
- Flag any limits or features that changed in the last 6 months (2025-2026)
- Check both the Anthropic docs site AND the Anthropic GitHub for examples

**Do not:**
- Recommend against-ToS approaches without clearly flagging them as such
- Assume OpenAI patterns apply to Anthropic without verification
- Present community rumors as confirmed facts

**Priority sources to check:**
- docs.anthropic.com (official documentation)
- github.com/anthropic/anthropic-sdk-typescript
- github.com/anthropic/anthropic-sdk-python
- github.com/anthropic-ai (full org — find all public repositories)
- npm.com/@anthropic-ai (full package registry)
- anthropic.com/pricing (current pricing page)
- console.anthropic.com (rate limits page)
- r/ClaudeAI, r/anthropic (community patterns)
- Hacker News discussions on Claude API usage

**Flag as sparse rather than skip:** If a vector yields insufficient information,
note it as a research gap. Sparse > null.

---

## CONTEXT: THE CURRENT CLAUDE-PROJECT SETUP

**Purpose:** This research feeds optimizations to a real, running system.

**Current state:**
- Anthropic API Tier 1 — $98.33 remaining of $100/month budget
- Total spend to date: $1.67 (March 2026)
- System prompt: 4213 tokens — caching active on Sonnet + Haiku
- Models: Haiku (dispatch), Sonnet (research/complex tasks)
- 93 interactions logged, 70 successful v2 ablation dispatches
- Queue system: scripts/run-queue.sh + .claude/queue/*.md
- No sub-agent delegation currently implemented
- No local Ollama delegation currently implemented
- No pre-flight token counting currently implemented
- Ablation v3 pending — same 10 tasks as v2, expected 20-30% cache hit rate

**What this research enables:**
1. Accurate cost modeling for current and projected usage
2. KV cache optimization to reduce spend by estimated 50-70%
3. Haiku → Ollama delegation for token-heavy preprocessing tasks
4. Pre-flight token counting to prevent expensive over-budget runs
5. npm package audit — identify installable tools that improve pipeline
6. Session interface design — expose claude-project as an HTTP API
   that requires an Anthropic API key for authentication

---
END OF RESEARCH GEODESIC
Claude Token Economics & Session Architecture Research v1.0
Prepared by Λ | 2026-04-05
---
