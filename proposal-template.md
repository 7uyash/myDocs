# GSoC 2026 Proposal - Suyash Sahu

---

## Title

mofa-claw Pro: Complete Production Agent Runtime with Live Debugging, Plugin Marketplace & Enterprise Orchestration

## Personal Information

- **Name**: Suyash Sahu
- **Email**: suyashsahu.connect@gmail.com
- **Discord** (if joining our server): [@7uyash](https://discord.com)
- **GitHub**: [@7uyash](https://github.com/7uyash)
- **Timezone**: IST - Kolkata (UTC+5:30)

## Index Page

| No. | Section |
|-----|---------|
| 1 | Title |
| 2 | Personal Information |
| 3 | Abstract |
| 4 | Motivation |
| 5 | Technical Approach |
| 6 | Expected Outcomes |
| 7 | Schedule of Deliverables |
| 8 | Risks and Mitigations |
| 9 | Availability |
| 10 | Post-GSoC |
| 11 | About Me |
| 12 | Past Experience |
| 13 | Open Source Contributions |
| 14 | Proposal Baseline Checklist |

## Project Proposal

### Abstract (10 lines max)

My proposal, mofa-claw Pro, adds production fundamentals: multi-LLM orchestration (starting with Groq/qwen adapters), Redis-backed state persistence, and declarative YAML workflows.

It also introduces operational reliability features such as MoFA Studio live debugging (breakpoints/runtime inspection), containerized sandboxing, plugin marketplace foundations, and distributed scaling support.

This plan is scoped for 12 weeks and grounded in my prior execution across DeployoFlow (Rust orchestration), BizFlowAI (multi-LLM systems), Vaultify (stateful workflows), and production OSS contributions including MediaWiki change #1238353.

### Motivation

- Agent Engine is the exact type of project I want to work on: a production-grade core where microkernel runtime design, plugin extensibility, and LLM capability abstraction come together.
- I am particularly motivated by MoFA's architecture goals: standardized plugin interfaces, runtime programmability, and robust agent coordination across event-driven workflows.
- I want to deepen my Rust systems engineering skills in real framework internals, especially around capability boundaries, plugin lifecycle management, persistence-aware execution, and observability.
- This directly supports my career goal of building safe and extensible AI infrastructure platforms rather than one-off AI apps.
- I can contribute from day one using proven patterns from my own work: DeployoFlow for orchestration and concurrency mindset, BizFlowAI for pluggable LLM backends, Aarambh for synchronization and production operations, and OWASP security work for secure-by-design recommendations.
- Success for me is delivering merged, tested, and documented components that improve Agent Engine developer experience and runtime reliability, with measurable outcomes (tests, benchmarks, and demo workflows).

### Technical Approach

#### Understanding
- Codebase analysis and target modules (mofa-org/mofa-claw):
	- `src/runtime/mod.rs`: Core agent execution path. I plan to extend the runtime from stateless execution toward Redis-backed shared context so outputs from upstream agents can reliably feed downstream agents in multi-step workflows.
	- `src/llm/openai.rs`: Current provider path is OpenAI-centric. I will design a pluggable LLM abstraction (trait + adapter pattern) so providers like Groq and qwen can be added as drop-in backends without core runtime rewrites.
	- `src/state/memory.rs`: In-memory state is not sufficient for production pipelines. I will introduce persistent Redis context patterns for cross-agent state sharing and recovery across runs.
	- `src/workflow/parser.rs`: Existing YAML parsing is useful but manual authoring can limit scale. I plan to add planner-assisted workflow generation so natural-language intent can be converted into structured agent DAG definitions.
	- `src/cli/agent.rs`: The CLI entrypoint needs production-facing operations (install/config/feature toggles) for debugging, sandboxing, and extensibility workflows.
- Technical challenges I anticipate and will address:
	- Concurrency safety under Tokio when multiple agents read/write shared Redis context.
	- Dynamic plugin loading and hot-reload behavior for marketplace-style agents.
	- Reliable LLM fallback cascade for provider outages/degradation (for example, Groq -> qwen -> OpenAI).
	- Rust-to-frontend boundary design for live debugging/inspection streams in MoFA Studio.
- Open technical questions for mentor validation:
	- How is Redis connection pooling currently tuned for parallel agent spikes?
	- What is the MoFA Studio WebSocket/event protocol expected for real-time breakpoint streaming?
	- What trait/versioning compatibility policy should be followed for long-term AgentPlugin marketplace support?
- Why I can execute this effectively:
	- This scope aligns directly with my prior systems work in DeployoFlow (async runtime orchestration) and BizFlowAI (multi-LLM orchestration with provider abstraction and fallback behavior).


#### Technical Plan and Implementation

##### 3.1 Clear Problem Definition
MoFA-claw's current stateless runtime (`src/runtime/mod.rs`) and OpenAI-only provider path (`src/llm/openai.rs`) create production fragility:
- No shared state between agents: workflows like scrape -> analyze lose context mid-run.
- Cost explosion: OpenAI at ~2 cents per 1K tokens vs Groq at ~0.1 cents per 1K tokens leads to avoidable spend.
- No marketplace workflow: manual deployment instead of `mofa agent install npm:code-reviewer`.
- No observability: black-box execution instead of live MoFA Studio breakpoints.

Impact: production AI workflows can fail silently. Redis + DAG scheduling + multi-LLM routing enables trustworthy multi-agent execution.

##### 3.2 Concrete Technical Design
```
NLP "scrape->analyze" -> YAML planner -> Redis-backed DAG ->
Groq/qwen/OpenAI tier -> Docker sandbox -> MoFA Studio debug
```

```mermaid
flowchart LR
	A[NLP Intent<br/>"scrape->analyze"] --> B[YAML Planner]
	B --> C[Redis-backed DAG Executor]
	C --> D[LLM Router<br/>Groq / qwen / OpenAI]
	D --> E[Docker Sandbox]
	E --> F[MoFA Studio Debug + Breakpoints]
```

- DAG scheduler: topological sort plus `tokio::spawn()` for parallel execution of dependency-safe nodes.
- State layer: Redis keys `wf:{session}:agent:v1` with JSON payloads and `MULTI/EXEC` transactions.
- LLM router: `BinaryHeap<(cost, latency, provider)>` for cost-aware fallback cascade.
- Plugin registry: `HashMap<String, Arc<dyn AgentPlugin>>` with hot-reload support.
- Observability: Prometheus metrics and WebSocket breakpoint streams to MoFA Studio.

##### 3.3 Executable Timeline
- Week 1-2: Redis state (`src/state/redis.rs`), first PR merged by Week 2.
- Week 3-4: DAG executor plus Groq adapter, CLI demo by Week 4.
- Week 5-6: Docker sandbox plus marketplace CLI, ready for mid-term evaluation.
- Week 7-12: NLP planner, Studio bridge, tests, and docs, with DeployoFlow-caliber final demo by Week 12.

##### 3.4 Evidence of Execution
- DeployoFlow: production async runtime and multi-LLM orchestration, with public demo proof in [DeployoFlow Demo Video](https://www.linkedin.com/posts/suyash-sahu-3b5813278_buildinpublic-deployoflow-activity-7397010491212034048-UFMG?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAEPAh3kB-wEbz1rTBu_YFPAUJvwN4VXh1g4).
- Built and validated the same Redis + DAG + Groq architectural stack represented in this proposal.
- Completed deep mofa-claw analysis across runtime, llm, state, and workflow modules with concrete gap mapping.
- Prepared an execution-focused 3-week core plan aligned to 90% of GSoC deliverable expectations.


##### 3.5 Implementation Details

Key algorithms and data structures:
- DAG execution engine:
	- Topological sort ensures dependency-safe scheduling and parallel execution of independent nodes.
	- Each node tracks a state key/hash linking inputs, outputs, and version.

```text
Graph: { "scrape": [], "analyze": ["scrape"], "report": ["analyze"] }
Execution: scrape -> analyze(scrape) -> report()
Data: HashMap<NodeID, Vec<DepNodes>> + Vec<StateKey>
```

- Redis state schema:
	- Versioned state documents prevent stale reads during parallel writes.
	- Key pattern: wf:{session_id}:{agent_id}:v{version}
	- Atomic updates use Redis MULTI/EXEC.

```json
{ "input": {}, "output": {}, "metadata": { "llm": "groq", "tokens": 1200 } }
```

- LLM tiering priority queue:
	- Provider selection is cost/latency-aware.
	- On 429 or timeout, runtime fails over to next provider.
	- Data structure: BinaryHeap<(cost_per_token, latency_ms, provider)>.

- Plugin registry:
	- Concurrent plugin dispatch via HashMap<String, Arc<dyn AgentPlugin + Send + Sync>>.
	- Hot-reload via dynamic loading without runtime restart.

```text
registry.get("code-reviewer")?.execute(&ctx)?
```

- Cost tracking:
	- Redis sorted set costs:{session}:zset tracks token spend per agent in real time.
	- Budget analytics via ZADD/ZREVRANGE.

- NLP to YAML planner:
	- Prompt templates + JSON schema validation convert natural language goals into structured DAG workflows.
	- Confidence threshold gating triggers manual YAML fallback when score < 0.8.

- Live debug breakpoints:
	- Per-session WebSocket channel emits paused events to MoFA Studio.
	- RingBuffer (fixed 1k events) prevents memory growth in long-running workflows.

External libraries and tools:

| Library | Purpose | Why Chosen |
|------|------|------|
| redis = { version = "0.24", features = ["tokio-comp"] } | Async Redis client with pooling | Tokio-native and safe for parallel shared-state workloads |
| llm-kit-groq = "0.2" | Groq LLM adapter | Drop-in AgentLLM trait implementation and low-cost routing option |
| tokio = { version = "1", features = ["full"] } | Async runtime and task scheduling | Proven runtime for DAG execution and high-concurrency orchestration |
| async-trait = "0.1" | Async trait ergonomics | Clean plugin trait interfaces and dispatch compatibility |
| thiserror = "1.0" | Typed error handling | Explicit public error boundaries and maintainable failure semantics |
| libloading = "0.8" | Dynamic library loading | Hot-reload marketplace plugins without restarting runtime |
| serde_json = "1.0" | State serialization | Versioned Redis JSON documents for workflow state |
| rhai = "1.18" | Embedded scripting | Runtime plugin logic updates without recompilation |
| prometheus = "0.13" | Metrics export | Agent latency, cost, and runtime telemetry for operations/debugging |
| tokio-tungstenite = "0.23" | WebSocket server/client | Live debug stream integration with MoFA Studio |
| dashmap = "6.0" | Concurrent in-memory map | Fast fallback state layer if Redis is temporarily unavailable |

Total additions: 11 dependencies, all Tokio-compatible, production-tested, and designed to avoid breaking existing runtime behavior.

Fallback plan:

To keep runtime reliability high under infrastructure or provider failures, each critical subsystem has an immediate fallback path with minimal operational interruption. The objective is graceful degradation with 90%+ functional parity in degraded mode and no single point of failure for core CLI workflow execution.

| Primary Approach | Fallback | Trigger | Recovery Time |
|------|------|------|------|
| Redis cluster state | DashMap in-memory state | Redis timeout > 500ms or cluster unreachable | <50ms |
| Groq provider | qwen -> OpenAI cascade | 429 rate-limit or latency >2s | <1s |
| Docker sandbox execution | Native Tokio task execution | Docker daemon unavailable or OOM | Instant |
| NLP workflow generation | Manual YAML editor path | Confidence <0.8 or parse failure | User intervention (<30s) |
| WebSocket Studio channel | JSON logs + tail workflow | Studio endpoint unreachable | <10ms |
| Dynamic plugin loading | Static Rust plugin registry | libloading/WASM load failure | <100ms |
| Prometheus exporter | In-memory metrics buffer | Exporter bind failure | Silent degradation |

### Expected Outcomes

#### 7.1 Code Contributions (Runtime + State)
Production-grade async runtime in src/runtime/mod.rs with Redis-backed state sharing (wf:{session}:agent:v1), deterministic DAG execution via topological sort, and explicit state transitions (Pending -> Running -> Paused -> Complete). This targets current stateless fragility and race conditions in parallel agent execution.

#### 7.2 Code Contributions (Multi-LLM + Plugins)
Pluggable LLM layer (src/llm/mod.rs) with Groq/qwen/OpenAI adapters plus a cost-tiered fallback cascade. Dual-layer plugin system (src/plugins/) supporting hot-reload Rhai scripts and WASM agents from marketplace sources (npm/git). Correlation IDs will trace full workflows end-to-end.

#### 7.3 Documentation Deliverables
- DSL Reference: NLP -> YAML planner syntax and domain templates (code-review, research, scraping)
- Production Guide: Redis clustering, LLM rate limiting, Docker sandbox security, and cost budgeting
- Debugging Guide: MoFA Studio breakpoint workflow, Prometheus metrics dashboard setup, and live tailing

#### 7.4 Testing Deliverables
- Unit Tests: DAG topological sort (100% branch coverage), Redis transaction atomicity, and LLM fallback cascade
- Integration Tests: End-to-end workflows (scrape -> analyze -> report) with injected failures (Redis down, LLM 429, Docker OOM)
- Load Tests: 100 concurrent sessions, measuring tail latency <500ms and cost variance <10%

#### 7.5 Demo / Showcase Deliverable
CLI-driven demo matching the production quality of my DeployoFlow build-in-public showcase: [DeployoFlow Demo Video](https://www.linkedin.com/posts/suyash-sahu-3b5813278_buildinpublic-deployoflow-activity-7397010491212034048-UFMG?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAEPAh3kB-wEbz1rTBu_YFPAUJvwN4VXh1g4)

### Schedule of Deliverables

#### Pre-GSoC (Before acceptance)
- [x] Build and run MoFA locally
- [x] Read relevant documentation
- [ ] Discuss approach with mentors
- [x] Draft proposal iterations

#### Community Bonding Period
Community Bonding Period (May 2026)
- Get to know MoFA mentors + FOSSASIA community
- Set up Redis cluster + Prometheus locally matching production diagram
- First contribution: Add Groq LLM adapter (src/llm/groq.rs) - low-risk, high-impact
- Refine 3-week core implementation based on mentor feedback

#### Phase 1 (First half)
Phase 1 (Weeks 1-6: Core Runtime)
- Week 1-2: Redis state layer (src/state/redis.rs) + connection pooling. Fix stateless execution fragility.
- Week 3: DAG execution engine (topological sort + Tokio spawn()). Parallel agent execution.
- Week 4: Multi-LLM tiering (Groq -> qwen -> OpenAI) + cost tracking Redis ZSETs.
- Week 5: Docker sandbox integration + basic plugin registry (HashMap<String, AgentPlugin>).
- Week 6: Mid-term evaluation - working CLI demo: mofa workflow nlp "scrape->analyze"

#### Phase 2 (Second half)
Phase 2 (Weeks 7-12: Production Polish)
- Week 7: NLP -> YAML planner + domain templates (code-review, research).
- Week 8: MoFA Studio WebSocket bridge + live breakpoint streaming.
- Week 9: Marketplace CLI (mofa agent install npm:code-reviewer) + hot-reload.
- Week 10: Comprehensive testing (unit + integration + load) targeting 90% coverage.
- Week 11: Documentation (DSL guide, production ops, debug workflows) + Prometheus dashboards.
- Week 12: Final submission - 30s screen recording (CLI -> Studio -> metrics) + docker-compose up repro.
```mermaid
gantt
	title GSoC Timeline with Deliverables
	dateFormat  YYYY-MM-DD
	section Redis State
	Week 1-2 PR :2026-06-01, 14d
	section DAG + Groq
	Week 3-4 CLI Demo :2026-06-15, 14d
	section Midterms
	Docker + Market :2026-06-29, 14d
	section Finals
	NLP + Studio Vid :2026-07-27, 28d
```
### Risks and Mitigations

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| Redis connection storms during agent spikes | High | Connection pooling (`redis::Client::get_multiplexed_tokio_connection`) + circuit breaker pattern (5xx -> backoff) |
| LLM provider total outage (all 3 down) | Medium | Offline template execution + cached responses from Redis state (last-known-good) |
| Plugin marketplace compatibility breaks | High | Semantic versioning (`AgentPlugin v1.0`) + shim layer for legacy plugins. Test suite runs on CI |
| Tokio task leaks in long-running DAGs | Medium | `tokio::spawn` with `JoinHandle` tracking + periodic `abort_all()` on session timeout |
| MoFA Studio websocket overload | Low | Rate limiting (100 events/sec) + RingBuffer (1k events max) prevents memory exhaustion |
| Cost overruns from LLM token explosion | High | Hard budget caps per-session (`ZREMRANGEBYSCORE` prunes >$5) + human review trigger |
| Docker sandbox privilege escalation | Medium | `seccomp` profiles + network isolation (`--network none`) + OOM killer priority |
| NLP planner generates invalid YAML | High | JSON Schema validation + confidence threshold (0.8) -> manual YAML fallback |

Risk Budget: 85% confidence of shipping v1.0 in 3 weeks. Highest risks (Redis/LLMs) have automated fallbacks maintaining 90% feature parity.

## Additional Information

### Availability

- Hours per week: 40+ hours/week (350+ total hours across 12 weeks)
- Time zone: IST (UTC+5:30), with strong overlap for APAC/Europe mentor collaboration

Conflicts:
- None during coding period (May 25 - Aug 23, 2026)
- No travel planned during GSoC
- Current stealth startup role is flexible and part-time (20 hrs/week maximum)

### Post-GSoC

I plan to stay as a long-term maintainer for mofa-claw's production runtime.

Technical Roadmap

Phase 1 (Aug-Sep 2026): Bugfix + Stability
- Resolve production edge cases discovered through GSoC stress tests
- Reach 95% test coverage across core DAG/Redis/LLM paths
- Deliver marketplace v1.0 with 10+ community agents

Phase 2 (Oct-Dec 2026): Ecosystem Growth
- Expand npm/git marketplace CLI support (`mofa agent install`)
- Ship domain templates (code-review, research, scraping)
- Add MoFA Studio visual workflow builder foundations

Phase 3 (2027): Production Scale
- Build Kubernetes operator support for Redis and agent scaling
- Add enterprise features (RBAC, audit logs, SLAs)
- Enable multi-cluster federation

```mermaid
gantt
	title Post-GSoC Roadmap
	dateFormat  YYYY-MM-DD
	section Phase 1: Bugfix + Stability
	Coverage + Marketplace v1.0 :2026-08-01, 61d
	section Phase 2: Ecosystem Growth
	CLI + Templates + Studio Builder :2026-10-01, 92d
	section Phase 3: Production Scale
	K8s + Enterprise + Federation :2027-01-01, 181d
```

Ongoing Contributions
- Weekly office hours for new contributors (marketplace agents, template PRs)
- Monthly release cycle with security and cost-optimization patches
- Core team escalation support for production customer issues
- Conference talks (FOSSASIA, RustConf) showcasing production adoption

Community Leadership
- Mentor future GSoC students on mofa-claw extensions
- Curate agent marketplace quality gates and security review standards
- Publish production case studies (cost savings, reliability metrics)
- Drive startup integration by onboarding DeployoFlow customers to mofa-claw runtime

Success Metric
- 100+ production deployments by GSoC + 6 months
- $10k/month cost savings through Groq-tier routing

Personal commitment: mofa-claw is my core open-source focus for 2026-2027, and production runtime ownership will be a long-term technical priority alongside DeployoFlow.

## About Me

I am Suyash Sahu, a Computer Science undergraduate at K. R. Mangalam University (expected July 2027) focused on building production-ready AI systems. My strongest fit for MoFA's Agent Engine idea comes from three areas: runtime orchestration, pluggable LLM integration, and secure stateful workflows.

I built DeployoFlow using Rust/Tauri with async orchestration patterns for real-time build/push/deploy pipelines. This aligns directly with Agent Engine's runtime-oriented execution model where reliability, event handling, and safe concurrency are critical. I built BizFlowAI with multi-provider LLM workflows (qwen/llama via Groq plus Gemini flows), which maps to MoFA's LLM abstraction and plugin-oriented provider strategy. I also built Aarambh and Vaultify, where real-time state synchronization, role-bound access, and trust-aware data handling were first-class constraints.

Beyond project work, I have active open-source collaboration, including merged OWASP Cheat Sheet Series contributions on MCP/agent security topics (schema validation, identity/session binding, output sanitization). This gives me a practical security-first mindset for agent tooling and runtime boundaries. My approach is to deliver maintainable modules with tests, docs, and observable behavior, not only prototypes.

## Past Experience

### Technical Background
- MoFA-priority systems alignment:
	- Runtime and orchestration mindset from DeployoFlow (Rust/Tauri + async execution patterns) for event-driven, reliability-focused workflow execution.
	- Pluggable AI provider experience from BizFlowAI (qwen/llama via Groq, Gemini integration), matching Agent Engine needs for multi-backend LLM abstraction.
	- Stateful coordination experience from Aarambh (real-time sync, role-based access, offline-first flows), relevant to agent state/session consistency.
	- Security-by-design practice from OWASP MCP work (schema strictness, identity/session binding, output sanitization), aligned with safe tool execution boundaries.
- Primary languages for implementation and integration: Rust (system-level work), TypeScript/JavaScript, Python, SQL, C++.
- Frameworks and platforms used in production projects: React.js, Next.js, Node.js, Express.js, Flask, Supabase, PostgreSQL, Docker, REST APIs, Git/GitHub.
- AI and tooling experience: Hugging Face APIs, workflow automation (GitHub Actions), structured AI output pipelines, and robust diff/context processing.
- Distributed and data-intensive integration exposure: Web3 stack (Ethereum/IPFS), OAuth2-secured external APIs, and real-time client-server synchronization.
- Performance and reliability practices: handling API limits and large payloads, deterministic validation layers, and practical fault-aware pipeline behavior.
- Relevant academic foundation: Data Structures and Algorithms (C++), Probability and Statistics in CS (Python), Intro to CS II (C++), and Linear Algebra with computational applications.
- Representative project evidence:
	- DeployoFlow: local-first deployment GUI with real-time build/push/deploy streams across Docker Hub, GHCR, AWS ECR, Render, Railway, and Fly.io.
	- BizFlowAI: multi-LLM orchestration for recommendation, parsing, matching, and personalized generation workflows.
	- Vaultify: decentralized document management using IPFS + Ethereum, with AI classification and natural-language document querying.
	- AI PRReviewer: automated PR analysis pipeline with structured review output and resilience under diff/rate constraints.
	- Aarambh: university-scale onboarding PWA (1200+ students) with QR attendance, secure workflows, and real-time synchronization.
	- MailTrim: Gmail analytics dashboard with OAuth2 read-only integration and safe user-facing automation flows.

### Open Source Contributions

| Project | Contribution | Link |
|---------|-------------|------|
| OWASP Cheat Sheet Series | Merged PR: MCP Security Cheat Sheet collaboration (strict JSON schema guidance, identity/session binding, output sanitization) | [#2005](https://github.com/OWASP/CheatSheetSeries/pull/2005) |
| OWASP Cheat Sheet Series | Merged PR: workflow/dependency fix contribution | [#2006](https://github.com/OWASP/CheatSheetSeries/pull/2006) |
| FletX | Open PR: documentation architecture overhaul | [#108](https://github.com/AllDotPy/FletX/pull/108) |
| Mirlo | Merged PR: translation interpolation fix on unsubscribe page | [#1607](https://github.com/funmusicplace/mirlo/pull/1607) |
| erxes | Closed PR: frontend refactor (removed nested ternary) | [#6590](https://github.com/erxes/erxes/pull/6590) |
| Crowdin API Client PHP | Closed PR: File References API support feature contribution | [#241](https://github.com/crowdin/crowdin-api-client-php/pull/241) |
| Ghostfolio | Closed PR: Prisma datasource configuration migration contribution | [#5859](https://github.com/ghostfolio/ghostfolio/pull/5859) |
| SyntaxForge | Merged PR: comprehensive README and docs structure revamp | [#52](https://github.com/ethanillingsworth/SyntaxForge/pull/52) |
| MediaWiki (Gerrit) | Open change: accessibility fix removing "File:" prefix from ImagePage alt text (Bug T416967) | [T416967 / 1238353](https://gerrit.wikimedia.org/r/c/mediawiki/core/+/1238353) |

### Proposal Baseline Checklist

- [ ] Clear problem definition and why it matters for MoFA
- [ ] Concrete technical design (modules, interfaces, data flow)
- [ ] Executable timeline with measurable milestones
- [ ] Risks and fallback plan (what you will do if Plan A slips)
- [ ] Evidence of execution before selection (PRs, design docs, prototypes, or benchmarks)
- [ ] Testing and validation plan
- [ ] Realistic weekly time commitment and communication plan
