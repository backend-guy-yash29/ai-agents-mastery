# PLAN.md: AI engineering roadmap (Week 0 Python + 6 weeks)

**Rule for every unit:** Concept → build by hand → library → measure → write it down.
**Unit sizes:** `[S]` 15–30 min · `[M]` about 45 min · `[L]` about 90 min. There are no dates: do units in order, at whatever pace you have.
**Running topics:** 🧰 Harness milestone · 📏 Eval habit · 🧩 Capstone increment (see `CAPSTONE.md`) · 🎥 Vizuara lecture

---

## Week 0: Python for AI engineering (5 weekdays + 2 weekend days)
**Outcome:** fluent in the Python that AI code relies on. Full unit list, exercises and interview questions: [`learn/w0/README.md`](learn/w0/README.md).

| Day | Theme | Units |
|---|---|---|
| Mon | Memory, mutability and the data model: mutable vs immutable, pass-by-object-reference, shallow vs deep copy, GC and reference counting, dunder methods, `@dataclass` vs Pydantic | W0.1–W0.5 |
| Tue | Concurrency: `async`/`await`, event loop, `gather`, `TaskGroup`, `Semaphore`, `timeout`, GIL, thread vs process pools, `to_thread`, `asyncio.Queue` | W0.6–W0.10 |
| Wed | Iterators, generators and streaming: `yield`, async generators (token streaming), `itertools` (`islice`, `chain`, `batched`) | W0.11–W0.13 |
| Thu | Functions, decorators and context managers: closures, `wraps`, `@retry` and `@tool` decorators, `lru_cache`, `with` / `async with` / `contextmanager` | W0.14–W0.18 |
| Fri | Types, errors and packaging: `TypedDict`, `Protocol` (multi-provider), custom exceptions, `raise from`, `ExceptionGroup`, `uv` / Poetry / venv, `pyproject.toml` | W0.19–W0.21 |
| Sat | Rest of the AI-engineer toolkit: pytest + pytest-asyncio + respx, logging + `contextvars`, **FastAPI** (DI, SSE streaming, lifespan, settings), ruff/mypy, pathlib/json/datetime/numpy | W0.22–W0.26 |
| Sun | **Mini-project `async-fetch-service`** (FastAPI + async + Pydantic + decorators + tests) and a review quiz | W0.27–W0.28 |

- ✅ **Self-check:** answer the 10 interview questions at the end of `learn/w0/README.md`.

---

## Week 1: Async Python and LLM calls
**Outcome:** I can call LLMs reliably, concurrently and cheaply, and explain what happens on the wire.

- [ ] **W1.1 [S] Async recap (from Week 0):** event loop, I/O-bound vs CPU-bound. Re-run your Week 0 sequential-vs-concurrent timing against a real API.
- [ ] **W1.2 [S] Structured concurrency recap:** `gather` vs `TaskGroup`, cancellation, `asyncio.timeout`, now applied to LLM calls.
- [ ] **W1.3 [M] Limiting load:** `Semaphore` (concurrency) **and** a token bucket written by hand (requests per minute). Why one isn't enough.
- [ ] **W1.4 [S] Retries:** exponential backoff + jitter; which errors to retry (429, 5xx, timeouts) and which to fail fast on (400, 401).
- [ ] **W1.5 [M] LLM basics:** tokens, context window, pricing, stop reasons, usage fields, sampling. Count tokens for a real job description.
- [ ] **W1.6 [M] First calls:** one raw `httpx` POST to the Messages API, then the same with the SDK. The API keeps no memory: build a multi-turn chat by resending the history.
- [ ] **W1.7 [S] Streaming:** time to first token vs total latency; handling a stream that stops partway.
- [ ] **W1.8 [M] Structured outputs:** Pydantic schema → validate → retry/repair. Valid JSON can still be wrong.
- [ ] **W1.9 [S] Multimodal input:** send a PDF and an image and get structured data back.
- 🧰 **H0:** `LLMClient` wrapper: retries, timeouts, logs model/tokens/latency/$ per call.
- 🧩 **Capstone:** concurrent fetch + structured extraction of 100+ documents from a public source (job postings, arXiv papers, or blog posts, depending on the capstone) → Pydantic objects.
- 📏 **Eval habit:** read 20 extracted JDs by hand and write down every failure type in `evals/error_log.md`.
- ✅ **Self-check:** Why doesn't a semaphore of 5 prevent a 429 error? What happens to sibling tasks when one task in a `TaskGroup` fails?

## Week 2: The instruction layer, tool calling and workflows
**Outcome:** I can design prompts and tools deliberately and build every common workflow pattern.

- [ ] **W2.1 [M] The 6 elements of context** (system instructions, user input, history, retrieved knowledge, tool definitions, state/memory). The "LLM as an operating system" analogy. 🎥 Vizuara L1
- [ ] **W2.2 [M] System prompt anatomy:** identity, rules, output format, knowledge, tools. The *right altitude* principle. XML vs Markdown structure. 🎥 Vizuara L2
- [ ] **W2.3 [S] Start minimal, then add:** grow a prompt only in response to observed failures. Few-shot patterns.
- [ ] **W2.4 [L] Tool calling by hand:** Describe → Decide → Call → Return → Reason. Tool-use IDs, results, parallel calls, tool errors returned to the model. 🎥 Vizuara L4
- [ ] **W2.5 [M] Tool design:** names and descriptions are part of the prompt; overlapping tools; "death by a thousand instructions" (too many tools); arguments are **untrusted input**.
- [ ] **W2.6 [L] Workflow patterns (Anthropic):** prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser. One tiny build each.
- [ ] **W2.7 [M] MCP:** use an existing MCP server; understand tools / resources / prompts.
- [ ] **W2.8 [S] Prompt caching:** stable prefix first, changing content last; measure cache hits.
- 🧰 **H1:** tool registry, argument validation, step limit on the loop, errors returned as tool results.
- 🧩 **Capstone:** 3 real tools + a router workflow for your capstone's main requests.
- 🎯 **Decision checkpoint:** choose the capstone at the end of Week 2 (see `CAPSTONE.md`).
- 📏 **Eval habit:** 15 code-based eval cases: right tool chosen? valid arguments?
- ✅ **Self-check:** When is a workflow better than an agent? What exactly do you send back when a tool fails?

## Week 3: RAG, driven by measurement
**Outcome:** I can build hybrid retrieval and prove with numbers that it works.

- [ ] **W3.1 [M] Ingestion:** PDF/HTML parsing, tables, metadata. Pre-extract and verify rather than trusting the model to read images on the fly.
- [ ] **W3.2 [M] Chunking:** fixed, recursive, structure-aware, semantic. **Compare them on your own data.**
- [ ] **W3.3 [M] Embeddings:** cosine vs dot product vs Euclidean distance; semantic search by hand with numpy.
- [ ] **W3.4 [M] Vector database:** Chroma or pgvector, ANN/HNSW intuition, metadata filters. 🎥 Vizuara L3
- [ ] **W3.5 [L] BM25 from scratch** (~40 lines), then `rank_bm25`. Why it catches IDs and exact terms that vectors miss.
- [ ] **W3.6 [M] Hybrid search + Reciprocal Rank Fusion (RRF).**
- [ ] **W3.7 [M] Re-ranking:** cross-encoder over the top 50 → keep the top 5.
- [ ] **W3.8 [M] Contextual chunks:** prepend title/section to each chunk; parent-child chunks.
- [ ] **W3.9 [S] Query rewriting:** when it helps and when it adds noise.
- [ ] **W3.10 [M] Grounding:** citations, declining to answer, budgeting how much retrieved text goes into the window.
- [ ] **W3.11 [L] Retrieval evals (Jason Liu):** synthetic question→chunk pairs; Recall@k and MRR **split by question type**; faithfulness.
- 🧩 **Capstone:** the capstone's retrieval layer (hybrid + re-rank + citations) over its main collection of documents.
- 📏 **Experiment table:** dense / BM25 / hybrid / +re-rank / +contextual → recall@5 per setup, in `evals/rag_results.md`.
- ✅ **Self-check:** "Recall is 70%. What do you do first?"

## Week 4: Agents and harness engineering
**Outcome:** I can build an agent loop by hand, orchestrate workers, and debug failures from traces.

- [ ] **W4.1 [L] The agent loop by hand:** model → tools → append results → repeat; stop conditions (steps, tokens, time).
- [ ] **W4.2 [M] ReAct, planning, reflection:** when each helps and what it costs.
- [ ] **W4.3 [M] 12-Factor Agents:** own your prompts, control flow and context; small focused agents; human approval as a tool call.
- [ ] **W4.4 [M] Orchestration:** one agent vs orchestrator-workers vs multi-agent. Sub-agents are for keeping context separate, not for imitating an org chart.
- [ ] **W4.5 [M] Harness engineering:** the harness is loop + tools + permissions + approvals + sandbox + state + environment. What the harness *enforces* vs what the model *decides*. Most agent failures are harness failures.
- [ ] **W4.6 [L] Your own MCP server:** expose the capstone's data and search as MCP tools/resources.
- [ ] **W4.7 [L] Frameworks after building by hand:** rebuild the loop in LangGraph (plus one of the OpenAI Agents SDK / Claude Agent SDK). Compare control, debugging and lock-in.
- [ ] **W4.8 [M] Tracing:** a structured trace per run; read whole traces, not only final answers.
- 🧰 **H2:** full loop with budgets, approval gates for risky actions, a trace for every step.
- 🧩 **Capstone:** orchestrator + workers, with an approval gate on any action that has side effects.
- 📏 **Eval habit:** task success, wasted steps, cost per completed task; group failures into types.
- ✅ **Self-check:** Show one failure from your traces that was a harness problem, and the fix.

## Week 5: Memory and context engineering
**Outcome:** my agent stays effective over long tasks and gets better the more I use it.
Framework: LangChain's **Write / Select / Compress / Isolate**.

- [ ] **W5.1 [M] Economics of context:** context rot, "lost in the middle"; measure tokens per context element in your traces. 🎥 Vizuara L1 (rewatch)
- [ ] **W5.2 [M] Write:** scratchpads, progress files, to-do lists kept outside the window (structured note-taking).
- [ ] **W5.3 [M] Select:** load information just in time through tools; choose tools dynamically; rank memories by recency × relevance × importance.
- [ ] **W5.4 [L] Compress:** LLM summarisation, clearing old tool results, priority-based trimming, hierarchical compression. Compaction must be **recoverable** and must **never drop the original instructions**. 🎥 Vizuara L5
- [ ] **W5.5 [M] Isolate:** sub-agents with fresh context returning condensed results; **state schema isolation**; agents sharing files instead of context. 🎥 Vizuara L5
- [ ] **W5.6 [L] Memory types:** working, conversation, **entity**, semantic, **episodic**, procedural. Build them yourself (SQLite + vector index), then compare with Mem0 / LangGraph's memory store / Letta. 🎥 Vizuara L6
- [ ] **W5.7 [M] Memory lifecycle:** write, retrieve, update, resolve conflicts, **prune and decay**; evaluating memory; **memory poisoning**.
- [ ] **W5.8 [M] Learning from feedback:** your edits and ratings → stored preferences → retrieved next time. 🎥 Vizuara L8 (L10 optional)
- [ ] **W5.9 [L] Long-running harness (Anthropic):** an initializer sets up the environment, feature list and `progress.md`; each worker session reads progress, completes one task, commits, and records what changed.
- 🧰 **H3:** `ContextManager` (compaction trigger, clearing tool results, memory read/write) + initializer/worker setup.
- 🧩 **Capstone:** entity, episodic and preference memory; a long-running task that survives compaction.
- 📏 **Eval habit:** the same long task with naive context vs managed context → success, tokens, $.
- ✅ **Self-check:** Which of your memories should decay, and which never should? Why?

## Week 6: Evals as a system, security, and shipping
**Outcome:** a shipped, measured and hardened capstone.

- [ ] **W6.1 [M] LLM-as-judge:** write a rubric; **check the judge against your own labels** (true positive / true negative rates).
- [ ] **W6.2 [M] Regression suite:** one command runs every eval; add it to CI (GitHub Actions). A 70% pass rate on hard cases beats 100% on easy ones.
- [ ] **W6.3 [M] Threat model:** direct and indirect prompt injection, data exfiltration through tools, memory poisoning.
- [ ] **W6.4 [M] Defences:** least privilege, approval gates, sandboxing, PII and secrets handling, treating output as untrusted.
- [ ] **W6.5 [L] Red-team the capstone:** 20+ attacks (e.g. a fetched document containing "ignore previous instructions…"); fix; re-run evals.
- [ ] **W6.6 [M] Agentic engineering workflow:** PRD → sprint folders → atomic tasks → test-driven `/dev` → `/walkthrough`. 🎥 Vizuara L7, L9
- [ ] **W6.7 [L] Ship:** README with architecture diagram, measured numbers, failure analysis, demo recording.
- 🧰 **H4:** guardrails + eval hooks in the harness.
- 📏 **Final scorecard:** extraction accuracy · retrieval recall · **0 invented claims** · task success · cost per task · injection resistance.

---

## Running topics: how they grow

| | W1 | W2 | W3 | W4 | W5 | W6 |
|---|---|---|---|---|---|---|
| 🧰 Harness | H0 wrapper | H1 tool loop | (RAG pipeline) | H2 full loop | H3 context + long-running | H4 guardrails |
| 📏 Evals | Error analysis | Code checks | Retrieval metrics | Trace evals | Context A/B | Validated judge + CI |
| 🧠 Context | Token counting | 6 elements, instruction layer | Retrieval budget | Tool output size | Write/Select/Compress/Isolate | Instructions survive compaction |
| 🔐 Security | `.env` secrets | Untrusted tool arguments | Untrusted documents | Approval gates | Memory poisoning | Red team |
| 💰 Cost | Log per call | Prompt caching | Embedding cache | Budget per run | Compaction savings | Cost per completed task |

## Primary reading (one or two per week)
- W1: Python `asyncio` docs (TaskGroup, timeout); your provider's Messages API docs
- W2: Anthropic, *Building Effective Agents*; MCP docs; Vizuara L1, L2, L4
- W3: Jason Liu, *Systematically Improving RAG*; Vizuara L3
- W4: *12-Factor Agents* (HumanLayer); Anthropic agent posts
- W5: Anthropic, *Effective Context Engineering for AI Agents*; Anthropic, *Effective Harnesses for Long-Running Agents*; LangChain, *Context Engineering* + *Memory for Agents*; Vizuara L5, L6, L8
- W6: Hamel Husain, *Evals FAQ*; OWASP Top 10 for LLM Applications; Vizuara L7, L9
