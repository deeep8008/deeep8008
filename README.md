Ran check if profile repo exists locally

Here is a clean, minimalist, zero-goofy-badges version—pure GitHub-native markdown, sharp typography, inline tech tags, and your real numbers:

```markdown
### Deepak Reddy
**Backend Systems · Applied AI · Hyderabad, India**

CS (AI & ML) undergrad at CMR Institute of Technology (2027). I build durable backend infrastructure, concurrent data systems, and grounded AI developer tools. 500+ problems solved on LeetCode.

[LinkedIn](https://www.linkedin.com/in/deepak-reddy-a2bba9395/) · [LeetCode](https://leetcode.com/u/deepak_9080/) · [PyPI](https://pypi.org/project/yhwach/) · [Email](mailto:jinxdeep.dev@gmail.com)

---

### Selected Work

**[Yhwach](https://github.com/deeep8008/Yhwach-Autonomous-CLI-Coding-Agent-Docker-Sandbox)** — *Sandboxed CLI Coding Agent & MCP Server* ([PyPI](https://pypi.org/project/yhwach/))  
`Python` · `OpenRouter` · `Docker` · `FastMCP` · `Pytest`
- Resolves **45/50 (90.0%)** backend and algorithmic bug benchmarks in **4.48 avg turns** at **$0.0038/fix** with zero test-tamper bypasses.
- Hybrid `:free` → frontier model routing with an 18 RPM token-bucket limiter and `tool_call_id`-safe compaction lifted 15-bug pass rate from **80.0% → 100.0%** while cutting turns by **49%**.
- Hardened via `ast.parse()` patching, `--network none` Docker sandboxing, and **73** `pytest` suites.

**[Hermes](https://github.com/deeep8008/Hermes)** — *High-Concurrency Webhook Delivery Engine*  
`TypeScript` · `Fastify v5` · `PostgreSQL 16` · `Redis 7` · `Vitest`
- Durable webhook ingestion and delivery service using `ON CONFLICT (endpoint_id, idempotency_key)` deduplication (`409` on mismatch), `FOR UPDATE SKIP LOCKED` claiming, and `locked_until` crash-recovery leases.
- Atomic Redis Lua token-bucket rate limiter, timestamped `HMAC-SHA256` signing, SSRF IP/DNS guards, jittered backoff, and dead-letter replay.
- Verified across **12** Vitest unit, 3-worker-process, and chaos tests + CI; **1,200/1,200** events delivered (**0** lost, **0** duplicate `200`s) at **472 events/s** ingest and **356 events/s** E2E (`1,045ms` p95) under 5% injected `500`s.

**[SkillCheck.ai](https://github.com/deeep8008/SkillCheck.ai)** — *Evidence-Grounded Resume Analyzer* ([Live](https://skillcheck-ai.onrender.com))  
`Node.js` · `Express` · `MongoDB` · `React` · `OpenAI`
- Retrieval-first evaluation pipeline using 256-dim cosine similarity, strict `json_schema` outputs, and server-side quote-grounding checks before persistence.
- Memory-only 3 MB PDF extraction, per-user concurrency/cost caps, JWT + Google OAuth, and **33** `node:test` suites.

---

### Stack

| Area | Tools |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Java, Lua |
| **Backend & Data** | Node.js, Fastify, Express, PostgreSQL, Redis, MongoDB, MySQL, Zod, Pydantic |
| **AI & Agents** | Tool Calling, FastMCP, OpenRouter / OpenAI APIs, Embeddings, Evals |
| **Infra & Testing** | Docker, Docker Compose, GitHub Actions CI, Vitest, Pytest, `node:test` |

---

<sub>Outside work: [AniList](https://anilist.co/user/denji90801/) · [Letterboxd](https://letterboxd.com/deepak_8008/) · [Serializd](https://www.serializd.com/user/deepak8008/profile) · [Backloggd](https://backloggd.com/u/gene_669/) · [X](https://x.com/DeepakRedd95182)</sub>
```
