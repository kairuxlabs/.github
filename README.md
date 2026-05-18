# Kairux Labs

**Independent systems engineering lab exploring runtime infrastructure for autonomous AI workflows.**

---

## Core Thesis

Modern AI applications rarely fail because the model is incorrect.

They fail because infrastructure cannot preserve correctness under concurrency and failure.

**Specifics:**

- Orchestration becomes unstable under concurrent workloads
- State diverges across async boundaries without checksumming
- Latency amplification during GPU memory fragmentation
- Observability gaps make failure diagnosis impossible
- Recovery mechanisms don't exist for partial completion
- Event ordering breaks without queue semantics
- Duplicate processing corrupts idempotent operations

This lab focuses on solving infrastructure-level correctness, not model quality.

---

## Research Areas

This lab focuses on **runtime systems** for autonomous AI workflows—not chat interfaces, not API wrappers, not fine-tuned models.

### Runtime Orchestration
State consistency under asynchronous event delivery, partial failures, and concurrent tool execution. Specifically: checkpointing strategies, recovery semantics, idempotency guarantees.

### Event-Driven Queueing
Building queue systems that preserve event ordering, handle consumer backpressure, and guarantee at-most-once or exactly-once semantics without losing intermediate state.

### GPU Inference Scheduling
Managing inference throughput under constrained GPU memory. Dynamic batching without deadlock, graceful degradation on OOM, tail latency under burst traffic.

### Stateful Workflow Recovery
Multi-agent systems that recover state after orchestrator crashes, network partitions, or cascading failures. Checkpoint-based recovery vs. event replay.

### Observability and Debugging
Structured logging and distributed tracing that enable post-mortem analysis of failure cascades. Event replay for debuggability.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ INGRESS LAYER                                               │
│ (Webhooks, API Streams, Event Sources)                      │
│ ├─ Zalo OA Webhook Stream                                   │
│ ├─ Internal API Gateway                                     │
│ └─ External Event Sources                                   │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ QUEUE LAYER (Redis Streams)                                 │
│ ├─ Task Queue (FIFO, durability, consumer groups)           │
│ ├─ Event Stream (ordering guarantees)                       │
│ └─ Backpressure Handling (queue depth monitoring)           │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ RUNTIME ORCHESTRATOR                                        │
│ ├─ State Machine (LangGraph-based)                          │
│ ├─ Tool Execution (async, isolated)                         │
│ ├─ Retry Strategy (exponential backoff with jitter)         │
│ ├─ State Persistence (PostgreSQL with checkpoints)          │
│ └─ Session Recovery (from last checkpoint)                  │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
   ┌─────────┐  ┌──────────┐  ┌──────────────┐
   │ LOCAL   │  │ EXTERNAL │  │ VECTOR STORE │
   │ INFERENCE   │ API CALLS    │ (Retrieval)   │
   │ (CUDA)  │  │(LiteLLM) │  │ (pgvector)   │
   └─────────┘  └──────────┘  └──────────────┘
        │            │            │
        └────────────┼────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│ OBSERVABILITY                                               │
│ ├─ Distributed Tracing (OpenTelemetry)                      │
│ ├─ Event Logging (structured, immutable)                    │
│ └─ Runtime Metrics (queue depth, latency, failures)         │
└─────────────────────────────────────────────────────────────┘
```

### Key Design Constraints

| Layer | Constraint | Rationale |
|-------|-----------|-----------|
| **Queue** | Total ordering per session, no duplicate processing | State corruption without guarantees |
| **Orchestrator** | Idempotent state transitions, checkpointed recovery | Retries must not break consistency |
| **Inference** | Sub-100ms latency, handle GPU OOM gracefully | User-facing latency matters |
| **State Store** | ACID guarantees, snapshot-based recovery | Partial failures must be recoverable |
| **Observability** | Log every state transition, every retry, every failure | Post-mortems require complete history |

---

## Failure Modes Currently Being Explored

These are the concrete problems encountered while building stateful, event-driven systems:

- **Duplicate webhook replay** — Webhook retries cause duplicate processing; requires idempotency tracking
- **Consumer group deadlock** — Redis Streams consumer groups can deadlock when pending message counts exceed memory
- **GPU memory fragmentation** — Dynamic batching leaves GPU memory unusable; requires explicit defragmentation
- **State divergence after retry storms** — Rapid retries before state checkpoint can cause divergent workflows across replicas
- **Partial workflow recovery** — Orchestrator crash leaves intermediate tool state on external services; recovery is non-deterministic
- **Queue depth amplification** — Slow inference causes queue backlog; rapid ingress overflow can cause cascading failure
- **Concurrent session collision** — Concurrent webhooks for same session can race; requires session-level locking
- **Long-tail latency under load** — P99 latency degrades significantly when GPU batching queues exceed threshold

---

## Operational Targets

Systems in development are targeting:

| Target | Rationale |
|--------|-----------|
| < 2s end-to-end webhook response latency | User-facing, affects UX significantly |
| Exactly-once tool execution semantics | Duplicate API calls cause financial/data corruption |
| Recover workflow state within 5s after orchestrator restart | Operational recovery requirement |
| Queue durability across worker restarts | Prevents data loss during deployments |
| Sub-100ms GPU batching decision latency | Prevents queue depth explosion |
| Automated deadlock detection and circuit-breaking | Operational resilience |

These are not achieved uniformly across all systems yet. Progress is tracked per implementation.

---

## Current Research Direction

Active areas of exploration:

- Event replay for debugging orchestrator behavior
- Checkpoint-based recovery vs. event sourcing trade-offs
- Dynamic GPU scheduling under burst traffic
- Async runtime isolation to prevent task starvation
- Multi-session orchestration without global locking
- Queue semantics for exactly-once processing

This is not a finished product roadmap. These are active research areas where correctness trade-offs are being evaluated.

---

## Implementations and Experiments

### 1. [KX-AGENT-01] Autonomous Zalo Agent

**Status:** Prototype → Active Development

**Problem Explored:**
How do you maintain conversation state and tool execution semantics when webhooks deliver events out-of-order, drop sporadically, or duplicate?

**Architecture:**
- Zalo OA webhook ingestion with deduplication
- LangGraph-based conversation state machine
- Redis Streams for reliable event ordering
- PostgreSQL for session checkpoints
- Tool execution isolation (no cross-session state pollution)

**Constraints Handled:**
- Out-of-order webhook delivery
- Duplicate webhook retries
- Concurrent user sessions without deadlock
- Tool execution failures with graceful degradation
- Sub-2s response latency for appointment scheduling

**Use Cases:** Nail salons, spas, F&B customer support, SME automation

---

### 2. [KX-VISION-DATA] Review Intelligence Pipeline

**Status:** Research → Prototype

**Problem Explored:**
How do you build concurrent scraping pipelines that maintain throughput under rate-limiting, handle failures in individual workers, and aggregate results without data loss?

**Architecture:**
- Concurrent scraper pool with per-source rate limiting
- Async queue for deduplication
- Batch NLP processing on GPU
- PostgreSQL for idempotent result storage

**Constraints Handled:**
- Rate-limit backoff without losing data
- Worker failure without affecting pipeline
- GPU batching without memory overflow
- Large-scale data aggregation (10k+ reviews per run)

**Use Cases:** Competitive analysis, seller intelligence, product insights

---

### 3. [KX-WORKSPACE-RAG] Multilingual Document System

**Status:** Prototype

**Problem Explored:**
How do you build retrieval systems that handle multiple languages, extract structured data from unstructured documents, and maintain accuracy under large-scale indexing?

**Architecture:**
- Multilingual embedding model (local)
- Vector storage with pgvector
- Entity extraction pipeline
- Local LLM for context understanding

**Constraints Handled:**
- Multilingual semantic search without translation overhead
- Structured data extraction from PDFs
- Sub-500ms retrieval latency
- Batch indexing without service interruption

**Use Cases:** B2B documentation, export compliance, proposal generation

---

## Engineering Approach

> "AI is just a function call.  
> The real engineering is preserving correctness when that call fails."

### Operating Principles

1. **Correctness first, optimization second.**
   - Correctness: preserving state consistency, preventing data loss, ensuring idempotency
   - Optimization: latency reduction, throughput scaling, resource efficiency
   - Correctness failures are catastrophic. Optimization failures are recoverable.

2. **Failure modes drive design.**
   - Systems are designed around observable failure modes, not theoretical limits
   - Every major component has explicit fallback behavior
   - Recovery paths are tested before optimization paths

3. **Operational constraints are primary.**
   - Real-world constraints (queue saturation, GPU memory fragmentation, network latency) drive architecture
   - Demo-level performance is not useful. Production-level behavior is.
   - No synthetic benchmarks. Only operational measurements.

4. **Visibility into system behavior.**
   - You cannot improve what you cannot observe
   - Structured logging of every state transition, retry, and failure
   - Distributed tracing to identify bottleneck sources, not just symptoms

5. **Extreme authenticity.**
   - Prototypes are labeled as such. Production systems are labeled as such.
   - No artificial scale claims, no marketing benchmarks
   - Constraints and trade-offs are documented, not hidden

---

## Technology Choices

### Infrastructure
- **Queue:** Redis Streams (ordering guarantees, consumer groups)
- **Task Runtime:** Celery (distributed, failure recovery)
- **API Framework:** FastAPI (async-first, type-safe)
- **State Store:** PostgreSQL + Supabase (ACID, replication)
- **Vector Store:** pgvector (co-located with relational state)

### AI / Runtime
- **Orchestration:** LangGraph (typed state machines)
- **LLM Routing:** LiteLLM (multi-provider fallback)
- **Local Inference:** Ollama, local models (latency control)
- **GPU Compute:** CUDA + PyTorch (when needed)
- **TensorRT:** (experimental, for latency optimization)

### Systems
- **Language:** Python 3.11+ (async/await semantics)
- **Async Runtime:** AsyncIO (structured concurrency)
- **Containerization:** Docker (reproducibility)
- **Observability:** OpenTelemetry (distributed tracing)
- **Logging:** Structured logging (JSON, immutable)

---

## What This Lab Is NOT

- ❌ An AI chatbot company
- ❌ An AI automation agency
- ❌ A model fine-tuning service
- ❌ A no-code AI platform

---

## What This Lab IS

- ✓ Systems engineering focused on operational AI
- ✓ Infrastructure R&D for autonomous workflows
- ✓ Applied systems thinking at the intersection of AI + runtime
- ✓ Failure-oriented design for production environments

---

## How We Work

### Private Code / Public Architecture

**Core implementations** (orchestration logic, optimization layers, production systems) remain private to protect the lab's research direction.

**Public outputs** document:
- System topologies and architecture diagrams
- Engineering concepts and design patterns
- Infrastructure experiments and benchmarks
- System design philosophy and constraints

This approach allows us to think deeply without committing to public APIs too early.

---

## Scope & Authenticity

**This lab is exploratory.**

Most systems described here are:
- Active research (not production-ready)
- Prototypes with known limitations (not finished implementations)
- Experiments with uncertain outcomes (not proven solutions)

What this README is NOT:
- A product marketing document
- A pitch deck with inflated metrics
- A list of completed, production-deployed systems
- A framework or platform for external users

What this README IS:
- A technical snapshot of active research directions
- Documentation of infrastructure problems being explored
- Evidence that correctness and operations matter
- An invitation to other engineers interested in systems problems

No customers are mentioned because we are not selling anything. No benchmarks are cited because demo-scale numbers are not meaningful. No timelines are promised because exploration has inherent uncertainty.

---

## Contact & Status

**GitHub:** [github.com/kairuxlabs](https://github.com/kairuxlabs)

**Status:** Independent Engineering Lab — Vietnam-based

**Current Focus:** Exploring event-driven runtime patterns for multi-modal autonomous systems under operational pressure.

---

## Reading List (For Context)

If you're interested in similar thinking:

- **"Designing Reliable Systems"** — complexity at the boundary of asynchrony
- **"Streaming Systems"** — Akka, Kafka, event semantics
- **"The Art of Multiprocessor Programming"** — concurrency primitives
- **Event Sourcing & CQRS** — state reconstruction from events
- **Distributed Systems Papers** — consensus, failure modes, recovery

---

## License

Kairux Labs operates under independent research. Specific project licenses vary.

---

*Last updated: May 2026*

*An independent engineering lab, not venture-backed.*
