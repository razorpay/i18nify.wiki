# Agent Readiness Score — razorpay/i18nify

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-04_

---

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 2 | /14 | 14.3% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 3 | /12 | 25.0% | Not Ready |
| **Aggregate** | **5** | **/54** | **9.3%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days; excluded from denominator, T_MAX reduced by 3 → 28)`.

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures (>12 threshold) from validate-context.sh. `.agents/skills/repo-skill/` scaffold entirely absent; no agentfill polyfills; no extracted knowledge docs (boundaries.md, quick-ref.md, technical-patterns.md, service-contracts.md, external-deps.md). Root `AGENTS.md` and `CLAUDE.md` present (2 passes). |
| C2 | Codebase navigability | 2 | 4 | Script: 0/3 dirs covered (0%). Agent judgment: `geo/__tests__/` and `phoneNumber/__tests__/` are test dirs — excluded as not genuine domain gaps. Remaining: `geo/` (18 src files) — genuine domain logic (remote-fetch functions, country subdivision queries). No co-located AGENTS.md. However, `agent_docs/geo-banking.md` at repo root documents this module comprehensively and is referenced from root AGENTS.md. Partial navigability credit: score 2 (40–74% bracket) — docs exist at repo level but not co-located in the subdirectory. |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with `sources`/`extracted_at` frontmatter. Freshness Score: 0/4. |
| T1 (UT) | Unit test coverage | 0 | 3 | No SonarQube project found. Coverage tracked via Codecov but not queryable via Sonar API. Per rubric: 0 for no Sonar UT project. |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No SonarQube SLIT project. i18nify is a library (npm/Go package), not a deployed service. |
| T1 (E2E) | E2E coverage | 0 | 5 | Playwright browser tests exist and run in CI (`i18nify-js-playwright.yml`) but no SonarQube E2E project. Per rubric: 0 for no Sonar E2E project. |
| T2 | API & gRPC contract docs | 0 | 5 | JS/Go library — no REST endpoints, no gRPC services, no buf.yaml, no swagger/openapi spec. TypeScript types exported but not machine-readable API contract. |
| T3 | Devstack v2 readiness | 0 | 6 | Not found in `kube-manifests/dev/i18nify/` (v2 not found). No `helmfile.yaml` in service repo (not a v1 devstack service either). Library — no devstack applicable. |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No kube deployment data in dev-serve cluster for i18nify namespace (Coralogix nonprod query returned empty). |
| T4 (E2E SR) | E2E test success rate | N/A | — | No `argo_workflows_e2e_status_total` data for i18nify in last 7 days. Excluded from denominator per rubric (no E2E runs in 7d). |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory. None of the 5 standard skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-observability) present or wired to CI. |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode — all 3 passes failed: no exact v3/i18nify folder, no app.json name match, no generic grep hit. Library — no deployment pipeline. |
| D3 | CI speed & build hygiene | 3 | 3 | p50 wall-clock = 254s (4.2 min) across last 5 merged PRs (PRs 623–627). Under 5-min threshold. Path filters present on 4 of 8 workflow files. Jobs split by type across separate workflow files (coverage, validate, danger, playwright, go-ut). No Docker build (JS/Go library — not applicable). Score 3. |
| D4 | Take-it-live config | 0 | 1 | No `take-it-live.yaml` found (maxdepth 2 search). |

---

## D3 CI Speed Detail

| PR | Duration | Key Jobs |
|----|----------|----------|
| 627 | 587s (9.8m) | Release workflow (path-check skipped coverage) |
| 626 | 8s (0.1m) | Path filter skipped all jobs |
| 625 | 254s (4.2m) | check-if → coverage (66s) → release (82s) |
| 624 | 139s (2.3m) | check-if → release (107s) |
| 623 | 488s (8.1m) | check-if → coverage (61s) → release (82s) |
| **p50** | **254s (4.2m)** | |

---

## Summary

i18nify has good human-developer documentation (`agent_docs/` with js-architecture, geo-banking, data-pipeline, go-package docs linked from root AGENTS.md and CLAUDE.md) but the agentic scaffold (`.agents/skills/`, repo-skill knowledge extraction, agentfill) is entirely absent, leaving Context at 14%. The testing pillar is zero across the board — the repo uses Codecov rather than SonarQube (making coverage unqueryable via the standard scoring mechanism), and there is no devstack footprint. CI/CD earns 25% thanks to fast p50 CI (4.2 min) with path filters and split workflows.

**Top 5 recommendations (by impact):**

1. **[C1] Install agent-ready plugin** — Creates `.agents/skills/repo-skill/` structure with extracted knowledge and frontmatter. Single highest-leverage action (0→5+ points). Run the agent-ready plugin on the repo.
2. **[T1-UT] Integrate SonarQube** — Add `sonar-project.properties` with a UT project key. Existing Jest tests would immediately unlock UT coverage scoring. Replace or supplement Codecov with Sonar.
3. **[D1] Add agent skills** — Install `code-review` and `baseline-observability` skills under `.agents/skills/` and wire to PR workflows.
4. **[C2] Add AGENTS.md to `packages/i18nify-js/src/modules/geo/`** — Co-locate domain context in the subdirectory (current docs are at repo root only).
5. **[D4] Add take-it-live.yaml** — Document the library release lifecycle (changeset → version → publish to npm/GitHub registry).

---

*Cloned to `/tmp/agent-readiness-score-i18nify` — re-run after changes are pushed.*
*Scored by: Claude Code (agent-readiness-score skill) | Model: claude-sonnet-4-6*
