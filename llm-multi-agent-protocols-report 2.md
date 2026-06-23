# Cross-Task Language Negotiation for LLM Multi-Agent Systems

## Executive summary

Recent protocol work (Agora, ANP, AITP, A2A, ACP, LACP, LDP) converges on the idea that agents should negotiate structured communication modes at runtime, then reference those modes by compact identifiers (hashes, URIs, or mode codes) for subsequent low‑token exchanges.[^1][^2][^3][^4][^5][^6]
Agora and ANP are the most directly relevant for dynamic communication‑format negotiation and content‑addressed protocol reuse; they both define natural‑language negotiation phases that produce a protocol description plus a stable identifier (hash or URI) that can be cached and re‑used across sessions.[^7][^8][^1]
Empirical work is still sparse, but Agora reports roughly 5× cost reductions versus pure natural language when protocols are reused across many messages, and ANP explicitly analyzes the latency and RTT overhead of negotiation and introduces 0‑RTT reuse of cached protocols.[^9][^8][^1]
Other protocols (AITP, A2A, ACP, LACP, LDP) focus more on capability discovery, transport security, and semantics than on cross‑task format negotiation, but their designs and the broader distributed‑systems literature (HTTP content negotiation, WebRTC SDP, Kafka/Avro schema registries, IPFS) provide strong analogies for building a Claude‑centric, token‑minimal negotiation and caching layer.[^3][^5][^10][^11][^12][^13][^14]
There is no fully standardized, production‑grade content‑addressed protocol registry for LLM agents yet; the closest are Agora’s ProtocolMemory and ANP’s cached meta‑protocols, plus non‑LLM content‑addressed stores, LLM caching systems, and agent plan‑caching work that can be adapted.[^15][^8][^11][^16][^17]
Open problems include rigorous token‑level cost models for negotiation, global protocol registries, formal failure‑handling patterns when negotiation fails, and mechanisms for cross‑protocol translation between heterogeneous agent stacks.

***

## 1. Agora inter‑agent protocol and Protocol Document hashing

### 1.1 High‑level idea

Agora is a meta‑protocol for scalable communication between LLM agents that mixes three regimes: natural language for rare or novel interactions, structured "routines" (standard protocols) for frequent interactions, and LLM‑generated routines for intermediate cases.[^18][^1][^9]
Instead of hard‑coding a fixed schema for all tasks, agents can negotiate or discover a task‑specific protocol, write it as a "Protocol Document" (PD), and then refer to that PD by its hash in subsequent messages.[^19][^1][^9]

### 1.2 Protocol Documents (PDs)

In the Agora design and working standard, a Protocol Document is a plain‑text file split into two parts separated by a line containing `---`: a YAML metadata block (e.g., name, description, multiround flag) and a free‑form specification describing how request and response bodies must be structured.[^1][^7]
The PD is intended to be self‑contained and implementation‑agnostic, so that any agent that can read the document and run code can implement the protocol, and many existing RFCs could themselves be treated as PDs.[^7][^1]

### 1.3 Hashing and identifiers

The Agora working standard specifies that the *entire* PD text, including YAML metadata, the `---` separator, and the lower specification section, is the input to a SHA‑1 hash; the resulting 40‑character hex digest is the protocol identifier carried in the `protocolHash` field.[^7]
Because the hash is over the full text, any change in wording or structure—even a small metadata edit—yields a different `protocolHash`, making PD identifiers content‑addressed and immutable.[^19][^7]

### 1.4 Message envelope and PD references

On the wire, Agora defines a JSON envelope for each request with three key fields: `protocolHash` (SHA‑1 of the PD, or `null` for pure natural language), `protocolSources` (optional list of URIs or inline PD text), and `body` (the actual request payload, structured according to the PD if present).[^1][^7]
Agents send this envelope over HTTPS POST; servers reply with a JSON object containing at minimum a `status` field (`"success"` or `"failure"`), plus optional `body` and conversation identifiers for multi‑round sessions.[^7]

When a client includes a non‑null `protocolHash`, the server is required to check whether it supports that PD; if not, it must return an Agora‑level error such as `"Unsupported protocol"` with HTTP 200 to indicate a protocol‑level failure.[^7]
Clients may also include `protocolSources` if they expect the peer not to have the PD cached, but servers are free to ignore this if they already know the PD for that hash or are not interested.[^1][^7]

### 1.5 Resolving PD IDs back to content

Agora defines a "well‑known" endpoint (`GET {baseURL}/wellknown`) that returns a JSON map from `protocolHash` values to lists of PD sources (e.g., inline PD text fragments or URLs), which peers can query to retrieve PD content when they only know the hash.[^7]
If a PD is "partially supported" by an implementation (e.g., only some fields implemented), it must not be advertised in the well‑known list; from the Agora layer’s perspective, such PDs are considered unsupported.[^7]

The reference implementation exposes a `ProtocolMemory` abstraction with a simple storage backend (e.g., filesystem, database) that registers new protocols by ID and allows lookups of PDs and associated implementations by `protocol_id`.[^17]
The typical flow in the paper’s examples is: Alice sends a request with a PD hash and optional PD source; Bob checks a local registry keyed by hash, fetching the PD from listed sources or a shared "reference protocol database" if missing, and then either routes to an efficient routine or falls back to the LLM if it cannot handle that PD automatically.[^9][^17][^1]

***

## 2. Other frameworks and papers on dynamic, runtime format negotiation

This section surveys frameworks and proposals that explicitly tackle dynamic, runtime negotiation of communication *formats* or *payload modes* between agents, focusing on AITP, ANP, A2A, ACP, LACP, LDP, and related surveys.

### 2.1 ANP (Agent Network Protocol)

ANP is an "Agent Network Protocol" for decentralized AI agents that includes a dedicated **meta‑protocol layer** whose job is to negotiate which application‑level protocols will be used, how they are parsed, and how they interact.[^4][^8]
The meta‑protocol treats protocol negotiation as a first‑class process, using natural language plus semi‑structured JSON control messages to converge on a protocol description that includes purpose, data formats (often JSON Schemas), error handling, and test cases.[^8]

Negotiation messages have fields like `action: "protocolNegotiation"`, a monotonically increasing `sequenceId` (with recommended upper bound of 10 rounds), `candidateProtocols` (a natural‑language markdown document that may include updated schema snippets), and `status` (`"negotiating"`, `"accepted"`, `"rejected"`).[^8]
Once a candidate is accepted, both agents can auto‑generate protocol‑handling code (e.g., parsers, serializers) via LLMs and run sandboxed tests; failures lead to further rounds of negotiation.[^8]

ANP also defines a compact binary header with a 2‑bit `PT` (protocol type) indicating whether the payload is meta‑protocol, application protocol, pure natural‑language, or verification protocol, enabling agents to multiplex negotiation, application data, and verification flows over the same encrypted channel.[^8]
Importantly, ANP’s specification explicitly analyzes how negotiation adds RTTs and LLM latency, and proposes **0‑RTT meta‑protocol reuse** via cached protocol descriptions and hashes (see Section 4).[^8]

### 2.2 AITP (Agent Interaction & Transaction Protocol)

AITP is a draft spec (v0.1.0) for structured interactions between agents across trust boundaries, used in the NEAR AI Hub ecosystem.[^3]
It defines a chat‑thread–like core protocol, largely compatible with the OpenAI Assistants/Threads API, plus a system of **Capabilities** that declare which structured interaction types (e.g., generative UI, payments, human‑in‑the‑loop attestations) are supported by a given client or agent.[^3]

AITP focuses on: secure communication across different owners ("trust boundaries"), structured data beyond plain text, and an extensible capability registry, but it does **not** define a natural‑language negotiation mechanism to dynamically co‑design new payload formats at runtime.[^3]
Instead, capabilities are pre‑defined message types that agents can advertise and use; negotiation is limited to whether both sides support a capability and, in practice, falls back to natural language when no suitable capability exists.[^3]

### 2.3 ANP vs. Agora: meta‑protocol vs. PD negotiation

Both ANP and Agora aim at scalable inter‑agent communication and acknowledge a trade‑off between natural‑language flexibility and structured efficiency, but they operationalize negotiation differently.[^9][^1][^8]
Agora treats PDs as independent artefacts; agents either discover suitable PDs in a database or, when thresholds are crossed, negotiate a PD via natural language and then register it; there is no separate binary meta‑protocol layer in the current spec beyond the JSON envelope and optional well‑known endpoint.[^9][^1][^7]
ANP, by contrast, makes the meta‑protocol layer itself a binary‑framed, structured protocol that orchestrates a sequence of natural‑language and JSON‑controlled messages, code generation, and tests, and then hands off to application protocols with their own formats once agreement is reached.[^8]

### 2.4 A2A (Agent‑to‑Agent Protocol)

A2A is a protocol initially introduced by Google (later under the Linux Foundation) to standardize communication between AI agents from different providers and frameworks.[^20][^5]
It emphasizes secure identity, dynamic capability discovery (via "Agent Cards" advertised over HTTP and Server‑Sent Events), state awareness, and task delegation across organizational boundaries.[^5][^21]

Agents advertise structured capability metadata in Agent Cards (e.g., tasks they can handle, supported modes); peers can query these cards and dynamically decide where to route tasks, but A2A assumes fixed schemas for its core messages and does not specify a general natural‑language protocol‑design negotiation loop like agora’s PD negotiation or ANP’s meta‑protocol.[^21][^20]
Negotiation in A2A is thus primarily **capability negotiation** ("can you do X?" with given parameters) rather than dynamic schema or PD negotiation.

### 2.5 ACP (Agent Communication Protocol)

IBM’s Agent Communication Protocol (ACP), originally part of the BeeAI multi‑agent platform and now merged into A2A, defines a framework‑agnostic REST/JSON‑RPC API for agents to exchange multimodal messages and execute "runs" (single agent executions).[^10][^22][^23]
ACP provides structures such as `AgentDetail` (capability metadata), `Run` objects (synchronous or streaming executions), and `Message` plus `MessagePart` types that carry text, images, JSON, etc., while remaining agnostic to internal agent implementations.[^23][^10]

ACP standardizes the envelope and content parts (e.g., multimodal message components), enabling agents from different frameworks to interoperate, but it does not define a PD‑like mechanism for agents to negotiate new task‑specific payload schemas at runtime; instead, schemas are largely fixed at design time by ACP’s JSON structures and optional higher‑level conventions.[^21][^10][^23]
Security, discovery, and streaming are prioritized, which makes ACP relevant for a Claude‑centric stack but leaves cross‑task format negotiation to higher layers.

### 2.6 LACP (LLM Agent Communication Protocol)

The LACP position paper argues for telecom‑inspired standardization and proposes a three‑layer architecture—semantic (PLAN/ACT/OBSERVE message types), transactional (signing, transaction IDs, two‑phase commit–style guarantees), and transport (HTTP/2, QUIC, etc.).[^2]
LACP is less about ad‑hoc negotiation and more about defining a minimal, universal "narrow waist" of message types and transaction semantics that can carry arbitrary domain‑specific content within signed envelopes.[^2]

The authors implement a prototype and experimentally compare an LACP endpoint to a baseline REST endpoint, finding modest message size overhead, particularly negligible for larger payloads, and minimal latency overhead (on the order of a few percent) while gaining end‑to‑end cryptographic integrity and idempotency guarantees.[^2]
However, there is no PD‑style dynamic format negotiation; instead, semantics are captured in fixed message types and optional domain‑specific content fields.[^2]

### 2.7 LDP (LLM Delegate Protocol)

LDP proposes an "identity‑aware" agent protocol that can negotiate **payload modes** and delegate tasks across heterogeneous models, with explicit attention to cost and quality trade‑offs.[^6]
It defines a session establishment sequence (HELLO, CAPABILITY_MANIFEST, SESSION_PROPOSE, SESSION_ACCEPT) where agents exchange capabilities, costs, and constraints, then negotiate the richest mutually supported mode of communication (from natural language through increasingly structured payloads).[^6]

The protocol includes automatic fallback mechanics: if higher modes fail (e.g., schema validation errors), agents can fall back to less structured modes, ensuring robustness without re‑negotiation from scratch.[^6]
Initial experiments in the paper show that richer, more structured payload modes can improve task performance and efficiency, supporting the thesis that protocol semantics (identity, structured payloads) materially impact outcome quality, though token‑level cost analyses remain limited.[^6]

### 2.8 Surveys and comparative work

A 2025 communication‑centric survey of LLM multi‑agent systems discusses MCP, A2A, and ANP as emerging standardized protocols and emphasizes the importance of explicit communication protocols for interoperability, safety, and auditability.[^21]
The LACP position paper includes a comparison table summarizing limitations of existing protocol proposals (functions, LangChain Agent Protocol, MCP, ACP, ANP, Agora, A2A) and argues no current standard fully addresses cross‑framework interoperability, layered design, end‑to‑end signing, and transaction guarantees simultaneously.[^2]

Another 2025 survey, "Which LLM Multi‑Agent Protocol to Choose?", characterizes Agora as a meta‑protocol whose sessions carry a `protocolHash` bound to a plain‑text PD, and notes that ANP and ACP provide richer discovery and failure‑recovery mechanisms at some cost in complexity.[^24]
This comparative work primarily evaluates functional coverage and robustness rather than dynamic format negotiation cost in tokens.

***

## 3. Token cost of negotiation vs static formats vs natural language

### 3.1 Evidence from Agora

The Agora authors directly evaluate communication costs in a 100‑agent demo and report approximately a **five‑fold reduction in costs** compared with a baseline using only natural language, when agents switch to structured routines (PD‑backed protocols) for frequent message patterns.[^18][^1][^9]
In their design, negotiation itself occurs only after reaching a natural‑language message threshold; agents then attempt to locate existing PDs in a reference database or negotiate a new PD via LLMs, and subsequent exchanges over that PD incur near‑zero LLM tokens because pre‑written or compiled routines handle parsing and formatting.[^1][^9]

The paper does not provide a detailed token‑by‑token accounting of negotiation versus routine usage, but the reduction in overall cost across many messages implies that one‑time PD negotiation amortizes well when the same pattern recurs frequently in a task or across tasks.[^18][^1]
For rare, one‑off interactions, their design intentionally stays in natural language to avoid the overhead of negotiation and PD creation.[^9][^1]

### 3.2 Evidence and analysis from ANP

The ANP meta‑protocol specification is more explicit about negotiation overhead: it notes that full meta‑protocol negotiation, including protocol design, code generation, optional test‑case negotiation, and error‑fixing negotiation, adds *at least* 2 RTTs and potentially many more, along with LLM inference latency that can range from seconds to tens of seconds per instance depending on context length.[^8]
The authors stress that this overhead can seriously impact user experience if one function requires many inter‑agent interactions, especially when negotiation success is not guaranteed because of LLM fallibility and hallucinations.[^8]

To mitigate this, ANP introduces a **0‑RTT negotiation reuse mechanism**: once two agents have successfully negotiated a protocol, they cache the full protocol content (from `candidateProtocols`) and an associated hash or URI; on subsequent connections, the initiator can include the protocol identifier in the `sourceHello` message and the responder acknowledges via `selectedProtocol`, skipping the negotiation loop.[^8]
This design is explicitly motivated by TLS 1.3’s 0‑RTT resumption and is presented as a way to recoup negotiation cost when agents interact repeatedly or use widely shared "consensus" protocols negotiated elsewhere in the network.[^8]

### 3.3 Static pre‑assigned formats vs dynamic negotiation

There is currently **no controlled empirical study** that directly compares three regimes—(i) static pre‑assigned schemas, (ii) one‑time negotiation plus hash reference, and (iii) free‑form natural language—on a shared benchmark with detailed token accounting across many tasks.[^21][^2]
Existing work either compares protocolized systems to pure NL baselines (Agora), analyzes negotiation overhead qualitatively (ANP), or focuses on security and transaction overhead rather than format negotiation per se (LACP).[^1][^2][^8]

However, the emerging consensus from these protocols can be summarized as:

- **Natural language only** is flexible but inefficient, often requiring LLM parsing and generation on *every* message, leading to high token and latency costs, particularly for high‑volume or repetitive exchanges.[^1][^8]
- **Static pre‑assigned schemas** (e.g., ACP message structures, fixed JSON contracts) minimize negotiation overhead but lack adaptability to new tasks and can force ad‑hoc workarounds or brittle extensions when encountering new interaction patterns.[^10][^23][^21]
- **One‑time negotiation + content‑addressed reference** aims to combine the adaptability of natural language with the efficiency of static schemas: negotiation is paid once, future messages are cheap; the trade‑off is front‑loaded latency and the need for caching and discovery infrastructure.[^1][^7][^8]

LDP’s experiments further suggest that richer, more structured payloads (higher modes) can improve task performance without prohibitive overhead, supporting the intuition that spending tokens on better protocol semantics can be beneficial when amortized across complex tasks.[^6]
Overall, the literature justifies PD‑style negotiation as efficient **when** protocols see enough reuse, but rigorous, token‑level cost models for different regimes and task distributions remain an open research problem (see Section 9).

***

## 4. Content‑addressed protocol caching and registries

### 4.1 Existing mechanisms in Agora

Agora’s use of SHA‑1 over the full PD text makes PD identifiers inherently content‑addressed: any node that stores the PD keyed by its hash can later serve it to agents who only know the hash.[^19][^7]
The working standard’s `wellknown` endpoint returns a map from `protocolHash` to PD sources, explicitly enabling PD discovery by hash, and the reference `ProtocolMemory` abstraction persists PDs and metadata in a storage backend with lookups by protocol ID.[^17][^7]

In the paper’s demos, users and agents also interact with a "reference protocol database" that holds negotiated protocols and allows re‑use of PDs across sessions and agents, further reinforcing the idea of PDs as cached, content‑addressed artefacts.[^9][^1]
This is effectively a **protocol registry** keyed by content hash, albeit within the scope of a single system or demonstration rather than a global standard.

### 4.2 Caching and 0‑RTT in ANP

ANP’s 0‑RTT meta‑protocol mechanism explicitly instructs agents to **cache** negotiated protocols (captured from the `candidateProtocols` field at acceptance time) along with a hash or URI identifier so they can be referenced in future connections.[^8]
During a new handshake, the initiator can offer previously negotiated protocols in a `candidateProtocols` list in the `sourceHello` message; the responder chooses one via `selectedProtocol` in the `destinationHello`, avoiding a fresh negotiation loop.[^8]

The spec also sketches the idea of network‑wide "consensus protocols" that are reported and shared among agents, although details of discovery and incentive mechanisms are deferred to future work.[^8]
This constitutes a clear example of **protocol caching** (both local and shared), but the registry is conceptually keyed by URIs rather than strictly by content hashes, although a `protocolHash` field is included in the meta‑protocol metadata for capability negotiation.[^8]

### 4.3 Other related work

Outside of Agora and ANP, most agent‑communication protocols rely on *versioned* schemas or capability descriptors rather than content‑addressed PDs: AITP’s Capabilities are named interaction types; A2A’s Agent Cards publish structured capability metadata over HTTP/SSE; ACP’s `AgentDetail` and message types are versioned API structures.[^5][^23][^10][^3]
These systems may cache schemas or capability descriptions, but the identifiers are typically human‑meaningful names and semantic versions, not hashes of the full protocol description.

In the broader ecosystem, content‑addressed design is common: IPFS stores objects addressed by cryptographic hashes of their contents; Avro/Kafka schema registries assign schema IDs and cache schemas; LLM caching mechanisms hash prompts and parameters to cache responses; plan‑caching systems extract and re‑use structured plans across tasks.[^11][^25][^16][^14][^15]
There are also emerging agent tools that record agent behavior as content‑addressed DAGs (e.g., `agd`) and governance systems that submit content hashes of manifests on‑chain for auditable AI decisions.[^26][^27]

### 4.4 What a full content‑addressed PD cache would require

A fully realized content‑addressed protocol caching system for LLM agents would likely need:

- **Canonicalization rules** for PDs to avoid hash churn from insignificant formatting changes (e.g., normalized whitespace, ordered fields), or alternatively a strong convention that *any* change yields a new PD and hash.[^11][^7]
- A **registry API** (local and possibly global) that maps hashes to PDs and optional implementations, similar to Agora’s `wellknown` endpoint or Avro’s schema registry, including operations for registration, lookup, and de‑registration with appropriate access control.[^14][^7]
- A **discovery and trust model** determining which registries an agent trusts (local Redis, Neo4j, Qdrant, IPFS, or external PD registries) and how PDs are validated or signed before being used (important for security and safety).[^26][^2][^8]
- **Caching and eviction policies** that balance storage cost and lookup latency, potentially leveraging general‑purpose content‑addressed storage systems or CAS services like those used in modern build systems and file upload protocols.[^28][^29]
- **Versioning and compatibility metadata** embedded in PD YAML (e.g., `replaces`, `supersedes`, semantic versions) so agents can reason about backward compatibility and negotiate appropriate PD versions instead of blindly accepting any PD with a known hash.[^14][^7]

While Agora and ANP contain many of these pieces in prototype form (hash‑keyed PDs, well‑known endpoints, cached candidateProtocols), there is not yet a widely deployed, standardized "PD registry" analogous to Kafka’s schema registry or DNS for LLM agent protocols.

***

## 5. Analogues from non‑LLM distributed systems

Established distributed systems already solve closely related problems: content negotiation, capability negotiation, schema evolution, and content addressing. These analogues are useful for designing a Claude‑centric negotiation layer.

### 5.1 HTTP content negotiation (MIME types)

HTTP content negotiation lets a client specify preferred representations (e.g., media types, encodings, languages) for a resource using headers such as `Accept` and quality factors; the server selects a representation accordingly.[^12][^30][^31]
The client’s `Accept` header lists MIME types with associated quality parameters, and the server chooses the best match and returns a compatible representation without further round‑trip negotiation.[^31][^12]

For LLM agents, an analogous mechanism would be for each agent to advertise supported protocol hashes or PD families in a "capabilities" field (akin to `Accept`) so peers can pick a mutually supported PD without a full natural‑language negotiation phase for common cases.[^21][^7]
Content negotiation also illustrates how to handle fallback (e.g., returning a default format or error when no acceptable representation is available), which maps directly to PD negotiation failure modes.

### 5.2 WebRTC capability negotiation (SDP Offer/Answer)

WebRTC uses the Session Description Protocol (SDP) and an Offer/Answer exchange (RFC 3264) to negotiate media formats, transport parameters, crypto, and bandwidth between peers before starting media flow.[^13][^32]
One side sends an SDP offer describing its capabilities; the other replies with an SDP answer selecting compatible codecs and parameters; SDP updates can renegotiate mid‑session when conditions change.[^32][^13]

In LLM multi‑agent systems, analogous SDP‑like descriptions ("Agent Cards" in A2A, `AgentDetail` in ACP, PD YAML metadata in Agora) can encode supported task types, tools, and protocol hashes, allowing structured, deterministic negotiation without invoking the LLM for every decision.[^5][^10][^21][^7]
Patterns like "perfect negotiation" in WebRTC, which separate negotiation logic from application logic and define roles (polite vs. impolite peers), can inspire clean separation between negotiation controllers and task‑execution agents.

### 5.3 Kafka/Avro schema negotiation and registry

In Kafka ecosystems using Avro, producers register schemas with a Schema Registry, which assigns an integer schema ID; each message carries only the schema ID plus the binary payload, and consumers fetch schemas from the registry by ID to decode messages.[^25][^14]
Producers need only register a schema once; consumers discover and cache schemas as needed, and the registry manages schema evolution and compatibility checks.[^33][^14]

This is extremely close to the desired PD pattern: PDs correspond to Avro schemas; `protocolHash` plays the role of schema ID; a PD registry acts like a Schema Registry; and messages carry only the PD ID plus payload, minimizing token overhead.[^11][^14][^7]
Kafka’s compatibility policies (backward, forward, full) and migration tools offer concrete designs for how PD evolution could be managed without requiring full re‑negotiation for minor, compatible changes.[^33]

### 5.4 Content‑addressed storage (IPFS, CAS, build systems)

IPFS stores all objects addressed by cryptographic hashes of their contents; links between objects form Merkle DAGs, and any change to content yields a new hash.[^11]
Modern build and storage systems (e.g., CAS for build artefacts, Xet’s protocol) also use content hashes as stable keys for deduplication, verification, and caching of file chunks.[^29][^28]

Agora’s PD hashing and ANP’s cached `candidateProtocols` can be interpreted as applying this content‑addressed design to communication protocols: PDs and negotiated protocols become immutable content objects retrievable by hash or URI, while registries or CAS‑like stores handle distribution.[^7][^8]
This suggests that integrating a content‑addressed store (filesystem CAS, IPFS, or a custom CAS) into a Claude‑centric stack for PD storage would be natural and leverage proven patterns.

### 5.5 LLM caching and plan caching

LLM caching systems commonly hash prompts (and sometimes model/temperature parameters) to generate cache keys for response reuse, with key‑value stores like Redis backing exact‑match caches.[^16][^34]
Recent work on "Agentic Plan Caching" proposes extracting and storing structured plans from agent planning stages, then matching new tasks to cached plans and adapting them with lightweight models, achieving significant cost and latency reductions across real‑world applications.[^15]

These systems show that content‑addressed caching of *structured* artefacts (plans) is feasible and beneficial; PDs are a closely related artefact type, suggesting that similar caching and adaptation strategies could be applied to protocol negotiation outputs.[^15][^8]
They also highlight challenges around context dependence and invalidation that PD registries would need to address (e.g., when environment assumptions change).

***

## 6. Failure modes and edge cases

### 6.1 Agents cannot agree on a format

In ANP, protocol negotiation messages include a `status` field (`"negotiating"`, `"accepted"`, `"rejected"`), and negotiation can fail if agents cannot converge within a bounded number of rounds; the spec suggests escalating to human engineers in such cases.[^8]
ANP also allows agents to bypass negotiation entirely and communicate via pure natural‑language messages when interactions are minimal, low‑frequency, or one‑off, accepting higher LLM processing cost but avoiding complex negotiation failure modes.[^8]

Agora’s paper notes that agents initially communicate in natural language; only when thresholds of frequency or complexity are reached do they attempt to find or negotiate a PD; if negotiation fails or no suitable PD exists, agents can continue using natural language (at higher token cost) with no hard failure.[^9][^1]
Other protocols (AITP, A2A, ACP) implicitly fall back to natural‑language or framework‑specific flows when capabilities do not align, since they lack a general PD‑negotiation path.[^10][^5][^3]

### 6.2 Missing or stale PD hashes and protocol IDs

For **missing PD hashes**:

- In Agora, if a server receives a `protocolHash` it does not support and cannot fetch the PD from advertised `protocolSources` or a registry, it must return an Agora‑level error with `status: "failure"` and an `"Unsupported protocol"` error message, prompting the client to choose another PD or revert to natural language.[^1][^7]
- ANP’s 0‑RTT design relies on cached `candidateProtocols` identified by URIs or hashes; if a peer no longer recognizes a protocol (cache eviction, version mismatch), it can reject the proposed protocol and trigger a fresh negotiation sequence.[^8]

Because PD identifiers in Agora are strictly content hashes, there is no concept of a "stale hash" referring to modified content; any modification produces a new hash and hence a new PD.[^11][^7]
Staleness in practice instead arises from PDs whose semantics no longer match the environment (e.g., upstream API changes) even though the PD text is unchanged; in that case, the PD remains valid syntactically but yields runtime errors that must be surfaced at the protocol or application level.

For **registry‑level staleness** (e.g., outdated PD not marked as deprecated), analogues from schema registries suggest marking PDs as deprecated, publishing successor PD hashes, and encoding compatibility metadata in PD YAML so agents can prefer newer PDs when available while still supporting older ones when necessary.[^14][^33][^7]
None of the current LLM‑protocol specs fully standardize such deprecation and migration flows for PDs; they are left to implementers.

### 6.3 New task types with no existing PDs

When a new task type arrives that no existing PD covers, all surveyed systems either:

- Stay in natural language and handle the task purely via LLM reasoning (e.g., Agora before thresholds, ANP’s natural‑language protocol mode).[^1][^8]
- Use higher‑level agent frameworks (e.g., Claude orchestrator, LangGraph) that operate within their own coordination prompts and DSLs but do not expose a negotiated inter‑agent protocol.[^35][^21]

ANP and Agora both envision using LLMs to **design new protocols** from natural‑language descriptions when no suitable PD exists: agents describe requirements, propose candidate protocols in markdown with JSON schemas and test cases, auto‑generate code, and iterate until convergence or failure.[^1][^8]
However, there is little empirical work quantifying how often such negotiations succeed, how many tokens they consume, or how robust the resulting PDs are when deployed across heterogeneous agents.

### 6.4 Security and governance failure modes

LACP emphasizes that without protocol‑level signing and transactional guarantees, agent communication is vulnerable to tampering and replay attacks even if transport‑level TLS is used; their experiments show LACP’s transactional layer correctly rejects tampered and replayed messages while incurring modest overhead.[^2]
ANP builds on decentralized identity (DIDs) and end‑to‑end encryption for secure meta‑protocol exchanges, but acknowledges that code‑generation and sandboxing are critical for preventing negotiated protocol code from escaping or causing damage.[^4][^8]

Agora and ANP also contemplate network‑level governance mechanisms where consensus protocols are promoted and shared, raising questions about who curates PDs, how malicious or buggy PDs are detected, and how agents decide which PDs are trustworthy—issues that remain largely unaddressed beyond high‑level suggestions.[^36][^1][^8]

***

## 7. Comparison table: Agora, ANP, AITP, A2A, ACP, LACP, LDP

### 7.1 Protocol comparison across key dimensions

| Protocol | Primary negotiation mechanism | Token / cost characteristics (as reported) | Content‑addressing support | Open‑source status | Maturity (2024–2026) |
|---------|--------------------------------|-------------------------------------------|----------------------------|--------------------|----------------------|
| **Agora** | Natural‑language negotiation of PDs; clients send `protocolHash` + optional `protocolSources`; discovery via `wellknown` endpoint and protocol databases.[^1][^7][^9] | One‑time PD negotiation when thresholds are hit; paper reports up to ~5× cost reduction vs pure natural language when routines are reused heavily; for one‑off tasks, stays in NL to avoid negotiation overhead.[^1][^18][^9] | Yes: PD IDs are SHA‑1 hashes over entire PD text; well‑known endpoints and `ProtocolMemory` implement hash‑keyed lookup and storage.[^7][^19][^17] | MIT‑licensed reference implementation and demos available on GitHub and project site.[^37][^19] | Academic prototype with 2‑agent and 100‑agent demos; spec labeled as a working draft standard.[^1][^7][^18] |
| **ANP** | Binary meta‑protocol with natural‑language + JSON messages (`protocolNegotiation`, `fixErrorNegotiation`, etc.), bounded rounds, and explicit `status` fields; supports 0‑RTT reuse via cached `candidateProtocols` and `selectedProtocol` handshake fields.[^8][^4] | Spec analyzes negotiation cost as adding at least 2 RTTs plus LLM latency (seconds to tens of seconds); proposes 0‑RTT reuse and consensus protocols to amortize cost across repeated connections; no quantitative token‑level experiments published yet.[^8] | Partial: negotiation artefacts include `candidateProtocols` URIs and a `protocolHash` in meta‑protocol handshake; cached protocols are referenced by URI/hash but registry design is not fully specified.[^8][^38] | Open‑source community project with public specs and reference implementations under MIT‑style licensing.[^4][^8] | Early‑stage but active: meta‑protocol spec is a draft, with implementations focusing on encrypted messaging and evolving toward HTTP/DID‑based transports.[^4][^8] |
| **AITP** | Capability‑based: agents agree on use of pre‑defined Capabilities over chat threads; no general dynamic schema negotiation, though capabilities themselves are extensible.[^3] | Cost profile similar to structured APIs over chat: one‑time cost to advertise and parse capabilities; ongoing messages carry structured data alongside text; no published negotiation‑vs‑NL token analysis.[^3][^21] | No explicit content hash; capabilities are named interaction types; any content addressing is left to underlying transports or application‑level conventions.[^3] | Draft spec maintained by NEAR AI; intended as an open standard; code and docs available online.[^3] | Early draft (v0.1.0) being integrated into NEAR AI Hub and compatible agents; not yet a de‑facto standard.[^3] |
| **A2A** | Capability and identity negotiation using "Agent Cards" with HTTP/SSE; dynamic capability discovery and feature negotiation per session; no explicit PD‑design process.[^5][^21] | Focused on scalable, asynchronous inter‑agent messaging; costs dominated by message payloads and capability card exchanges; no formal token‑level negotiation cost analysis, but overhead is modest relative to LLM inference.[^5][^21] | No: uses structured JSON/Protobuf and capability cards; identifiers are URIs and service addresses rather than content hashes of protocol specs.[^5][^20] | Open standard under Linux Foundation; reference implementations and documentation from Google and partners.[^5][^22] | Emerging industry protocol, moving beyond draft with growing ecosystem integrations (e.g., BeeAI, ACP migration); still evolving.[^5][^22] |
| **ACP** | No dynamic schema negotiation; REST/JSON‑RPC API with standardized `AgentDetail`, `Run`, `Message`, and `MessagePart` structures; discovery is capability‑based.[^10][^23] | Overhead similar to any structured REST/JSON‑RPC API; focuses on interoperability and multimodality; no NL‑vs‑protocol token comparisons published.[^10][^23][^21] | No explicit content addressing; message and agent schemas are versioned but not hashed; some proposals discuss merging into A2A rather than defining a separate PD registry.[^10][^22] | Open‑source under BeeAI organization; intended as an open standard with community governance.[^10][^23] | Pre‑alpha / evolving; actively being merged into A2A; early adopters experiment with cross‑framework agent communication.[^22][^21] |
| **LACP** | No ad‑hoc schema negotiation; defines fixed semantic message types (PLAN/ACT/OBSERVE) within a three‑layer stack; payloads can embed arbitrary domain content but are not negotiated at runtime.[^2] | Experimental evaluation shows message size overhead of ~30–500% vs bare REST for small to large payloads, but latency overhead remains ~3% even for complex messages; focuses on cryptographic security and transaction semantics rather than token savings vs natural language.[^2] | No: messages are wrapped in JWS envelopes and typed semantically; any content addressing would be application‑specific rather than protocol‑level.[^2] | Academic prototype with open paper and example implementation; not yet a formal standard but proposed as a candidate.[^2] | Conceptual and experimental; provides a concrete design and performance data but no broad deployment yet.[^2] |
| **LDP** | Session establishment negotiates "modes" (payload formats) via HELLO, CAPABILITY_MANIFEST, SESSION_PROPOSE, SESSION_ACCEPT; delegates agree on richest mutually supported mode and auto‑fallback if higher modes fail.[^6] | Empirical results indicate richer structured modes can improve outcome quality and payload efficiency, but detailed token cost analyses are limited; negotiation cost is amortized over governed multi‑round sessions.[^6] | No explicit content hash registry; modes are protocol‑defined levels (0–N) rather than arbitrary PDs; identity and capability manifests include properties but not PD hashes.[^6] | Research prototype with reference implementation; not yet standardized beyond the paper’s description.[^6] | Recent (2026) research proposal; promising but early; focuses on identity and governed delegation more than cross‑task PD reuse.[^6] |

***

## 8. Design implications for a Claude‑centric stack

This section synthesizes the literature into concrete architectural recommendations for a system where: (1) Claude Code is the orchestrator, (2) Antigravity handles parallel sub‑tasks, (3) local hardware runs preprocessing and memory (Neo4j, Qdrant, Redis), and (4) all inter‑agent messages must be token‑minimized.

### 8.1 Represent internal schemas as PD‑like artefacts

Define each internal task‑type format (CodeAct, typed pseudocode planners, DSL pipelines, TOON state, etc.) as a PD‑like text document consisting of:

- YAML metadata: name, description, version, domain, expected frequency, safety constraints.
- Specification: structured description of request/response JSON schemas, allowed values, error semantics, and example messages.

Following Agora, treat these PDs as plain text and compute a content hash (preferably SHA‑256 rather than SHA‑1) over the entire document; use that hash as the canonical `protocol_id` in all inter‑agent envelopes.[^11][^7]
Store PDs in a local registry (e.g., filesystem CAS plus Neo4j/Qdrant indexing) that agents and orchestrators can query by hash and by semantic tags ("planning", "retrieval", "tool‑use").[^17][^14][^7]

### 8.2 Introduce a thin, protocol‑agnostic envelope

Wrap all inter‑agent messages in a minimal, protocol‑agnostic JSON envelope inspired by Agora and ACP:

- `protocol_id`: hash of the PD, or `null` for pure natural‑language messages.[^10][^7]
- `protocol_sources`: optional list of PD snippets or registry URIs, used only when the receiver may not know the PD yet.[^7][^8]
- `conversation_id`: optional multi‑round context identifier when Claude orchestrates a long‑lived workflow.[^35][^7]
- `body`: the message content, structured according to the PD or natural language if `protocol_id` is `null`.

This envelope can be enforced both inside Claude’s orchestration prompts (so agents always speak in this format) and at the infrastructure layer (e.g., a small HTTP/Redis gateway), yielding predictable, token‑minimal wrappers.

### 8.3 Centralize negotiation in a "meta‑agent" controller

Avoid having every worker agent improvise PD negotiation logic; instead, implement an explicit **negotiation controller** (potentially another Claude Code agent) that:

- Receives a cross‑task interaction request (e.g., planner → tool‑user bridge) plus each agent’s PD and capability metadata.
- Checks for existing PDs in the registry that already cover the required mapping (e.g., from typed pseudocode to CodeAct) using semantic search over PD descriptions.[^15][^17][^7]
- If none exists and the interaction is predicted to recur, runs a negotiation/generation loop inspired by ANP and Agora: natural‑language deliberation with Claude to draft a PD, JSON schemas, and examples; optional test‑case generation; and code synthesis for parsers and validators.[^1][^8]
- Registers the resulting PD in the registry with a stable `protocol_id` and informs all relevant agents.

This design keeps negotiation logic concentrated in a single, high‑context Claude instance (or a small pool), allowing worker agents to remain lightweight and operate primarily in structured protocol modes.

### 8.4 Use thresholds and amortization heuristics

Adopt Agora’s threshold idea and ANP’s RTT analysis to decide when to negotiate:

- For **rare or exploratory interactions**, keep `protocol_id = null` and use natural language, allowing agents to reason freely without upfront negotiation overhead.[^1][^8]
- For interactions expected to **repeat within a session** or across sessions (e.g., repeated CodeAct ↔ DSL translations, recurring external APIs), trigger PD negotiation once a configurable count or cost threshold is exceeded.[^9][^1]
- Incorporate simple cost models: estimated negotiation tokens (prompt + PD size + test cases) vs. expected number of future messages, similar to plan‑caching heuristics (only cache when reuse probability is high).[^15][^8]

This balances token minimization with engineering effort and aligns with your requirement that inter‑agent messages be as compact as possible.

### 8.5 Implement a local content‑addressed PD registry

Back the PD registry with a content‑addressed store:

- PD blobs stored under a path like `/pd/{hash}` in a local CAS (filesystem or object store), with metadata persisted in Neo4j (relations between PDs, tasks, agents) and Qdrant (vector embeddings for semantic search).[^17][^11]
- A small HTTP service exposes `GET /pd/{hash}` and `GET /pd/search?query=...` endpoints for agents and orchestrators; this is effectively a private Avro‑style schema registry for PDs.[^14][^7]
- Redis (already in your stack) can cache recently used PDs and offer extremely fast hash → PD lookups for inner loops.[^28][^16]

This registry enables content‑addressed PD caching with O(1) message overhead (just the hash), while keeping tokenized PD text out of agent contexts except when needed for negotiation or code generation.

### 8.6 Borrow layered semantics from LACP and LDP

Even if you do not adopt LACP directly, its three‑layer structure (semantic PLAN/ACT/OBSERVE messages, transactional guarantees, and flexible transports) suggests a useful separation for your system:[^2]

- **Semantic layer**: define a small set of cross‑task message types (e.g., PLAN, EXECUTE, OBSERVE, CRITIQUE) that wrap PD‑specific payloads, making orchestrator logic simpler and more uniform.[^21][^2]
- **Transactional layer**: in high‑stakes workflows (e.g., code execution, external payments), add IDs, idempotency keys, and optional signatures or logs (e.g., hash manifests for each step) to support auditability and replay protection, inspired by LACP and governance systems like Cybergov.[^26][^2]
- **Transport layer**: treat transports (local queues, HTTP, Redis streams) as interchangeable, focusing negotiation efforts on semantics, not transport specifics.[^10][^2]

LDP’s identity‑aware HELLO/CAPABILITY_MANIFEST handshake can also inspire an explicit identity and capability declaration phase when connecting new agents or tools into your system.[^6]

### 8.7 Minimize tokens inside Claude and Antigravity

To keep inter‑agent messages token‑minimal:

- Encode PD IDs and conversation IDs as short, fixed‑length strings (hash prefixes where safe, or registries that map short IDs to full hashes), and avoid inlining PD specs inside Claude prompts except when negotiating or debugging.[^16][^7]
- When invoking Antigravity for parallel sub‑tasks, pass only the PD ID plus a compressed payload (e.g., JSON object), and rely on local code (outside the LLM) to serialize/deserialize according to the PD, similar to the Agora routine model.[^7][^1]
- Use techniques from prefix‑caching and plan‑caching to avoid recomputing long invariant prompt prefixes or plan structures, and to reuse execution plans for repeated workflows where possible.[^34][^15]

### 8.8 Plan for failures and fallbacks

Implement explicit policies for the failure modes outlined in Section 6:

- If a requested `protocol_id` is unknown, attempt a registry lookup; if still unknown, return a structured error and optionally fall back to a default PD or natural language, logging the event for offline PD design.[^7][^8]
- If negotiation between two task‑specialized agents fails after N rounds or T seconds, abort the negotiation, surface the transcript to a human operator or offline Claude analysis, and proceed in natural language for the current task.[^1][^8]
- When environment changes invalidate PD assumptions (e.g., external API changes), mark affected PDs as deprecated and update registry metadata; orchestrator agents should prefer newer PDs when available and be prepared to re‑negotiate.[^14][^7]

These patterns will make your stack resilient while you experiment with increasingly aggressive protocolization.

***

## 9. Open problems

Based on the surveyed work and your target architecture, several important questions remain under‑explored:

1. **Token‑accurate cost modeling of negotiation**  
   No paper yet provides a unified model comparing natural language only, static schemas, and negotiated PDs across realistic task distributions with explicit token and latency breakdowns; such a model is critical for designing negotiation thresholds and caching strategies.[^2][^1][^8]

2. **Global PD registries and governance**  
   Agora and ANP sketch PD/consensus protocol databases, but there is no widely adopted, secure, multi‑tenant PD registry with deprecation, compatibility, and trust mechanisms analogous to DNS or Kafka Schema Registry.[^14][^7][^8]

3. **Cross‑protocol translation and interoperability**  
   How to bridge between different protocol ecosystems (e.g., MCP‑centric tools, A2A/ACP agent networks, Agora/ANP PDs) remains largely unexplored; survey work notes fragmentation but does not propose concrete translation standards.[^21][^2]

4. **Formal verification and safety of negotiated PDs**  
   Negotiated PDs and auto‑generated protocol code can encode subtle assumptions or vulnerabilities; frameworks for formally verifying PDs and generated handlers (e.g., via schema types, contracts, or model‑checking) are not yet integrated into LLM protocol stacks.[^2][^8]

5. **Robustness of negotiation under adversarial or noisy conditions**  
   Existing specs assume mostly cooperative agents; little work explores how negotiation behaves when agents are misaligned, adversarial, or constrained (e.g., rate‑limited models, partial context), or how to harden against prompt‑level attacks during negotiation.[^39][^40][^8]

6. **Empirical success rates and quality of emergent protocols**  
   Reports of "self‑organizing" protocols in Agora‑style networks and consensus protocols in ANP are mostly anecdotal; systematic evaluations of PD quality, composability, and stability over long‑running deployments are missing.[^9][^1][^8]

7. **Standardized semantics for cross‑task message types**  
   LACP, LDP, and surveys argue for a minimal set of semantic message types (PLAN/ACT/OBSERVE etc.), but there is no agreement on such a vocabulary across frameworks, which complicates cross‑stack interoperability and tooling.[^6][^21][^2]

8. **Integration with non‑LLM agents and traditional services**  
   Most work assumes LLM‑based agents on both sides; best practices for negotiating protocols between LLM agents and legacy systems (e.g., microservices, databases) via PD‑mediated schemas remain to be clarified beyond borrowing patterns from HTTP, gRPC, and Avro.[^12][^25][^14]

9. **Agent‑level incentives for sharing and reusing PDs**  
   ANP hints at incentivized reporting and reuse of consensus protocols but does not specify mechanisms; game‑theoretic and economic models for why agents should share and adopt common PDs are absent, yet crucial for ecosystem‑scale coordination.[^36][^8]

Addressing these open problems would significantly de‑risk and sharpen the design of cross‑task language negotiation in your Claude‑centric multi‑agent system and the broader LLM agent ecosystem.

---

## References

1. [A Scalable Communication Protocol for Networks of Large ...](https://arxiv.org/html/2410.11905v1) - We introduce Agora, a meta protocol that leverages existing communication standards to make LLM-powe...

2. [LLM Agent Communication Protocol (LACP) Requires ...](https://arxiv.org/html/2510.13821v1) - A survey of agent interoperability protocols: Model Context Protocol (MCP), Agent Communication Prot...

3. [AITP: Agent Interaction & Transaction Protocol | AITP](https://aitp.dev) - Version: 0.1.0

4. [Agent Network Protocol Technical White Paper - arXiv](https://arxiv.org/html/2508.00007v1)

5. [What is A2A protocol (Agent2Agent)?](https://www.ibm.com/think/topics/agent2agent-protocol) - The Agent2Agent (A2A) protocol is a communication protocol for artificial intelligence (AI) agents, ...

6. [LDP: An Identity-Aware Protocol for Multi-Agent LLM Systems](https://arxiv.org/pdf/2603.08852.pdf)

7. [Standard · Agora Protocol](http://agoraprotocol.org/docs/protocol/specification) - Below is the Working Standard for the Agora Protocol, structured in a style similar to IETF RFCs. It...

8. [ANP Agent Communication Meta-Protocol Specification (Draft)](https://agentnetworkprotocol.com/en/specs/06-anp-agent-communication-meta-protocol-specification/) - Meta-Protocol Layer Specification for ANP Agent Network Protocol. ... Meta-Protocol Negotiation Proc...

9. [Agora: a scalable multi-agent protocol for large language models](https://www.kdjingpai.com/en/agora/) - INTRODUCTION This study introduces Agora, a metacommunication protocol designed for Large Language M...

10. [Agent Communication Protocol (ACP)](https://github.com/i-am-bee/acp) - Agent Communication Protocol (ACP). PyPI - Version NPM - Version ... Developed by contributors to th...

11. [IPFS - Content Addressed, Versioned, P2P File System ( ...](https://arxiv.org/pdf/1407.3561.pdf) - door J Benet · 2014 · Geciteerd door 2793 — 2. Objects are content-addressed, by the cryptographic h...

12. [Content negotiation - HTTP | MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation) - In HTTP, content negotiation is the mechanism that is used for serving different representations of ...

13. [WebRTC SDP (Session Description Protocol) Details](https://dev.to/lucpattyn/webrtc-sdp-session-description-protocol-details--5593) - Inorder to understand what's going on during Webrtc initial data exchanges, we need to know in detai...

14. [Why We Need Schema Registry in Kafka - DEV Community](https://dev.to/jumptotech/why-we-need-schema-registry-in-kafka-3gek) - 1. The Big Picture: Who is Who? Think of your system like this: Kafka → the messaging...

15. [Agentic Plan Caching: Test-Time Memory for Fast and Cost-Efficient ...](https://arxiv.org/html/2506.14852v2)

16. [How to Build LLM Caching Strategies](https://oneuptime.com/blog/post/2026-01-30-llm-caching-strategies/view) - This guide covers three essential caching approaches: exact match caching, semantic caching, and pro...

17. [agora.common.memory - Agora Protocol](https://agoraprotocol.org/docs/python/common/memory) - ProtocolMemory Objects

18. [A Scalable Communication Protocol for Networks of Large Language Models | alphaXiv](https://www.alphaxiv.org/overview/2410.11905) - View recent discussion. Abstract: Communication is a prerequisite for collaboration. When scaling ne...

19. [Agora Protocol - Scalable Communication Between Agents](https://agoraprotocol.org) - An efficient and robust protocol for communication between LLM agents. ... Agents add the SHA1 hash ...

20. [The Future of Multi-Agent AI: Inside Google's A2A Protocol](https://npss-inc.com/2025/05/14/the-future-of-multi-agent-ai-inside-googles-a2a-protocol/) - Google recently unveiled a new protocol called A2A (Agent-to-Agent), a significant step toward stand...

21. [Beyond Self-Talk: A Communication-Centric Survey of LLM ...](https://arxiv.org/html/2502.14321v2) - Additionally, other emerging protocols such as Agent Communication Protocol (ACP) [93] , Agent Inter...

22. [Integrating A2A Protocol - Intelligent Agent Communication ...](https://dev.to/czmilo/integrating-a2a-protocol-intelligent-agent-communication-solution-for-beeai-framework-4e53) - IBM Research's Agent Communication Protocol (ACP) launched in March 2025 has been officially merged ...

23. [Introducing multiagent BeeAI](https://research.ibm.com/blog/multiagent-bee-ai) - BeeAI now has multiple agents, and a standardized way for them to talk ... agent communication proto...

24. [Which LLM Multi-Agent Protocol to Choose?](https://arxiv.org/pdf/2510.17149.pdf) - door H Du · 2025 · Geciteerd door 3 — Agora (Meta-Protocol). - Positioning: Minimal meta wrapper; se...

25. [Kafka Schema Registry & Avro: Introduction](https://www.lydtechconsulting.com/blog-kafka-schema-registry-intro.html) - This article is the first in a series of articles on the schema registry and Avro serialization. It ...

26. [Cybergov: What I learned running three AI agents as ...](https://karimjedda.com/cybergov-what-i-learned-running-three-ai-agents-as-blockchain-governance-delegates/) - Blockchain + deterministic settings + content-addressed storage = auditable AI decisions. Verificati...

27. [a content-addressed DAG for tracking what AI agents do](https://www.reddit.com/r/Zig/comments/1rj690d/agd_a_contentaddressed_dag_for_tracking_what_ai/) - agd is a content-addressed object store and causal DAG for recording agent behavior. It works like g...

28. [How to Build Version-Based Invalidation](https://oneuptime.com/blog/post/2026-01-30-version-based-invalidation/view) - File Changes. New Hash Generated. Different Cache Key. Old Cache Naturally Expires. This implementat...

29. [Upload Protocol](https://huggingface.co/docs/xet/upload-protocol) - Shards are used to communicate a “file upload” or registering the file in the CAS (Content Addressed...

30. [Implementing content negotiation based on HTTP headers - IBM](https://www.ibm.com/docs/sl/was-zos/9.0.5?topic=applications-implementing-content-negotiation-based-http-headers) - Representational State Transfer (REST) applications can return different representations of resource...

31. [Content negotiation - HTTP - MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Content_negotiation) - In HTTP, content negotiation is the mechanism that is used for serving different representations of ...

32. [WebRTC 102: #4 Understanding SDP Internals - Dyte](https://dyte.io/blog/webrtc-sdp-internals/) - In this article, we'll explore SDP — its meaning and how it works in WebRTC, and offer tips and best...

33. [How to Handle Schema Evolution with Kafka and Avro](https://oneuptime.com/blog/post/2026-01-24-handle-schema-evolution-kafka-avro/view) - A practical guide to managing schema changes in Apache Kafka using Avro serialization and Schema Reg...

34. [Automatic Prefix Caching - vLLM](https://docs.vllm.ai/en/v0.11.0/design/prefix_caching.html) - Automatic Prefix Caching¶. Prefix caching kv-cache blocks is a popular optimization in LLM inference...

35. [Context Engineering for Multi-Agent LLM Code Assistants Using ...](https://arxiv.org/html/2508.08322v1)

36. [AGORA: A Multi-Agent Communication Protocol](https://www.linkedin.com/posts/zaki-brahmi_agora-a-scalable-communication-protocol-activity-7331312415667634178-dfJP) - AGORA ... Protocol Documents (PDs) Agent Negotiation Protocol (ANP) Off-chain governance with on-cha...

37. [GitHub - ZeroXClem/agora-protocol: meta-protocol designed for scalable and efficient communication between networks of Large Language Models (LLMs)](https://github.com/ZeroXClem/agora-protocol) - meta-protocol designed for scalable and efficient communication between networks of Large Language M...

38. [ANP - Agent Network Protocol | 智能体通信协议](https://www.agent-network-protocol.com/specs/communication.html) - Open-source protocol for secure, decentralized communication between AI agents

39. [Advancing AI Negotiations: A Large-Scale Autonomous ...](https://arxiv.org/html/2503.06416v3) - Our findings revealed two primary sets of results that explain performance in AI agent negotiations:...

40. [A Multi-Agent LLM Negotiation System for Buyer–Seller ...](https://arxiv.org/html/2602.06008v1) - In this work, we introduce AgenticPay, a benchmark and simulation framework for studying multi-agent...

