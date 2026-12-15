# Week 0: Python for AI Engineering

**Goal:** be fluent in the Python that AI-engineering code relies on, including async I/O, Pydantic, decorators, generators for streaming, typing and testing, before any LLM call in Week 1.

**Structure:** 5 weekdays (one theme each) + 2 weekend days (the rest of the AI-engineer toolkit, then a mini-project).
**Unit sizes:** `[S]` 15–30 min · `[M]` about 45 min · `[L]` about 90 min. If a day runs over, carry the remaining units forward; order matters more than the calendar.
**Every unit:** read → small exercise in `learn/w0/dayN/` → answer the check question out loud → one line in your journal.
**🤖 = why it matters in AI-engineering code.**

---

## Monday: Memory, mutability and the data model

- [ ] **W0.1 [M] Mutable vs immutable; pass-by-object-reference**
  - Names point to objects (`id()`, `is` vs `==`); which types are immutable (`int`, `str`, `tuple`, `frozenset`) and which are mutable (`list`, `dict`, `set`).
  - Python passes *references to objects*, so a function can change a list you pass in but can't rebind your variable.
  - **The mutable-default bug:** `def chat(msg, history=[])`, so every call shares one list.
  - 🤖 Conversation history and message lists are mutable lists of dicts; this bug leaks one user's chat into another's.
  - *Exercise:* write the buggy `chat()` function, show the leak, fix it with `history: list | None = None`.
- [ ] **W0.2 [S] Shallow vs deep copy:** `copy.copy`, `copy.deepcopy`, `list(x)`, `dict(x)`, `x[:]`; nested structures.
  - 🤖 Before trimming or redacting a message history for a retry, copy it, or you'll corrupt the original conversation.
  - *Exercise:* shallow-copy a `messages` list, edit a nested `content` field, and observe the original change.
- [ ] **W0.3 [S] Garbage collection and reference counting:** `sys.getrefcount`, what `del` actually does, reference cycles and the `gc` module, `weakref`.
  - 🤖 Large embedding arrays or cached documents stay in memory while anything references them, so long-running agents "leak" through caches.
- [ ] **W0.4 [M] Dunder methods:** `__init__`, `__repr__` (vs `__str__`), `__eq__` + `__hash__` (the contract: equal objects must hash equal; mutable objects usually shouldn't be hashable), `__call__`, `__len__`/`__iter__`/`__getitem__`, `__enter__`/`__exit__` (preview of Thursday).
  - 🤖 `__call__` makes tools/agents callable objects; `__hash__` decides what can be a cache or dict key; a good `__repr__` makes traces readable.
  - *Exercise:* a `Tool` class with `__call__`, `__repr__` and `__eq__`/`__hash__` by name.
- [ ] **W0.5 [M] `@dataclass` vs Pydantic `BaseModel`**
  - dataclass: `field(default_factory=list)`, `frozen=True`, `slots=True`, `order=True`. No validation.
  - Pydantic v2: validation and coercion, `Field(...)`, `field_validator`, `model_validate`, `model_dump` / `model_dump_json`, `model_json_schema()`.
  - 🤖 Pydantic is how LLM **structured outputs** get validated and how **tool JSON schemas** get generated. You'll use it every day.
  - *Exercise:* `Message(role: Literal["user","assistant","system"], content: str)` as a dataclass and as a BaseModel; feed both bad data; print `model_json_schema()` for a `SearchArgs` tool input.
- *(Optional skim)* `__slots__`, descriptors and properties; how Pydantic uses them.
- ✅ **Check:** Why is `def f(x=[])` a bug but `def f(x=())` isn't? When does a shallow copy break you?

## Tuesday: Concurrency and async execution

- [ ] **W0.6 [M] `async`/`await` and the event loop:** coroutine vs task, `asyncio.run`, `asyncio.create_task`, cooperative scheduling, **why `time.sleep()` or a sync HTTP call inside `async def` blocks everything**.
  - *Exercise:* fetch 20 URLs sequentially, then concurrently with `httpx.AsyncClient`, and time both.
- [ ] **W0.7 [M] `gather`, `Semaphore`, and friends:** `asyncio.gather(..., return_exceptions=True)`, `TaskGroup` (3.11+, cancels siblings on failure), `asyncio.Semaphore` to cap concurrency, `asyncio.timeout`, `asyncio.as_completed`.
  - 🤖 Every "process 500 documents with an LLM" job is gather + semaphore + timeout.
  - *Exercise:* 100 fake "LLM calls" (`asyncio.sleep(random)`) with at most 5 in flight; 10% fail at random; collect results and errors separately.
- [ ] **W0.8 [S] The GIL:** what it is, why threads don't speed up pure-Python CPU work, why they *do* help I/O (the GIL is released while waiting); Python's optional free-threaded builds (PEP 703) exist but aren't the default.
- [ ] **W0.9 [M] `ThreadPoolExecutor` vs `ProcessPoolExecutor`** (`concurrent.futures`), plus `asyncio.to_thread` / `loop.run_in_executor`.
  - Threads → blocking I/O and sync-only SDKs. Processes → CPU-heavy work (PDF parsing, local embeddings, tokenising large corpora).
  - *Exercise:* the same CPU-bound function (e.g. counting primes) with threads vs processes, timed; wrap a blocking function with `asyncio.to_thread` inside an async app.
- [ ] **W0.10 [S] `asyncio.Queue`:** producer/consumer workers with a bounded queue.
  - 🤖 This is the shape of ingestion pipelines (fetch → parse → embed) and of agent worker pools.
- ✅ **Check:** You have 1,000 PDFs to parse and 1,000 LLM calls to make. Which tool for which, and why?

## Wednesday: Iterators, generators and streaming

- [ ] **W0.11 [M] Iterators and generators:** the iterator protocol (`__iter__`/`__next__`), `yield`, `yield from`, generator expressions, laziness and memory (compare a list vs a generator over 10M items with `sys.getsizeof`).
  - 🤖 Reading a 2 GB file of documents line by line and chunking lazily keeps memory flat.
  - *Exercise:* `read_chunks(path, size, overlap)` as a generator.
- [ ] **W0.12 [M] Async generators:** `async def` + `yield`, `async for`, async comprehensions, closing (`aclose`).
  - 🤖 **LLM token streaming is an async generator.** FastAPI's `StreamingResponse` / server-sent events (SSE) consume one.
  - *Exercise:* `fake_llm_stream(text)` yields tokens with small delays; a consumer prints them live and measures time to first token.
- [ ] **W0.13 [S] `itertools`:** `islice`, `chain`, `batched` (3.12+), `groupby`, `tee`, `accumulate`.
  - 🤖 `batched(texts, 100)` is how you send embedding requests in batches; `islice` gives you top-k from a stream.
- ✅ **Check:** Why can't you iterate a generator twice? How would you send texts to an embeddings API 100 at a time, 4 batches concurrently?

## Thursday: Functions, decorators and context managers

- [ ] **W0.14 [S] Functions as objects:** closures, `*args`/`**kwargs`, keyword-only arguments (`*,`), `functools.partial`, `inspect.signature`.
- [ ] **W0.15 [M] Decorators and `@functools.wraps`:** a `@timed` decorator that logs duration; why `wraps` matters (name, docstring, signature); **decorating `async def` correctly** (check `inspect.iscoroutinefunction` and return an async wrapper).
- [ ] **W0.16 [M] Parameterised decorators** (a decorator factory, three levels of nesting):
  - `@retry(attempts=3, backoff=0.5, retry_on=(TimeoutError,))` with exponential backoff + jitter, for async functions.
  - `@tool(description="...")` that **registers** a function and builds its JSON schema from type hints. This is how agent frameworks define tools; you'll reuse it in Week 2.
- [ ] **W0.17 [S] `@lru_cache` / `@cache` / `@cached_property`:** arguments must be hashable; `cache_info()`; **gotcha:** `lru_cache` on an `async def` caches the *coroutine object*, not the result (you need your own async cache).
  - 🤖 Caching embeddings or prompt templates; knowing when a cache becomes a memory leak (Monday's lesson).
- [ ] **W0.18 [M] Context managers:** `with`, `__enter__`/`__exit__` (exceptions passed into `__exit__`), `@contextlib.contextmanager`, `@asynccontextmanager`, `async with`, `ExitStack`/`AsyncExitStack`.
  - 🤖 `async with httpx.AsyncClient()`, database sessions, temporary files, timing spans for traces, FastAPI's `lifespan`.
  - *Exercise:* a `timer("llm_call")` context manager (sync and async versions) that logs elapsed ms even when the block raises.
- ✅ **Check:** Walk through what happens when `@retry(attempts=3)` decorates a function: how many functions are defined, and when?

## Friday: Type hints, error handling and packaging

- [ ] **W0.19 [M] Type annotations:** `X | None` (= `Optional[X]`), `Union`, `Literal`, `TypedDict` (typed message dicts), `Protocol` (structural typing), `Callable`, generics (`TypeVar` / 3.12 `def f[T](...)`), `Annotated`; run `mypy` or `pyright`.
  - 🤖 **`Protocol` is how you support multiple LLM providers:** `class LLMProvider(Protocol): async def complete(self, messages: list[Message]) -> Completion: ...`. Anthropic and OpenAI adapters both satisfy it without inheritance.
  - *Exercise:* write that `LLMProvider` protocol + a `FakeProvider` that type-checks.
- [ ] **W0.20 [M] Custom exceptions and chaining:** an exception hierarchy (`LLMError` → `RateLimitError`, `ContextLengthError`, `ProviderUnavailable`), `raise ... from e` (keeps the original cause), `raise ... from None`, `try/except/else/finally`, **`ExceptionGroup` and `except*`** (what `TaskGroup` raises when several tasks fail), `logger.exception`.
  - 🤖 Your retry logic decides *by exception type* what to retry; good chaining makes 3 a.m. debugging possible.
- [ ] **W0.21 [M] Environments and dependencies:** `venv` (what it actually is), **`uv`** (`uv init`, `uv add`, `uv lock`, `uv run`, `uv sync`), Poetry (for comparison), `pyproject.toml` (project metadata, dependency groups, tool config), lockfiles, the `src/` layout, `.env` + `pydantic-settings`.
  - *Exercise:* turn `learn/w0` into a uv project with `httpx`, `pydantic`, `pytest`, `pytest-asyncio` and `ruff` as dependencies.
- ✅ **Check:** What's the difference between `raise X from e` and raising inside `except` without `from`? Why commit `uv.lock`?

---

## Saturday: The rest of the AI-engineer Python toolkit

- [ ] **W0.22 [M] Testing with pytest:** fixtures, `parametrize`, `tmp_path`, `monkeypatch`, **`pytest-asyncio`**, mocking HTTP with `respx`; testing LLM code with a fake provider (deterministic tests, no API costs).
- [ ] **W0.23 [M] Logging and context:** `logging` setup, levels, structured JSON logs, **`contextvars`** for request/trace IDs that follow you across `await` (thread-locals don't work in async).
  - 🤖 This is the base of the tracing you'll build in Week 4.
- [ ] **W0.24 [L] FastAPI essentials** (your target roles emphasise it):
  - Path/query/body parameters with Pydantic request and response models; `async def` endpoints; **dependency injection** (`Depends`); errors (`HTTPException`, exception handlers)
  - **`StreamingResponse` / SSE** fed by an async generator (Wednesday + FastAPI = streaming chat)
  - **`lifespan`** to create one shared `httpx.AsyncClient`; `BackgroundTasks`; config with `pydantic-settings`; auto-generated OpenAPI docs; `TestClient` / `httpx.AsyncClient` for tests
  - *Optional:* SQLite through SQLModel or SQLAlchemy (async)
- [ ] **W0.25 [S] Code-quality tooling:** `ruff` (lint + format), `mypy`/`pyright`, `pre-commit`.
- [ ] **W0.26 [S] Everyday data utilities:** `pathlib`, `json` (and `orjson`), timezone-aware `datetime`, `enum.StrEnum`, `re` basics, **numpy basics** for vectors (dot product, norms, cosine similarity), the groundwork for embeddings in Week 3.

## Sunday: Mini-project and review

- [ ] **W0.27 [L] Mini-project: `async-fetch-service`.** A small FastAPI service that brings the whole week together:
  - `POST /fetch` takes a list of URLs (or arXiv IDs) → fetches concurrently with **`Semaphore` + `asyncio.timeout`** on a shared client created in **`lifespan`**
  - `GET /stream` streams results back as they finish (**async generator + SSE**)
  - Pydantic request/response models; a **`@retry`** decorator; a **custom exception hierarchy** with `raise ... from`; a **`Fetcher` Protocol** with a real and a fake implementation; an `lru_cache`d settings object; a `timer` context manager logging JSON with a request ID from **`contextvars`**
  - **Tests** with pytest-asyncio + respx; **`uv`** project; `ruff` and `mypy` clean
  - 🤖 You'll extend this service in Week 1 by adding the `LLMClient` (H0) and the capstone's first data fetch.
- [ ] **W0.28 [M] Review:** `/quiz` across Week 0, then the interview questions below. Note weak spots under "Confusions to revisit" in `PROGRESS.md`.

---

## Interview questions this week should prepare you for
1. Explain pass-by-object-reference with an example that surprises people.
2. Why must `__hash__` be consistent with `__eq__`? What happens if a dict key changes after insertion?
3. dataclass vs Pydantic: when would you use each in an LLM app?
4. What does the GIL prevent, and why doesn't it matter much for LLM API calls?
5. `gather` vs `TaskGroup`: how do they behave when one task fails?
6. How do you call a blocking SDK from an async FastAPI endpoint without freezing the server?
7. Implement a retry decorator with exponential backoff that works on async functions.
8. How would you stream LLM tokens from a FastAPI endpoint to a browser?
9. What's a `Protocol`, and how would you use one to support several LLM providers?
10. Why do request IDs need `contextvars` rather than thread-locals in async code?

## Primary sources
- Python docs: [Data model](https://docs.python.org/3/reference/datamodel.html) · [asyncio](https://docs.python.org/3/library/asyncio.html) · [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html) · [itertools](https://docs.python.org/3/library/itertools.html) · [functools](https://docs.python.org/3/library/functools.html) · [contextlib](https://docs.python.org/3/library/contextlib.html) · [typing](https://docs.python.org/3/library/typing.html) · [contextvars](https://docs.python.org/3/library/contextvars.html)
- [Pydantic docs](https://docs.pydantic.dev/) · [FastAPI docs](https://fastapi.tiangolo.com/) · [uv docs](https://docs.astral.sh/uv/) · [pytest docs](https://docs.pytest.org/)
- Book, optional: *Fluent Python* (2nd ed.) by Luciano Ramalho, chapters on the data model, generators, decorators and concurrency.
