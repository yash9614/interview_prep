# Persistent Systems — Forward Deployed Engineer (FDE) Interview

Real experience shared for the FDE role. Focus is practical AI engineering, client-facing problem solving, and production deployment of agentic systems.

**For a customer-support → tech transition:** Your strength is understanding real user pain, unclear requirements, and communicating trade-offs. Use that when answering client-facing and expectation-management questions.

---

## Round 1 — Practical Engineering and Problem Understanding

### 1. A customer wants to automate a business process using AI. How would you convert the business requirement into a technical solution?

**Key points:**
- Clarify the current process, pain points, success metrics, and constraints (data access, latency, compliance).
- Identify which steps are deterministic vs. which need judgment.
- Propose a narrow MVP (e.g., one high-volume step first).
- Map to technical building blocks: RAG for knowledge, tools for actions, human-in-the-loop for exceptions.

### 2. Design a voice AI pipeline using Speech-to-Text, an LLM, external tools, and Text-to-Speech.

**Key points:**
- STT → intent/entity extraction or agent loop → tool calls (CRM, knowledge base) → TTS.
- Handle interruptions, barge-in, and latency (streaming STT + early TTS).
- Add guardrails (PII masking, confirmation for actions) and fallback to human.

### 3. How would you decide between a traditional workflow and an autonomous AI agent?

**Key points:**
- Use a fixed workflow when steps are known and reliable.
- Use an agent when the next step depends on intermediate results or the path is variable.
- Prefer hybrid: agent for decision points, workflow for the rest. Always set step limits and HITL.

### 4. Explain embeddings, vector search, and RAG in the context of an enterprise application.

**Key points:**
- Embeddings turn text into vectors for semantic similarity.
- Vector search retrieves relevant chunks from company docs, tickets, policies.
- RAG = retrieve → augment prompt → generate. Critical for grounding answers in private data and reducing hallucinations.

---

## Round 2 — Hands-on Coding and Integration

### 1. Build a FastAPI endpoint that accepts a document, processes it asynchronously, and returns a job ID.

**Key points:**
- Accept upload → store file → enqueue job (Celery / background task / queue) → return job_id immediately.
- Status endpoint to poll progress. Handle large files and validation.

### 2. How would you integrate an LLM with external REST APIs and enterprise databases?

**Key points:**
- Tool calling / function calling with typed schemas.
- Least-privilege credentials, timeouts, retries with backoff, circuit breakers.
- Structured output (Pydantic) for reliability. Log all calls.

### 3. How would you implement a multi-agent workflow with memory, tool calling, and error handling?

**Key points:**
- Supervisor or router agent + specialist agents.
- Short-term memory (conversation / task state) + long-term (vector or DB).
- Try/except around tools, max steps, fallback to human, and clear error messages.

### 4. How would you debug latency and failures in a system involving multiple APIs and AI services?

**Key points:**
- Trace every stage (STT, retrieval, LLM, tool calls, TTS).
- Measure p50/p99 latency per component.
- Check logs, metrics, and traces. Common issues: slow retrieval, large prompts, rate limits, cascading failures.

---

## Round 3 — Client Deployment and System Design

### 1. Design a secure enterprise AI assistant that connects to multiple customer data sources.

**Key points:**
- Auth (SSO, least privilege), data isolation, audit logs.
- Connectors / MCP for sources. RAG over private docs + tools for live data.
- Guardrails for PII, prompt injection, and output filtering.

### 2. How would you deploy the same agentic AI solution across AWS, Azure, and GCP?

**Key points:**
- Use portable components (containers, managed queues, object storage, vector DBs available on all three).
- Abstract cloud-specific services behind interfaces.
- CI/CD that targets the customer’s preferred cloud.

### 3. A customer reports that the AI solution works in the POC but fails under production traffic. How would you investigate?

**Key points:**
- Compare load, data volume, and concurrency.
- Check rate limits, timeouts, database connection pools, and cold starts.
- Look at error rates, latency spikes, and resource saturation. Add caching, async processing, and horizontal scaling where needed.

### 4. How would you manage customer expectations, technical trade-offs, and delivery timelines when requirements are unclear?

**Key points (leverage support experience):**
- Ask clarifying questions early. Document assumptions.
- Propose a phased approach with clear success criteria for the first slice.
- Be transparent about trade-offs (accuracy vs. latency, cost vs. freshness).
- Regular demos and feedback loops. Under-promise, over-deliver on the agreed scope.

---

## Relevant Concepts in This Repo

- RAG and agents: [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md), [ML_SYSTEM_DESIGN_PATTERNS.md](ML_SYSTEM_DESIGN_PATTERNS.md)
- System design basics: [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md), [ALGOMASTER_SYSTEM_DESIGN_STARTER.md](ALGOMASTER_SYSTEM_DESIGN_STARTER.md)
- Agentic patterns: see linked notes in agentic-ai-learning-path

---

*Source: Shared Persistent Systems FDE interview experience. Condensed for practical prep.*
