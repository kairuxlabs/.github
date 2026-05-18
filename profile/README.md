# Kairux Labs

<p align="center">
  
  <strong>Runtime infrastructure for autonomous AI systems</strong><br>
  Systems engineering lab · Vietnam
</p>

---

## What We Build

We explore **runtime systems** for autonomous AI workflows—not chatbots, not API wrappers, not prompt engineering.

**Focus areas:**
- Event-driven orchestration under failure
- State consistency across async boundaries
- GPU inference scheduling under memory constraints
- Workflow recovery and checkpointing strategies
- Observability for debugging distributed systems

---

## Core Insight

> AI rarely fails because the model is wrong.
> 
> **It fails because infrastructure cannot preserve correctness under concurrency and failure.**

---

## Problem Space

Modern AI systems encounter these infrastructure problems:

- **Webhook replay causing duplicate processing** → Requires idempotency tracking
- **Queue deadlock under high concurrency** → Requires careful consumer group semantics
- **GPU memory fragmentation during dynamic batching** → Requires explicit defragmentation
- **State divergence after retry storms** → Requires checkpoint consistency
- **Partial workflow recovery after crashes** → Requires event replay or event sourcing
- **Queue amplification during slow inference** → Requires backpressure handling
- **P99 latency degradation under load** → Requires batching decision optimization

These are the problems we're actively solving.

---

## Research Areas

### Runtime Orchestration
Designing state machines that maintain consistency under asynchronous event delivery, partial failures, and concurrent tool execution.

**Technologies:** LangGraph, Redis Streams, Async/await, PostgreSQL checkpointing

### Event-Driven Queueing
Building queue systems that preserve ordering, handle backpressure, and provide exactly-once semantics without data loss.

**Technologies:** Redis Streams, Celery, Queue theory (FIFO, consumer groups)

### GPU Inference Scheduling
Managing throughput under constrained GPU memory. Dynamic batching, graceful degradation, burst traffic handling.

**Technologies:** CUDA, PyTorch, TensorRT, AsyncIO batching

### Observability & Debugging
Structured logging and distributed tracing for post-mortem analysis of failure cascades. Event replay for debugging.

**Technologies:** OpenTelemetry, Structured logging, Event sourcing patterns

---

## Active Implementations

| Project | Status | Problem | Tech Stack |
|---------|--------|---------|-----------|
| **[KX-AGENT-01]** Zalo Autonomous Agent | Prototype → Development | Webhook deduplication, session state consistency | LangGraph, Redis, AsyncIO |
| **[KX-VISION-DATA]** Review Intelligence Pipeline | Research → Prototype | Concurrent scraping + batch NLP under rate limits | AsyncIO, PyTorch, pgvector |
| **[KX-WORKSPACE-RAG]** Multilingual RAG Engine | Prototype | Multilingual retrieval at scale | Embeddings, pgvector, Local LLMs |

**Status key:**
- `Prototype` = Early, known limitations
- `Development` = Active refinement, experimental
- `Research` = Exploring approaches, uncertain outcomes

---

## Current Research Targets

*These are operational requirements we're targeting, not claimed achievements:*

| Requirement | Target | Why It Matters |
|------------|--------|-------------------|
| End-to-end latency | < 2s webhook response | User-facing, UX critical |
| Execution semantics | Exactly-once tool calls | Prevents duplicate API transactions |
| Crash recovery | < 5s workflow resumption | Operational resilience |
| GPU efficiency | Sub-100ms batching decisions | Prevents queue depth explosion |
| Queue reliability | Durable across restarts | Data loss prevention |

Not uniformly achieved yet. Trade-offs are being evaluated per system.

---

## Operating Philosophy

1. **Correctness before optimization** — State consistency > latency reduction
2. **Failure modes drive design** — Every component has explicit fallback behavior
3. **Operational constraints are primary** — Real constraints > synthetic benchmarks
4. **Visibility enables improvement** — Structured logging > print debugging
5. **Extreme authenticity** — Prototypes labeled as such, no marketing benchmarks

---

## Repository Structure

```
kairuxlabs/
├── .github/
│   └── profile/README.md          (this file)
├── docs/
│   ├── ARCHITECTURE.md            (system topology)
│   ├── EVENT_FLOW.md              (webhook to inference)
│   ├── FAILURE_MODES.md           (known failure patterns)
│   └── RESEARCH_LOG.md            (active investigations)
├── experiments/
│   ├── async-orchestrator/        (state machine exploration)
│   ├── event-replay-system/       (debugging infrastructure)
│   └── gpu-batching-scheduler/    (inference scheduling)
└── notes/
    ├── queue-semantics/
    ├── recovery-patterns/
    └── observability-design/
```

---

## Key Repositories

Coming soon:

- **`kairuxlabs/runtime-architecture`** — System topology, design decisions, failure mode analysis
- **`kairuxlabs/event-orchestration`** — LangGraph patterns for stateful AI workflows
- **`kairuxlabs/queue-reliability`** — Redis Streams semantics, consumer group strategies
- **`kairuxlabs/gpu-scheduling`** — Dynamic batching, memory management, degradation handling
- **`kairuxlabs/observability-design`** — Distributed tracing, structured logging, event replay

These are **architecture repos**, not product repos. Code is illustrative, not production systems.

---

## Not What We Build

❌ AI chatbot platforms  
❌ Prompt engineering tools  
❌ Fine-tuning services  
❌ Wrapper SaaS products  
❌ No-code automation platforms  

---

## What We Actually Do

✓ Explore runtime systems problems  
✓ Document infrastructure patterns  
✓ Share engineering constraints and trade-offs  
✓ Build experimental systems to validate approaches  
✓ Create observability and debugging tools  

---

## Scope

**This is an exploratory lab, not a product company.**

- Systems here are prototypes, experiments, or evolving architectures
- Code examples are illustrative, not production-ready
- No customers, no SLAs, no product timelines
- All work is independent research

**Credibility comes from:**
- Authentic problem statements
- No fake benchmarks or metrics
- Clear constraint documentation
- Engineering rigor in exploration

---

## Inspiration

This lab's thinking is influenced by:

- **Distributed systems fundamentals** — consensus, failure modes, recovery strategies
- **Queue theory** — FIFO semantics, backpressure, consumer group dynamics
- **Event sourcing** — immutable event logs, state reconstruction
- **Observability patterns** — structured logging, distributed tracing, event replay
- **GPU computing** — memory management, batching, resource constraints

---

## Contact

**Status:** Independent Engineering Lab — Vietnam  
**Vibe:** Founder-engineer exploring systems problems  
**Recruiting:** Early-stage collaborators interested in runtime systems  

If you're interested in these problems, open an issue or discussion.

---

<p align="center">
  <em>Last updated: May 2026</em><br>
  <em>An independent engineering lab, not venture-backed</em>
</p>
