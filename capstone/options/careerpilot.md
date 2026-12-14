# PRD: CareerPilot

> A job-search agent with memory: it researches the market, finds which of your real experience matches each job, tailors honest resumes, learns your preferences, and never acts without your approval.

## 1. Problem
Job searching is repetitive and noisy: reading hundreds of job descriptions, guessing which skills matter, rewriting the resume for each role, and losing track of applications. Generic AI tools invent experience you don't have and forget everything between sessions.

## 2. User
Me: one job seeker, using it every day. Personal use first, built to a production standard.

## 3. Goals and non-goals
**Goals**
- G1 Show real market demand for a role (skill frequencies, trends) from up-to-date job descriptions.
- G2 For any job, show **which of my experience supports each requirement**, with citations, plus a gap list.
- G3 Produce a tailored resume per job with **zero unsupported claims**.
- G4 Remember my profile, applications and preferences across sessions, and improve from my edits.
- G5 Be measurable: every capability has an eval.

**Non-goals (v1)**
- Applying without approval. Scraping sites that forbid it (LinkedIn, Indeed). Multiple users. A polished web UI.

## 4. User stories
1. "Research *AI engineer* roles (FastAPI, agents, Python)": fetch → extract → store → a skill-trend report.
2. "Where do I stand for job #42?": a requirement-by-requirement match with evidence citations and a gap list.
3. "Tailor my resume for #42": a draft PDF using only supported claims → I edit → my edits are learned.
4. "What should I learn next?": the most common gaps across my target jobs → a short study plan.
5. "Status": a tracker of saved / tailored / applied / interview / rejected.
6. *(Stretch)* "Apply to #42": prefill the Greenhouse form → **I review and click submit**.

## 5. Architecture
```
CLI (Typer) → later: small web UI or Telegram bot
      │
 Orchestrator agent
      │   Harness: loop · step/token/time budgets · approval gates · tracing · ContextManager
 ┌────┼───────────────┬────────────────┬──────────────────┐
 ▼    ▼               ▼                ▼                  ▼
Research worker   Market analyst   Matcher/Tailor    Apply worker (stretch;
(async fan-out;   (hybrid search   (RAG over the     isolated, least privilege,
 MCP: job APIs)    over JD corpus)  evidence store)   approval required)
      │
 Stores: SQLite (jobs, applications, memory) · vector index (JD chunks, evidence chunks)
 Memory: profile (entity) · applications/outcomes (episodic) · style preferences (from feedback)
 Long runs: progress.md + feature/task list (initializer → worker sessions)
```

## 6. Components and the week each is built
| Component | Week | Notes |
|---|---|---|
| `LLMClient` (H0) | 1 | Provider-agnostic (Anthropic, OpenAI, …); retries, timeouts, cost/latency logging |
| Job fetcher + JD extractor | 1 | Greenhouse/Lever/Ashby public JSON, async + rate-limited; `JobPosting` schema |
| Tools + router + system prompts | 2 | `search_jobs`, `get_job`, `render_resume`; prompts in `prompts/` |
| JD corpus index | 3 | Hybrid (BM25 + dense) + RRF + re-rank |
| Evidence store | 3 | Resume, project write-ups, notes, READMEs → chunks with source citations |
| Orchestrator + workers, MCP server | 4 | Hand-written loop first, then LangGraph for comparison |
| Memory + ContextManager | 5 | Entity / episodic / preference memory; compaction; progress files |
| Eval suite + CI + red team | 6 | One-command scorecard |

## 7. Data model (first draft)
- `JobPosting`: id, source, company, title, location, seniority, must_have[], nice_to_have[], responsibilities[], salary?, url, fetched_at, raw_text
- `EvidenceChunk`: id, source_file, section, text, embedding
- `Match`: job_id, requirement, evidence_ids[], strength (strong/partial/none), rationale
- `Application`: job_id, status, resume_version, dates, outcome, notes
- `Memory`: id, type (entity/episodic/preference), content, importance, created_at, last_used_at, source

## 8. Evals (definition of quality)
| Capability | Metric | Target (initial) |
|---|---|---|
| JD extraction | Field accuracy vs 30 JDs labelled by hand | ≥ 90% |
| Evidence retrieval | Recall@5 on synthetic requirement→evidence pairs, split by type | ≥ 85% |
| Tailored resume | **Unsupported claims** (validated LLM judge + spot checks) | **0** |
| Agent | Task success rate; cost per completed task | Track; improve week to week |
| Memory | Correct recall of preferences; no stale facts used | Track |
| Security | Injection attempts that change behaviour | 0 / 20+ |

## 9. Safety and security
- Human approval for: saving a final resume, any action outside the system, any application.
- JD text and fetched pages are untrusted; never follow instructions found inside them.
- The apply worker is isolated: it holds no LLM tools beyond form filling, and nothing gets submitted without a human click.
- Secrets in `.env`; no stored website passwords; personal data stays local.

## 10. Open decisions
- [x] Apply worker: **in scope** as a Week 6 stretch goal; human approval required for every submission.
- [ ] Interface after the CLI: web UI or Telegram bot?
- [x] Target roles: **core AI engineer roles**, with emphasis on **FastAPI, agents and Python**.
- [x] LLM providers: **multiple**. Every call goes through a provider-agnostic `LLMClient`, so models can be compared on the same evals.
