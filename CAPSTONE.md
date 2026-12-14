# CAPSTONE.md: choosing the end-to-end agent

The capstone is **still open**. Weeks 1–2 build skills that apply to any option. **Decide at the end of Week 2**, before RAG, because the choice decides what you index in Week 3.

## What the capstone must do
Any option has to use **all seven topics** in a real way:

| Topic | Requirement |
|---|---|
| Async | Concurrent fetching/processing of 100+ items with rate limits |
| LLM calls | Structured outputs, streaming, multiple providers, multimodal where it fits |
| Tool calling | 3+ real tools, including your own **MCP server** |
| RAG | Hybrid retrieval + re-ranking + citations, with a measured recall@k |
| Agents | Orchestrator + workers, approval gates, traces |
| Memory / context | Entity, episodic and preference memory; one long task that needs compaction |
| Evals | One-command scorecard: quality, faithfulness, agent success, cost, injection resistance |

---

## The options

### A. CareerPilot: a job-search agent with memory
Researches AI-engineer job descriptions (FastAPI, agents, Python), finds which of your real experience matches each requirement, tailors honest resumes, tracks applications, learns from your edits, and applies only with your approval.
- **Strengths:** personally useful right now; built-in honesty eval ("0 invented claims"); job descriptions are a natural real-world prompt-injection test.
- **Weaknesses:** the RAG part (your evidence) is a small collection; job-board coverage depends on public APIs.
- Full spec: [`capstone/options/careerpilot.md`](capstone/options/careerpilot.md)

### B. Research tool: a deep-research and study copilot (NotebookLM-style, with agents)
You give it a question or a set of sources (papers, PDFs, URLs). It researches in parallel, builds a cited report, generates study material (summaries, quizzes, flashcards), and remembers what you've learned and where you're weak.
- **Strengths:** the strongest RAG and long-context practice; multimodal PDFs (tables, figures); deep research is the textbook case for orchestrator-workers and compaction.
- **Weaknesses:** crowded space. It needs a **niche** to stand out (e.g. AI-engineering papers only, or one certification syllabus).

### C. Blog app with MCP: an AI-native blogging platform
A FastAPI blog backend plus an **MCP server** that exposes posts, drafts, tags and analytics. An agent researches a topic, outlines, drafts in **your voice** (learned from your past posts and edits), adds citations, suggests SEO and internal links, and publishes only with your approval. Any MCP client (Claude Desktop, Claude Code, Cursor) can work with your blog.
- **Strengths:** **most FastAPI-heavy**, which matches the roles you're targeting; MCP server design is a highly marketable 2026 skill; RAG over your own posts gives internal linking and "have I written about this?"; preference memory (your writing style) is a clear demo; it also gives you a portfolio blog.
- **Weaknesses:** agent quality is harder to measure (style is subjective, so the judge must be validated carefully); more ordinary web-app work (auth, database, CRUD) that isn't AI learning.

### D. Other ideas worth considering
| Idea | One line | Unique angle |
|---|---|---|
| **Codebase onboarding agent** | Ask questions about any GitHub repo; it reads code, docs and issues and answers with file/line citations | Code-aware RAG, multiple tools, very useful to developers |
| **Personal knowledge agent ("second brain")** | Notes, bookmarks, highlights → searchable, connected, quizzes you | Memory-heavy, multimodal |
| **API/incident copilot** | Reads logs, runbooks and docs; proposes fixes for an incident; acts only with approval | Close to real AI-engineer jobs (ops agents), strong harness and safety story |

---

## How the options compare (1–5, my assessment)

| Criterion | A. CareerPilot | B. Research tool | C. Blog + MCP |
|---|---|---|---|
| Uses all 7 topics in depth | 4 | **5** | 4 |
| RAG depth | 3 | **5** | 4 |
| Agents / orchestration depth | **5** | **5** | 4 |
| Memory / context depth | 4 | **5** | 4 |
| FastAPI + MCP (your target stack) | 3 | 3 | **5** |
| Ease of measuring quality | **5** | 4 | 3 |
| Useful to you every day | **5** | 4 | 4 |
| Stands out in a portfolio | 4 | 3 (unless it has a niche) | **5** |
| Risk / external dependencies | 3 (job-board APIs) | **5** | 4 |

**Hybrid worth considering:** **C + B**: a blog platform whose agent *researches* (B's deep-research pipeline) and *writes* (C's voice memory), all exposed over MCP. That's the most complete fit for "FastAPI + agents + Python", at the cost of a bigger scope.

## How each option grows week by week

| Week | A. CareerPilot | B. Research tool | C. Blog + MCP |
|---|---|---|---|
| 1 Async + LLM calls | Fetch + extract 100+ job descriptions | Fetch + extract 100+ papers (arXiv API) | FastAPI skeleton; import and extract your posts / RSS feeds |
| 2 Tools + workflows | search_jobs, get_job, render_resume + router | search_papers, fetch_url, make_quiz + router | create_draft, list_posts, publish (gated) + router |
| 3 RAG | Job-description corpus + your evidence store | Paper/PDF corpus with figures and tables | Your posts + research sources; "related posts" |
| 4 Agents + MCP | Orchestrator: research → match → tailor | Orchestrator: plan → parallel researchers → writer | **MCP server** for the blog + research→draft agent |
| 5 Memory / context | Profile, applications, style from your edits | Learner model, long research runs | Writing-voice memory, long multi-source drafts |
| 6 Evals + security + ship | 0 invented claims, injection via job descriptions | Citation accuracy, recall, quiz quality | Validated style judge, injection via sources, publish gate |

## Decision checklist (end of Week 2)
- [ ] Which option would I still want to use after the 6 weeks?
- [ ] Do I have the data, or easy legal access to it?
- [ ] Can I write 30+ eval cases for it?
- [ ] Does it show the stack I want to be hired for?
- [ ] **Decision:** ______ → write `capstone/<name>/PRD.md`
