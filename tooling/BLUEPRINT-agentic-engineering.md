# Agentic engineering blueprint: stack and architecture

_Drafted 2026-12-20. Every decision in the seed decision log starts as Proposed._

## Summary

Build on **Go, PostgreSQL and a thin server-rendered frontend**, as one modular monolith. Its contract, schema and acceptance suite are all generated from human-owned artefacts. The stack is chosen for the agents that write the code, because every human gate reviews language-neutral artefacts: Gherkin, EARS, OpenAPI and SQL.

Five decisions carry the rest:

1. **Go for all server code.** Fast compiles and cached tests keep the agent’s build-test-fix loop short, and the language hides little behaviour.
2. **Contract-first and schema-first generation.** Hand-written OpenAPI becomes typed handler interfaces; hand-written SQL becomes typed queries. Drift is a compile error, not a review comment.
3. **Invariants live in PostgreSQL.** Constraints and constraint triggers enforce what code must never bypass; property tests cover the rest.
4. **Server-rendered UI by default.** Less client code means fewer tokens and fewer contract changes. A React SPA on a generated client is chosen by rule, and analytics-heavy products always meet that rule.
5. **Gherkin is the proof.** Scenarios generate a framework-agnostic end-to-end suite, which is also what makes an agentic rewrite safe to release.

The blueprint serves a greenfield build and a full rewrite alike. A rewrite adds one phase up front: capture the legacy system’s behaviour as scenarios and prove them green against legacy before writing new code.

## Design drivers

Two sets of requirements shaped every choice: what the [Twelve Principles](../12_PRINCIPLES.md) demand of a stack, and what is known about how coding agents actually perform.

**From the principles**

- **Generators build everything derivable (IV).** The stack needs mature contract-first and schema-first generators. Code-first tools, where the contract is derived from code, invert the principle.
- **Humans hold the specification, contract, schema and release gates (VII).** Those artefacts must be language-neutral, diffable and machine-checkable for breaking changes.
- **Checks run before review agents (VI).** Every recurring finding must be expressible as a lint, type or test rule.
- **Invariants are enforced where code cannot bypass them (IV).** The database does the enforcing, not application code.
- **Deploy continuously, release deliberately (VIII).** Flags, progressive rollout and automated rollback are part of the stack, not an afterthought.
- **Every decision is traceable (V).** Specs, decision logs and agent reasoning live in the same repository as the code.

**From the agent evidence**

- **Loop speed beats ergonomics.** An agent runs the build-test-fix cycle dozens of times per task, so build speed and clear errors dominate ([spf13, 2026](https://spf13.com/p/go-the-agentic-language/)).
- **Types catch most mechanical errors.** In one study, 94% of compile errors in LLM-written TypeScript were type-check failures ([Mündler et al.](https://arxiv.org/pdf/2504.09246)).
- **Explicit, local code.** Agents reason from a few loaded files; macros, re-exports, aliasing and hidden wiring cost them ([Ronacher, 2026](https://lucumr.pocoo.org/2026/2/9/a-language-for-agents/)).
- **One pass/fail signal.** TypeScript can run code that failed its type check, which misleads agents; the gate must be one command.
- **Less client code.** Across 12 JavaScript stacks built by Claude Code, server-centric frameworks generally cost the agent less than client-heavy SPAs ([DevClass, 2026](https://www.devclass.com/ai-ml/2026/11/04/pokemon-bakeoff-reveals-best-javascript-frameworks-for-ai/5307282)).
- **No benchmark crowns a language.** Rust led SWE-bench Multilingual while Go scored 31% ([SWE-bench](https://swebench.com/multilingual)), yet Go was cheaper than TypeScript, Rust and C in a Claude Code build test ([Endoh, 2026](https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a)). The choice therefore rests on loop speed, determinism and generator fit.

## The stack

Every layer either comes from a generator fed by a human-owned artefact, or is held in place by a deterministic check. The right-hand column names the principle each choice serves.

| Layer | Choice | Generated from or checked by | Principle |
| --- | --- | --- | --- |
| Server language | Go, current stable release | gofmt, go vet, golangci-lint v2 | II, VI |
| HTTP handlers | net/http or chi with [oapi-codegen](https://github.com/oapi-codegen/oapi-codegen) in strict-server mode | `api/openapi.yaml` | IV, VII |
| Contract checks | Spectral for style, [oasdiff](https://github.com/tufin/oasdiff) `breaking` for compatibility | the spec on the branch vs `main` | VI, VII |
| Database | PostgreSQL, one cluster | — | IV |
| Schema and migrations | `db/schema.sql` as desired state; agents write forward-only Flyway Community migrations, with goose as the Go-native alternative | [Squawk](https://github.com/sbdchd/squawk) lint, `flyway validate`, drift check against `schema.sql` | IV, VII |
| Data access | sqlc compiles hand-written SQL into typed Go; `sqlc vet` rules | schema + queries | IV, VI |
| Background work | River (Postgres-backed job queue) fed by a transactional outbox | — | IX |
| Domain types | sealed interfaces checked by [go-check-sumtype](https://github.com/alecthomas/go-check-sumtype); nilaway for nils | lint | VI |
| Property and fuzz tests | rapid; Go native fuzzing | invariants in `spec/domain` | IV |
| Architecture fitness | `internal/` packages, go-arch-lint, one Postgres schema and role per context | lint + integration tests | VI |
| UI, default | templ (compiles to typed Go) with htmx | Gherkin scenarios | IV |
| UI, app-like | TypeScript 7 strict, React + Vite, openapi-typescript + openapi-fetch or Orval | `api/openapi.yaml` | IV |
| Acceptance suite | Playwright with playwright-bdd | `spec/features/*.feature` | IV, VI |
| Identity | external OIDC provider (Keycloak, Zitadel or a managed IdP) | — | VI |
| Feature flags | OpenFeature SDK with flagd, or Unleash or GrowthBook behind it | flag manifest | VIII |
| Observability | OpenTelemetry to any OTLP backend | — | VIII, XII |
| Runtime | stateless distroless containers; Kubernetes with Argo Rollouts, or a managed platform with canary releases | — | VIII |
| Infrastructure | OpenTofu | plan reviewed in the PR | VII |
| Security | gitleaks, Semgrep, govulncheck, osv-scanner, Trivy | CI | VI |

All of it runs locally in containers, so an agent’s sandbox is the same environment as CI. Nothing in the table needs a hosted service to pass `make check`.

Analytics-heavy products add four layers to this table: a human-owned metric catalog, a query compiler (Cube or in-house), Apache ECharts in the SPA and, at volume, ClickHouse as the analytics store. The section on analytics-heavy products explains how they fit.

## Architecture

Ship one deployable Go service, split into bounded contexts that cannot reach into each other. One build, one test run and one deploy keep the agent’s loop short. Split out a service only when a measurement demands it.

```mermaid
flowchart TB
    Browser["Browser<br/>templ pages + htmx"] --> Edge
    API["API clients<br/>integrations, Mode B SPA"] --> Edge
    subgraph svc["Go service: one binary, one deploy"]
        Edge["Edge: OIDC middleware + generated strict handlers<br/>validates against api/openapi.yaml"]
        Billing["billing context<br/>port, app service, domain logic,<br/>sqlc queries on its own schema"]
        Catalog["catalog context<br/>port, app service, domain logic,<br/>sqlc queries on its own schema"]
        River["River workers<br/>consume outbox events,<br/>call contexts via ports"]
        Edge --> Billing
        Edge --> Catalog
        Billing -->|port| Catalog
        River -->|port| Catalog
    end
    subgraph pg["PostgreSQL: one cluster"]
        BS[("billing schema<br/>own role and grants")]
        CS[("catalog schema<br/>own role and grants")]
        OB[("outbox + River jobs<br/>same transaction as state")]
    end
    Billing --> BS
    Catalog --> CS
    River --> OB
```

Requests enter through handlers generated from the contract. Contexts call each other only through ports (the accent arrows), and each context’s queries run under a role granted only its own schema.

- **Contexts come from event storming.** Each bounded context is a Go package tree under `internal/<context>`. It exposes one small interface, its port, and other contexts import only that.
- **Each context owns its data.** It gets its own Postgres schema (`billing`, `catalog`) and a Postgres role granted only that schema. Integration tests run each context’s queries under its role, so a cross-context query fails deterministically.
- **The request path is fixed.** HTTP → generated strict handler, which validates against the contract → the context’s application service → domain logic → sqlc queries → Postgres. Handlers carry no business logic.
- **Side effects are injected.** Clock, ID generation, randomness and outbound HTTP are interfaces passed in. Tests stay deterministic and every mock is visible in the function signature.
- **Errors are values.** Domain errors are typed, and one mapping turns them into the error responses the contract declares.
- **Async work uses an outbox.** Events are written in the same transaction as the state change, and River workers consume them. A message broker arrives only when outbox volume requires one.
- **Identity sits at the edge, authorisation in the use case.** OIDC middleware authenticates. Each use case calls an explicit policy function, and Gherkin scenarios cover who may and may not act.

No dependency-injection framework, no reflection-based wiring and no code generation the agent cannot see. Everything that runs is either hand-written in the context’s files or generated into `gen/` from an artefact in `spec/`, `api/` or `db/`.

## Repository layout

One repository holds the specification, the contracts, the generated code and the hand-written logic, so traceability is a file path. Ownership is set per folder.

```
/
├── AGENTS.md              how to work here: commands, rules, where things live
├── Makefile               the agent's tool surface: gen, check, test, e2e, run
├── spec/                  human-owned
│   ├── decisions/         decision log and ADRs
│   ├── requirements/      EARS criteria, numbered non-goals
│   ├── features/          Gherkin, one folder per context
│   └── domain/            ERD, UML, invariants
├── api/openapi.yaml       human-owned contract
├── db/
│   ├── schema.sql         human-owned desired state
│   ├── migrations/        Flyway (or goose) scripts written by agents
│   └── queries/<context>/ SQL written by agents, compiled by sqlc
├── gen/                   generated code, never edited by hand
├── internal/<context>/    business logic, written by agents
├── web/                   templates and htmx, or the SPA
├── e2e/steps/             step definitions binding Gherkin to the browser
├── rubrics/               review-panel rubrics
└── .reasoning/            committed agent reasoning logs
```

| Path | Written by | Changed through |
| --- | --- | --- |
| `spec/`, `api/`, `db/schema.sql` | humans; agents review drafts | contract-change track with an engineer review |
| `db/migrations/` | agents, in the same pull request as the `schema.sql` change | contract-change track; Squawk and the drift check gate it |
| `rubrics/`, CI configuration | engineering leadership | engineer review; agents have no write access |
| `gen/` | generators only | `make gen`; CI fails if `make gen` leaves a diff |
| `db/queries/`, `internal/`, `web/`, `e2e/steps/` | agents | normal pull request with a green gate |
| `.reasoning/` | agents | committed with every agent pull request, linked from it |

CODEOWNERS enforces the first two rows. Branch rules block any merge that touches those paths without the owner’s approval. Where the Git host supports path-based push rules, an agent’s push to them is rejected outright.

## Frontend

Default to server-rendered pages: templ templates in Go, with htmx for partial updates. Switch to a single-page app only when the product meets the rule below.

|  | Mode A: server-rendered (default) | Mode B: single-page app |
| --- | --- | --- |
| Choose when | forms, tables, content, admin and internal tools, status pages with few filters | offline use, heavy client state (editors, canvases, analytics dashboards with shared filters and interactive charts), real-time collaboration, or a native client already needs the JSON API |
| Stack | templ + htmx, served by the same Go binary | TypeScript 7 strict, React + Vite, client generated from `api/openapi.yaml` |
| Contract | HTML routes are covered by Gherkin scenarios; `openapi.yaml` covers the JSON API for integrations | every call goes through the generated client; hand-written `fetch` calls fail lint |
| Effect on human gates | most UI changes touch no hard contract | UI changes often change the contract, so they wait at the engineer-review gate |
| Agent cost | lower: less code, no client-server state to synchronise | higher, but React has the most training data |

The gate row matters most. Human gates run one at a time while agents run in parallel, so every UI change that avoids a contract change shortens lead time. This is Amdahl’s Law applied to Principle VII.

Rules for Mode B:

- **No meta-framework server layer** (Next.js, Nuxt server routes, Remix loaders). It is a second backend where agents can put logic and data access outside the contract.
- **Lint for agent readability.** Biome’s `noExplicitAny`, `noBarrelFile` and `noReExportAll`; dependency-cruiser for module boundaries.
- **Choose React over newer frameworks.** Frameworks that look like React but behave differently, such as Solid, invite React habits that compile and then silently break reactivity ([SolidStart agent prompt](https://www.shadcn.io/prompts/solidstart)).

## Analytics-heavy products

A product whose core is data-driven UI, such as a Google Analytics-style reporting tool, runs in Mode B. Its views share client state across many interactive charts, which server-rendered pages would fight. What changes is the shape of the contract, so that new charts do not queue at the human gate.

- **One generic query contract.** The API exposes a report endpoint that takes metrics, dimensions, filters, date ranges, comparisons and granularity, and returns rows, the same shape as GA4’s Data API `runReport`. A new chart is a new query, not a new endpoint, so it needs no contract change.
- **A human-owned metric catalog.** Every metric and dimension is defined once in `spec/metrics/`: formula, grain, default filters and owner. A compiler turns queries into SQL from it. Changing the catalog is a hard-contract change with engineer and product review, because a metric definition is business meaning (Principle III). Cube’s YAML data model is an off-the-shelf option; a small in-house catalog compiler is the other.
- **No metric maths outside the catalog.** Lint forbids aggregation SQL outside the compiler and arithmetic on metric values in the frontend beyond formatting. One definition of “conversion rate” exists, and every chart uses it.
- **Metric invariants as checks.** Each metric carries reconciliation tests: a breakdown sums to the unfiltered total, a ratio stays between 0 and 1, results match a hand-computed fixture dataset. They run in the invariants reviewer’s deterministic layer.
- **An analytics store when volume demands it.** Start with Postgres rollup tables fed by the outbox. Move event data to a columnar store such as ClickHouse when report latency misses its budget. The query contract and the catalog stay the same; only the compiler’s target changes.
- **The URL holds the view state.** Date range, segments, comparison and filters live in the URL, parsed by one typed schema. Every view is shareable, and every state is reachable directly from a Gherkin scenario.
- **Server state through one cache.** TanStack Query, keyed by the query object; components never fetch on their own.
- **A declarative chart library with deep training data.** Apache ECharts: canvas rendering for large series, built-in zoom, brushing and tooltips, configured by a plain options object. Each chart is a pure function from query rows to options.
- **Three test layers for charts.** Unit tests on each rows-to-options function; Playwright screenshot comparison for rendering; Gherkin for interactions, such as comparing with the previous period showing two series per chart.
- **Budgets as checks.** A Lighthouse CI budget and a latency budget per report fail the build, so an agent cannot trade speed away unnoticed.

The effect on the gates is the point. Most analytics work is new views over existing metrics, and it now passes through agents and deterministic checks alone. Humans review the metric catalog, where a wrong definition would mislead every chart at once.

## The deterministic gate

Each reviewer on the panel runs its rule-based checks first; a review agent sees the change only after they pass. All checks run locally through one command, `make check`, which prints a single pass or fail.

| Reviewer | Deterministic layer (blocks the merge) | Agent layer |
| --- | --- | --- |
| Engineering | gofmt, golangci-lint v2, nilaway, go-check-sumtype, `go test -race`, coverage on changed lines; `tsc` and Biome in Mode B | idioms, error handling, test quality |
| Product | the generated acceptance suite for scenarios in scope; every EARS criterion traced to a test ID | tests exercise the described behaviour; numbered non-goals respected |
| Invariants | database constraints, rapid property tests, the fuzz corpus, `sqlc vet` rules | code paths that bypass an invariant; invariants implied but not written down |
| Architecture | go-arch-lint, per-context database roles, `oasdiff breaking`, Squawk on new migrations, `flyway validate`, the schema drift check, the `make gen` drift check | whether the change keeps each ADR’s intent |
| Security | gitleaks, Semgrep, govulncheck (reports only vulnerable functions the code calls), osv-scanner, Trivy | authorisation gaps, data exposure, endpoints that should stay private |

`make check` runs, in order: `gen` and the drift check, format, lint, typecheck, unit and property tests, then integration tests against an ephemeral Postgres. The slower `make e2e` runs the acceptance suite. Keep `make check` under two minutes on a laptop; when it grows past that, split by context and cache.

The schema drift check replays every migration into an empty Postgres, dumps the schema and fails if it differs from `db/schema.sql`. Humans review the readable `schema.sql` diff; the check proves the agent’s migration reaches exactly that state. `flyway validate` fails if a migration already applied has been edited. goose keeps no checksums, so with goose a CI rule rejects edits to migration files already merged to `main`.

Two additions keep the checks honest:

- **Test the tests.** Run mutation testing (Gremlins for Go) nightly on changed packages. A surviving mutant is a finding for the engineering reviewer’s rubric.
- **Promote findings to rules.** When a review agent flags the same class of problem three times, write a lint rule, a sqlc vet rule or a test, and remove that item from the rubric (Principle VI).

## Agent operating model

Agents get real autonomy inside a sandbox they cannot widen, and a small set of commands that do everything they need. A deterministic orchestrator runs the pipeline; agents are steps inside it.

- **Tool surface.** Makefile targets, each documented in one line in `AGENTS.md`: `gen`, `check`, `test PKG=`, `e2e`, `run`, `db-reset`, `logs`. Output is short and puts the first error first.
- **One log.** The app, the dev server and the tests write to one file the agent can tail ([Ronacher, 2025](https://lucumr.pocoo.org/2025/6/12/agentic-coding/)).
- **Isolation.** One git worktree per task, each with its own Postgres database cloned from a template and its own port. Parallel agents share nothing.
- **Protected paths.** Agents cannot write to `spec/`, `api/`, `db/schema.sql`, `rubrics/` or CI configuration. An agent may read the rubrics it is judged by, but cannot change them (Goodhart’s Law, Kerckhoffs’s principle).
- **Tracks by size.** Full pipeline for changes people would argue about later; a behaviour change starts from the contract check; a bug starts from a failing test; a wording change needs a screenshot, the location and the new words.
- **Escalation.** After a configurable number of failed attempts, the task goes to a human. A missing decision stops the task and adds an open question to the decision log.
- **Model tiers.** Each task type runs on the smallest model whose evaluations hold. Spec review and the review panel start on the strongest tier; filling generated scaffolds starts lower. A task moves down while override rate and escaped defects hold, and back up when they rise.
- **Reasoning on record.** Each agent pull request commits its reasoning log to `.reasoning/` and links to it, next to any human override and its written reason.

## Delivery

Every merge to `main` deploys to production without a human; nothing reaches users until a human releases it. Deployment is safe to automate only because rollback and monitoring assume something will break.

1. **Build once.** CI builds one static Go binary into a signed distroless image. The same image moves through every environment.
2. **Migrate expand-first.** Additive migrations deploy ahead of the code that needs them. A migration that drops or narrows anything ships only after no deployed code reads the old shape, and Squawk blocks it otherwise.
3. **Roll out progressively.** Argo Rollouts shifts traffic in steps and analyses error rate and latency from OpenTelemetry metrics at each step. A failed analysis aborts and rolls back automatically.
4. **Release by flag.** Every user-visible change ships behind an OpenFeature flag, default off. A human turns it on for a cohort, and that decision is logged next to the change.
5. **Measure against the success metric.** Flag evaluations are recorded on traces and metrics, so the success metric can be read per variant. Work is done when that number has been read.

Two housekeeping rules keep flags from turning into debt. Every flag in the flag manifest has an owner and an expiry date, and the lint fails on an expired flag. Removing a flag is a normal small-change pull request.

## Full agentic rewrite playbook

A rewrite is cheap to generate and expensive to prove. So the playbook spends its effort on capturing the legacy system’s behaviour as executable scenarios, and proves them against legacy before any new code is written. The legacy system is the raw material and the first test target.

```mermaid
flowchart TD
    A["Pin the raw material<br/>repo, schema, traffic, logs, tickets"] --> B["Harvest the inventory<br/>agents list behaviour, states and gaps"]
    B --> C["Decide: preserve, fix or drop<br/>humans rule on every finding"]
    C --> D["Characterise legacy<br/>Gherkin suite generated and run against legacy"]
    D --> G1{"Green on legacy?"}
    G1 -->|"no, amend decisions"| C
    G1 -->|yes| E["Own the contract and target schema<br/>agents draft OpenAPI and SQL, humans own them"]
    E --> F["Build context by context<br/>normal pipeline, legacy behind a routing proxy"]
    F --> H["Shadow, compare, sync data<br/>mirror reads, diff responses, CDC sync"]
    H --> G2{"Parity holds?"}
    G2 -->|"no, fix and re-run"| F
    G2 -->|yes| I["Release route by route<br/>a human moves each route's flag"]
    I --> J["Report conformance, retire legacy<br/>a verdict per criterion, then zero traffic"]
    classDef human fill:#e8f0fe,stroke:#1a73e8,stroke-width:2px
    class C,E,I human
```

Highlighted steps are human decisions; every other step is agent work verified by checks.

Nothing moves to the new system until the suite is green on legacy and parity holds for the route. Both failures loop back to an earlier artefact, never straight to the code.

1. **Pin the raw material.** Freeze a snapshot: the legacy repository at a commit, a schema dump, sampled and anonymised production traffic, logs, docs and support tickets. It is cited, never edited.
2. **Harvest an inventory.** Agents read the code, routes, database and a crawled UI. They list screens, states, data and transitions, and above all what is unclear, undocumented or contradictory.
3. **Decide in a gap workshop.** Humans rule on every finding: preserve, fix or drop. A legacy bug becomes an explicit decision, because a rewrite silently removes any behaviour nobody wrote down (Chesterton’s fence).
4. **Characterise legacy.** Write EARS criteria and Gherkin from the decisions. Run the generated acceptance suite against the legacy system until it is green, except scenarios marked “fix”. Now the spec describes reality.
5. **Draft the contract and schema.** Agents draft OpenAPI from routes and recorded traffic; a human edits and owns it. A human designs the target schema. Run the new invariants as SQL checks on a copy of legacy data, and turn every violation into a data-cleanup decision.
6. **Strangle by context.** Put a routing proxy in front of legacy. Build one bounded context at a time through the normal pipeline. Each route stays on legacy until its flag moves it.
7. **Shadow and compare.** Mirror read traffic to the new system (an Envoy request mirror, or GoReplay) and diff the responses after normalising IDs and timestamps. Replay writes against a sandbox database. Track parity per route.
8. **Move the data.** Backfill, then keep the new database in sync during the overlap with change data capture (logical replication or Debezium).
9. **Release by route and cohort.** A route is releasable when parity holds over the agreed window and the acceptance suite is green against both systems. Rollback is a flag flip back to legacy.
10. **Close out.** Publish the conformance report: a verdict per criterion, naming the instrument that produced it. Retire a legacy route once its traffic has been zero for the agreed period.

Three rules hold for the whole rewrite:

- **Freeze scope per context.** No new features in a context while it is in parity; they enter the normal pipeline after cut-over.
- **Parity is a gate, not a report.** A route with unexplained diffs does not release, however green its unit tests are.
- **Late discoveries go back to the decision log.** A legacy behaviour found during implementation amends the decisions and scenarios first, then the code.

## Measurement

The stack earns its place only if these numbers move; read them together, never one alone. Collect each from day one, because a baseline cannot be rebuilt later.

| Group | Metric | Source |
| --- | --- | --- |
| Delivery | deployment frequency, lead time for changes, change failure rate, time to restore | CI, Argo Rollouts, incident log |
| Delivery | lead time to release: approved spec to a flag turned on for users | decision log, flag audit log |
| Delivery | escaped defects | incident log, traced to the gate that passed them |
| Constraint | spec or decision-log amendments after implementation started | git history of `spec/` |
| Constraint | time waiting at each human gate | pull request and orchestrator timestamps |
| Constraint | panel override rate, both false passes and false blocks | override records in `.reasoning/` |
| Cost | model spend per released change | orchestrator usage logs |
| Cost | share of engineering time on product work vs rework and incidents | tracker labels |
| Rewrite | characterisation coverage: inventory items with a scenario green against legacy | acceptance suite |
| Rewrite | parity rate per route and share of traffic still on legacy | shadow diff job, proxy metrics |

Treat a dramatic early gain as a measurement error until it is checked (Twyman’s Law).

## Deliberate non-goals

Each item below is left out because it hides behaviour from the agent or moves ownership away from the human-owned artefacts. Any of them can return through an ADR when a measured need appears.

| Left out | Why |
| --- | --- |
| Microservices from the start | one build, one test run and one deploy keep the loop short; a complex system that works grows from a simple one (Gall’s Law) |
| ORMs and code-first schema tools | they move schema ownership from SQL into code and add lazy loading and dirty checking the agent cannot see |
| Code-first API frameworks (tRPC, annotations that emit OpenAPI) | the contract becomes a by-product of code, the reverse of Principle IV |
| Meta-framework servers (Next.js and similar) | a second backend where logic escapes the contract |
| Dependency-injection containers and reflection-based wiring | the call graph is no longer in the files the agent reads |
| Event sourcing as the default | multiplies implicit behaviour; adopt per context only where audit demands it |
| A message broker on day one | the transactional outbox on Postgres covers early volume with one datastore |
| Hand-written authentication | identity is bought from an OIDC provider; agents write authorisation policies, not login flows |
| GraphQL as the internal API | per-query contracts are harder to gate than one OpenAPI document; add it only for clients that need it |

## Seed decision log

Adopting the blueprint means accepting ten decisions, each recorded as an ADR in `spec/decisions/` before the first feature starts. Each one names what would make the team revisit it.

| ADR | Decision | Revisit when | Status |
| --- | --- | --- | --- |
| 001 | Go for all server code | escaped defects trace to missing sum types or nil safety more than linters can catch | Proposed |
| 002 | Modular monolith; one Postgres schema and role per bounded context | one context needs independent scaling or a separate release cadence | Proposed |
| 003 | Hand-written OpenAPI 3.1; oapi-codegen strict server; oasdiff gate | the generator cannot express a needed spec feature | Proposed |
| 004 | Schema as plain SQL; forward-only Flyway migrations (goose as alternative), Squawk and a drift check; sqlc for queries; no ORM | query volume per context makes hand-written SQL a bottleneck | Proposed |
| 005 | Server-rendered UI by default; SPA only under the Mode B rule | the product meets a Mode B condition | Proposed |
| 006 | Gherkin through playwright-bdd is the acceptance suite | suite runtime blocks the release gate | Proposed |
| 007 | OpenFeature flags and progressive rollout; release is a human flag change | gate wait time dominates lead time to release | Proposed |
| 008 | Protected paths: agents cannot write spec, contract, schema, rubrics or CI | never; this one protects every other check | Proposed |
| 009 | Rewrites run as strangler fig with shadow traffic and a parity gate | the legacy system cannot sit behind a proxy | Proposed |
| 010 | Analytics products: one generic query contract, a human-owned metric catalog, ECharts | reports need behaviour the query contract cannot express | Proposed |

## Risks and open questions

The largest risk is that the evidence is thin: no published study yet compares stacks inside a spec-driven, contract-first pipeline. The blueprint is a reasoned fit, and the first project should measure it.

| Risk | Mitigation |
| --- | --- |
| Go has no sum types and no non-nil types | sealed interfaces with go-check-sumtype, nilaway in CI; track escaped defects of this class separately |
| oapi-codegen added OpenAPI 3.1 support only recently ([v2.8.0](https://github.com/oapi-codegen/oapi-codegen/releases)), and a rewritten generator is in progress | pin the version, keep the spec to well-supported features, run generation in CI on every contract change |
| Flyway keeps undo and advanced code analysis in paid tiers, and its CLI adds a Java runtime to a Go toolchain | the pipeline is forward-only, so undo is not needed; Squawk covers migration safety; goose is the Go-native alternative |
| templ and htmx have less training data than React | compare model spend and override rate per change between Mode A and Mode B during the first quarter |
| Shadow traffic for writes is hard, and captured traffic holds personal data | replay writes only into a sandbox database; anonymise traffic at capture, before it is pinned |
| Human reviewers judge OpenAPI, SQL and Gherkin, but incidents still need someone who reads Go | keep at least one Go-fluent engineer on the on-call rota |

Open questions for the first project:

- [ ] Does Mode A or Mode B cost less per released change for this product? Build one feature both ways and compare.
- [ ] Which review-panel gates can run without a human from day one, given the product’s regulatory exposure?
- [ ] What override rate and defect threshold moves a task type to a cheaper model tier?

## Sources

**Principles**

- [AI-Driven Development: A Manifesto](../AI_MANIFESTO.md)
- [Twelve Principles of AI-Driven Development](../12_PRINCIPLES.md)
- [Laws behind the principles](../LAWS_BEHIND.md)

**Agent performance by language and framework**

- [A Language For Agents](https://lucumr.pocoo.org/2026/2/9/a-language-for-agents/), Armin Ronacher, February 2026
- [Agentic Coding Recommendations](https://lucumr.pocoo.org/2025/6/12/agentic-coding/), Armin Ronacher, June 2025
- [Go: the agentic language](https://spf13.com/p/go-the-agentic-language/), Steve Francia, July 2026
- [Why Go is an Ideal Language for AI-Assisted Software Engineering](https://developers.googleblog.com/en/why-go-is-an-ideal-language-for-ai-assisted-software-engineering/), Google Developers Blog, August 2026
- [Type-Constrained Code Generation with Language Models](https://arxiv.org/pdf/2504.09246), Mündler et al., 2025
- [SWE-bench Multilingual](https://swebench.com/multilingual)
- [Which Programming Language Is Best for Claude Code?](https://dev.to/mame/which-programming-language-is-best-for-claude-code-508a), Yusuke Endoh, 2026
- [Pokémon bakeoff reveals best JavaScript frameworks for AI](https://www.devclass.com/ai-ml/2026/11/04/pokemon-bakeoff-reveals-best-javascript-frameworks-for-ai/5307282), DevClass, November 2026
- [SolidStart agent prompt](https://www.shadcn.io/prompts/solidstart), shadcn.io

**Tools**

- [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), July 2026: native compiler, 8–12x faster full builds, no programmatic API until 7.1
- [oapi-codegen releases](https://github.com/oapi-codegen/oapi-codegen/releases)
- [oasdiff breaking-change detection](https://github.com/tufin/oasdiff)
- [Squawk](https://github.com/sbdchd/squawk), Postgres migration linter
- [Flyway check -code](https://documentation.red-gate.com/fd/reference/commands/check/check-code), Redgate documentation
- [Atlas: Verifying migration safety](https://www.atlasgo.io/versioned/lint): `migrate lint` is Pro-only from v0.38
- [go-check-sumtype](https://github.com/alecthomas/go-check-sumtype)
