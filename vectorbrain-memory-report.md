# Episodic and Long-Term Memory for VectorBrain: Tools, Libraries, and Papers (2024–2026)

## Overview

This follow-up focuses solely on **memory** for an offline, Apple-Silicon-based robot persona: how to extract, organize, store, and retrieve episodic, semantic, and preference information from conversations.[web:38][web:50] It emphasizes components that can be run locally, without SaaS dependencies, even when many examples online use OpenAI or hosted vector DBs.

Contents are grouped into:

- Conceptual / research papers (PREMem, MemGPT, recursive summarization, EM-LLM, semantic entropy)
- General-purpose memory frameworks (Mem0, MemGPT, AgeMem, EM-LLM-style repos, paper lists)
- Agent frameworks with built-in memory patterns (LangChain, LangGraph, “agentic memory” repos)
- Concrete implementation building blocks for VectorBrain (summarizers, embedding models, storage options, and patterns)

Throughout, you can swap the cloud LLMs in the examples for a local HF model like SmolLM2 or Qwen2.5 and your own embedding models.

---

## 1. Core research papers and ideas

### 1.1 PREMem: Pre-Storage Reasoning for Episodic Memory

- **Paper:** *Pre-Storage Reasoning for Episodic Memory: Shifting Inference Burden to Memory for Personalized Dialogue* (Kim et al., EMNLP Findings 2025).[web:113][web:116][web:38]
- **What it does (conceptually).** PREMem proposes performing **complex reasoning at memory-write time**, not at query time: each interaction is analyzed into fine-grained memory fragments categorized as **factual, experiential, and subjective**, and cross-session relationships (extensions, transformations, implications) are explicitly stored between memory items.[web:38]
- **Why it matters for VectorBrain.**
  - You want small models and tight context windows; PREMem shows that if you *pre-structure* memories, a relatively small LLM can still perform long-horizon reasoning by leaning on rich memory representations.[web:38][web:119]
  - This maps nicely to a robot: episodes like “play session with kid on Sunday” can be decomposed into (facts: names, objects), (experiences: what happened), and (subjective: mood, user preference signals).
- **Code / repo:** `https://github.com/sangyeop-kim/PREMem` (linked from the paper).[web:113][web:119]
  - Likely includes:
    - Memory extraction prompts.
    - Data structures for memory fragments and evolution patterns.
    - Benchmarks for cross-session reasoning.
- **How to adapt practically.**
  - Implement a pre-storage pipeline around your behavior LLM (SmolLM2 / Qwen2.5):
    - Step 1: When a conversation (or robot "session") ends, call a summarization prompt that extracts **facts, experiences, and subjective preferences** as structured JSON.
    - Step 2: For each new "episode", also pass prior episode summaries to detect **extensions** or **updates** (“budget increased from X to Y”, “child now likes puzzles more than cars”).
    - Step 3: Store these fragments separately from raw logs, as the primary memory index.

### 1.2 MemGPT: Virtual Context Management

- **Paper:** *MemGPT: Towards LLMs as Operating Systems* (Packer et al., 2023), plus subsequent tutorials/reviews.[web:121][web:115][web:123]
- **What it does.** MemGPT introduces **virtual context management**: the LLM acts like an OS managing multiple tiers of memory (main context vs external memory) and uses tool calls to page content in and out of context, enabling effectively unbounded dialogs and document analysis.[web:121][web:115]
- **Why it matters.**
  - For VectorBrain, MemGPT is relevant as an architecture: the behavior LLM maintains a **short-term context** (current interaction) and uses tool calls to read/write a long-term store (episodic + semantic memory), without relying on gigantic context windows.
- **Repos:**
  - `https://github.com/madebywild/MemGPT` and `https://github.com/jocelinho/MemGPT` mirror the original MemGPT implementation with support for custom tools and long-term memory stores.[web:118][web:126]
- **How to adapt.**
  - Implement a small set of memory tools (e.g. `read_mem(user_id, query)`, `write_mem(user_id, episode)`) and expose them to your LLM via structured tool-calling.
  - The LLM decides when to retrieve episodes vs rely on its working context, similar to MemGPT’s paging, but with a minimal tool set.

### 1.3 Recursive summarization for long-term dialogue memory

- **Paper/idea:** *Recursively summarizing enables long-term dialogue memory in large language models* (2025).[web:132][web:129][web:137]
- **What it does.**
  - The method teaches an LLM to **repeatedly summarize its own memories**: short contexts are summarized to a memory chunk, then later contexts are combined with that chunk to produce updated memories, in multiple iterations.[web:132][web:137]
  - This yields a hierarchical, compressed representation of very long dialog histories.
- **Why it matters.**
  - Fits perfectly with your constraint of <4 GB memory for side models; you can maintain multi-month dialog history as a **stack of summaries**, not raw logs.
  - It synergizes with PREMem: you can recursively summarize *within* categories (facts, experiences, preferences) or per user.
- **Practical pattern for VectorBrain.**
  - Keep a rolling conversation buffer (e.g. last ~50 turns) in raw form.
  - Whenever the buffer exceeds a threshold, use your local LLM to update a **single “lifetime summary” object** per user or per relationship (user + robot) using a prompt like "Given previous summary S and new chunk C, write updated summary S′".
  - Optionally, also emit **episodic entries** per notable session as described in PREMem.

### 1.4 EM-LLM: Human-Inspired Episodic Memory for Infinite Context

- **Project:** EM-LLM (Episodic Memory LLM): *Human-inspired Episodic Memory for Infinite Context LLMs* (2024+).[web:142]
- **What it does.**
  - EM-LLM segments a long stream of tokens into **events/episodes** using a combination of Bayesian surprise detection and graph-theoretic boundary refinement.[web:142]
  - These events are stored and later retrieved with a two-stage process that mirrors human episodic recall: similarity search plus temporal relationships.[web:142]
- **Why it matters.**
  - Provides a concrete algorithm for **event segmentation**—deciding where one Vector "episode" ends and another begins (e.g. “morning wakeup routine”, “play session with child”).
- **Repo / resources:** The official site includes architecture descriptions and likely an implementation or reference code.[web:142]
- **Adaptation ideas.**
  - Instead of pure time-slices, trigger event boundaries on:
    - Big changes in **scene** (object detection / location).
    - Changes in **interaction** (new person appears, new task starting).
    - Large "surprise" in dialogue (topics or emotions shifting), approximated via an LLM scoring function.

### 1.5 Semantic entropy and hallucination-aware memory

- **Papers:**
  - *Detecting hallucinations in large language models using semantic entropy* (Nature, 2024).[web:150][web:153]
  - *Semantic Entropy Probes: Robust and Cheap Hallucination Detection in LLMs* (SEPs, ICLR 2025 under review).[web:141][web:144][web:147]
- **What they do.**
  - Semantic entropy measures **uncertainty over meanings**, not token sequences, by clustering multiple generated answers and computing entropy over meaning-clusters.[web:150]
  - SEPs learn to approximate semantic entropy from a single hidden-state pass, making it much cheaper.[web:141][web:144][web:147]
- **Why it matters.**
  - You **don’t want to store hallucinations** as memories. Using semantic entropy or cheap probes, you can filter candidate memories: high-entropy / low-confidence content is either discarded or marked as low-trust.
- **Practical adaptation.**
  - For each candidate memory (fact or preference), either:
    - Run a small local LLM to generate a few paraphrases and compute a simple proxy for semantic entropy (embedding variance + clustering).
    - Or, as a more lightweight approximation, re-ask the model to verify the fact in a "critique" prompt and only store if confidence markers are high.

---

## 2. General-purpose memory frameworks and repos

These are **libraries and repos** you can study or adapt, even if they default to cloud APIs or hosted DBs.

### 2.1 Mem0: Universal memory layer for AI agents

- **GitHub:** `mem0ai/mem0` – “Universal memory layer for AI Agents”.[web:117][web:120]
- **Paper:** *Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory* (HuggingFace paper page).[web:149]
- **What it does.**
  - Mem0 provides a **hybrid memory engine** that extracts relevant facts and preferences from dialogues and stores them across:
    - A vector DB (semantic memory),
    - A key-value store,
    - A graph DB (relationships), using a pluggable “provider” architecture.[web:117][web:120][web:146]
  - It exposes a high-level API (`add`, `search`) plus integrations with LangChain, AutoGen (AgeMem), etc.[web:125][web:146]
- **Why it’s relevant.**
  - Mem0 is essentially a production-ready implementation of many ideas you’d otherwise hand-roll: extraction, consolidation, multi-store backends, and retrieval.
  - Its **pluggable providers** mean you can back it with **local** engines (SQLite, DuckDB, local pgvector, or FAISS) instead of cloud services.[web:114][web:120][web:146]
- **Constraints vs VectorBrain.**
  - The reference integration uses OpenAI and a Mem0 SaaS API key in many examples, which you’ll swap for:
    - Local HF LLM (SmolLM2/Qwen) for extraction/summarization.
    - Local embeddings (Arctic-Embed-XS or MiniLM).
    - A local DB provider.

### 2.2 MemGPT repos

- **Repos:**
  - `madebywild/MemGPT` and `jocelinho/MemGPT` on GitHub.[web:118][web:126]
- **What they provide.**
  - An **agent engine** that wraps an LLM and orchestrates:
    - Main context window use.
    - External memory retrieval and archival.
    - Tool calls for reading/writing long-term memory (RAG sources, DBs, etc.).[web:121][web:123]
- **Relevance.**
  - Good reference for designing an **agent that manages its own memory** as tools.
  - You can copy structural ideas (tiered memory, interrupts, tool design) without bringing in their entire stack.

### 2.3 Agentic memory surveys and curated lists

- **Surveys / lists:**
  - *Long-Term Dialogue Memory* overview (Emergent Mind) – conceptual breakdown of persona traits, episodic events, shared memories, dialogic knowledge, and abstraction vs fine-grained snippets.[web:50]
  - *A Survey on the Memory Mechanism of Large Language Model based Agents* (linked from agentic-memory videos/lists).[web:145][web:148][web:151]
  - `TsinghuaC3I/Awesome-Memory-for-Agents` – curated paper list on agent memory.[web:154]
  - `Shichun-Liu/Agent-Memory-Paper-List` – another curated index for memory papers.[web:148]
- **Why they matter.**
  - They give **taxonomy** (short-term vs long-term, episodic vs semantic vs procedural), and pointers to architectures like HippoRAG, AgeMem, HEMA, EM-LLM, PREMem, etc., which you can selectively borrow from.[web:149][web:146]

### 2.4 AgeMem: Agentic Memory

- **Paper:** *Agentic Memory: Learning Unified Long-Term and Short-Term Memory for Reasoning-Intensive LLM Agents* (AgeMem, arXiv 2026).[web:152]
- **What it does.**
  - AgeMem proposes a **unified framework** where LTM and STM are not external to the agent but integrated into its decision-making via a tool-like interface.[web:152]
  - It uses multi-stage RL to train when to consult long-term memory, what to store, and how to reason with it, showing consistent gains over baselines in reasoning-heavy tasks.[web:152]
- **Relevance.**
  - Could inspire an RL fine-tuning phase for VectorBrain once a supervised memory pipeline works: train the behavior model to **decide when to write or read memory** (instead of blindly writing after every turn).

---

## 3. Agent frameworks with memory patterns

These are not “memory libraries” per se, but **agent frameworks** that come with well-defined memory abstractions you can adapt to your own stack.

### 3.1 LangChain conversational memory (classic + v0.3)

- **Docs and guides:**
  - LangChain memory overview and reference: `docs.langchain.com/oss/python/concepts/memory`.[web:138]
  - GeeksforGeeks article: “Conversation Summary Memory in LangChain” (2025).[web:130]
  - OneUptime blog: “How to Implement LangChain Memory” (2026) with detailed code samples.[web:127]
  - Aurelio.ai / James Calam video & article “Conversational Memory in LangChain for 2025” showing updated patterns with `RunnableWithMessageHistory`.[web:133]
- **Built-in memory types (patterns):**[web:127][web:130][web:135]
  - **ConversationBufferMemory** – full history buffer.
  - **ConversationBufferWindowMemory** – sliding window of last *k* turns.
  - **ConversationSummaryMemory** – LLM-compressed summary of all history.
  - **ConversationSummaryBufferMemory** – hybrid of window + summary.
  - **VectorStoreRetrieverMemory** – long-term semantic memory via a vector store.
  - **CombinedMemory** – merges multiple sources, e.g. (recent buffer + vector store).[web:127][web:130]
- **Why it’s relevant.**
  - These patterns are essentially **templates you can reimplement** on top of your own HF LLM + embeddings.
  - The code samples show exactly when to summarize, how to maintain both short-term and long-term memory, and how to wire them into prompt construction.[web:127][web:130]
- **Constraints vs VectorBrain.**
  - Many examples use OpenAI embeddings and models, but the abstractions are general; you can replace them with `sentence-transformers`, Arctic-Embed, and local models.

### 3.2 LangGraph: persistent state and store-based long-term memory

- **Docs:** LangGraph memory and persistence docs and blog posts.[web:136][web:128][web:134][web:139][web:131]
- **Key ideas.**
  - **Threads** – each conversation has a thread ID; checkpoints implement *short-term, per-thread memory*, persisted via a checkpointer.[web:128][web:136]
  - **Stores** – independent key–value or document stores (backed by any DB) provide **cross-thread, long-term memory**: user preferences, facts, etc., typically as JSON documents.[web:128][web:136]
  - **MemorySaver + InMemoryStore** – simple in-memory checkpointer + store examples in docs and blog posts.[web:128][web:139]
- **Why it matters.**
  - Gives you a clean separation between:
    - **Execution state** (short-term working memory for your behavior graph).
    - **Persistent knowledge** (episodic/semantic memory stored in a generic store you control).
  - An example in a LinkedIn/Medium article shows storing user "facts" when certain patterns appear in text ("my favorite...", "I like..."), which is almost exactly your preference-learning use case.[web:128]
- **Adaptation.**
  - Even if you don’t use LangGraph directly, copy the **pattern**:
    - Use an explicit `thread_id` for each Vector conversation / session.
    - Have a small store (`namespace = (user_id, "preferences")`) that is separate from the runtime state.
    - Add rules/triggers to detect when to write to that store.

### 3.3 Agentic-memory project and videos

- **Resources:**
  - Agentic memory repo: `ALucek/agentic-memory` (referenced in “Building Brain-Like Memory for AI” video).[web:145]
  - The video and repo show how to implement **episodic, semantic, and procedural memory** with a vector DB and separate collections for each memory type.[web:145]
- **Why useful.**
  - Very concrete code-level examples of:
    - Converting a conversation transcript into **episodic entries**.
    - Storing them as vectors + metadata.
    - Fetching and injecting them back into prompts once per conversation start.[web:145]

---

## 4. Concrete implementation building blocks for VectorBrain

### 4.1 Summarization and extraction models (local)

Even though many examples call out GPT‑4, you can use a **local HF LLM** for summarization and extraction.

Useful components:

- **Small instruction models:**
  - **SmolLM2‑1.7B‑Instruct** or **Qwen2.5‑1.5B‑Instruct** – already in your stack; both can be prompted for structured outputs (JSON) to extract facts, preferences, and episodic summaries in a PREMem-like fashion.
- **Summarization-specific models:**
  - HF has many distilled T5 and BART summarization models (e.g., `facebook/bart-large-cnn`, `google/pegasus-*`, `t5-small`/`t5-base`), which you can run locally for cheap, focused summarization tasks; they are small enough to coexist with your main LLM.

Patterns to implement:

1. **Conversation-summary memory**
   - After each interaction (or block of N turns), call a summarization model with:
     - Current summary S (short text), and
     - New chunk C (recent dialogue segment).
   - Ask it to output updated S′, optionally in a structured form (`{"summary": ..., "facts": [...], "preferences": [...]}`) so you can split memory types.
   - This follows LangChain’s ConversationSummaryMemory and recursive summarization papers.[web:127][web:130][web:132]

2. **PREMem-style extraction**
   - Design a prompt that, given a transcript, outputs **factual, experiential, and subjective** fragments, plus potential links to previous fragments (“extends”, “contradicts”, “updates”).[web:38]
   - Keep the extraction small by limiting input windows, and run it only at episode boundaries.

### 4.2 Embeddings and similarity search

From the previous research, two particularly good HF embedding models for your constraints:

- **Snowflake/snowflake-arctic-embed-xs** – ~22.6M parameters, 384-dim, SOTA retrieval quality vs size.[web:37][web:40][web:43]
- **sentence-transformers/all-MiniLM-L6-v2** – ~80–90MB, widely used, strong baseline.[web:42][web:45][web:48]

For your scale (<1000 memories per user), a **simple in-memory index** is enough:

- Store embeddings in a numpy array or tiny FAISS index.
- Persist to disk as `.npz` or a small SQLite table with a vector extension only if you want durability.

### 4.3 Storage patterns (no heavy DBs)

For a small robot persona, you can avoid complex infra like Chroma or Milvus:

- **Short-term:**
  - Keep a JSON or Python object representing the **current session**: list of exchanges + ephemeral state.
- **Long-term episodic:**
  - One JSONL file or SQLite table per user with rows like:
    - `id`, `timestamp`, `episode_type` (play, help, error), `summary_text`, `emotion`, `score`, `raw_log_ref`.
- **Semantic memory:**
  - One matrix of embeddings (from Arctic-Embed-XS or MiniLM) + a small metadata store (JSON/SQLite).
- **Preference memory:**
  - A key-value structure (JSON or SQLite) with typed slots like `"favorite_games"`, `"wake_time"`, `"speaking_style"`, updated by PREMem-like logic.

You can still draw on Mem0’s hybrid approach conceptually (vector + key-value + graph), but implement it as light, in-process stores.[web:117][web:120][web:146]

### 4.4 Quality control: what **not** to store

Using the semantic-entropy ideas:[web:150][web:141][web:144]

- Implement a **verification pass** before committing a candidate memory:
  - Ask your local LLM a metacognitive question: “On a scale of 1–5, how confident are you that this statement is factually correct and stable over time?”
  - Optionally generate a small set of paraphrases, embed them, and reject memories where embeddings are **highly scattered**, as a proxy for high semantic entropy.
- For robot-specific facts (e.g. “Dad’s name is X”), you can require **multiple confirmations** across different days or modalities (voice + face) before storing as a stable fact.

---

## 5. Concrete recommendations for VectorBrain’s memory subsystem

Putting it together for your Anki Vector stack (FastAPI + local LLM + HF models):

1. **Adopt a PREMem-inspired pre-storage pipeline.**
   - At episode end (e.g. Vector docks, or prolonged inactivity), run a small local LLM to extract:
     - `facts`, `preferences`, `episodes` (experiences), and suggested links to existing memories.
   - Store them as structured JSON objects with timestamps and user IDs, separate from raw logs.[web:38][web:119]

2. **Use recursive summarization for global dialog history.**
   - Maintain a single per-user summary that you update by feeding `{old_summary, new_chunk}` to your summarizer; this allows essentially unbounded history at minimal token cost.[web:132][web:137]

3. **Back memory with a tiny, local semantic store.**
   - Use **Arctic-Embed-XS** or **MiniLM L6-v2** to embed memory entries and queries, and store them in an in-memory FAISS index or plain numpy arrays.[web:37][web:40][web:42]

4. **Borrow LangChain/LangGraph patterns without their infra.**
   - Recreate **SummaryBufferMemory + VectorStoreRetrieverMemory** with your own summarizer and embedding model.
   - Model your runtime state vs durable knowledge after LangGraph’s split between thread checkpoints and stores.[web:127][web:136][web:128]

5. **Treat memory operations as tools for the behavior LLM.**
   - Inspired by MemGPT and AgeMem, expose `read_memory` and `write_memory` as tools the behavior LLM can call, and eventually consider RL or heuristic rewards to teach it **when** to use them.[web:121][web:152]

6. **Filter memories with lightweight uncertainty checks.**
   - Before committing a memory, run a quick verification step using your behavior LLM, biased by the semantic-entropy literature to avoid hallucination-prone entries.[web:150][web:141]

This gives VectorBrain a **transparent, inspectable, and fully local memory stack** that combines the strongest ideas from PREMem, MemGPT, recursive summarization, and Mem0 while staying within your offline, Apple Silicon, and RAM constraints.