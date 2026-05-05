# Agent Readiness Score — razorpay/i18nify

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 2 | /14 | 14% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 3 | /12 | 25% | Not Ready |
| **Aggregate** | **5** | **/53** | **9%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no devstack deployment; no E2E runs in last 7 days; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures (>12 threshold) — `.agents/skills/repo-skill/` scaffold entirely absent; no agentfill polyfills; no extracted knowledge docs; root `AGENTS.md` and `CLAUDE.md` present |
| C2 | Codebase navigability | 2 | 4 | Script: 0/3 dirs. Agent judgment: `geo/__tests__/` and `phoneNumber/__tests__/` excluded (test dirs). Genuine gap: `geo/` (18 src files). However, comprehensive `agent_docs/geo-banking.md` at repo root covers geo module functions and constraints — referenced from root AGENTS.md. Partial credit: 40–74% bracket |
| C3 | Context freshness | 0 | 4 | Freshness Score: 0/4 — no repo-skill docs with `sources`/`extracted_at` frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found; coverage tracked via Codecov (not queryable via Sonar API) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — JS/Go library, no deployed service; no MCC onboarding |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — Playwright tests exist and run in CI but no SonarQube E2E project; coralogix-nonprod MCC unavailable |
| T2 | API & gRPC contract docs | 0 | 5 | JS/Go library — no REST endpoints, no gRPC services, no buf.yaml, no swagger/openapi spec |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack — library package (npm/Go); no `dev/i18nify/` in kube-manifests; no helmfile.yaml |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — no devstack deployment; not a deployed service |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs on devstack; excluded from denominator |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; none of the 6 required skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-monitoring, observability-log-optimization) present |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — all 3 passes failed; library with no deployment pipeline |
| D3 | CI speed & build hygiene | 3 | 3 | p50: ~254s (~4.2 min) across last 5 PRs (623–627); path filters present (4 instances, dorny/paths-filter); jobs split by type across separate workflow files (coverage, validate, danger, playwright, go-ut); no Docker build (JS/Go library — not applicable) |
| D4 | Take-it-live config | 0 | 1 | absent — no `take-it-live.yaml` found |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (only "worker" surface detected from package-lock.json false positive — not real production code; no genuine baseline metrics), dashboard: no, alert: no |

## Summary

`i18nify` is a well-structured JS/Go internationalization library with good human-readable documentation (`agent_docs/` with js-architecture, geo-banking, data-pipeline, go-package docs linked from root AGENTS.md and CLAUDE.md) but scores **Not Ready** across all pillars. The Testing pillar is zero because the repo uses Codecov rather than SonarQube (no Sonar API queryable) and has no deployed service footprint for SLIT/E2E. CI/CD earns 25% from fast, path-filtered workflows (p50 ~4.2 min, split job types). The single highest-leverage fix is installing the agent-ready plugin to populate `.agents/skills/repo-skill/` with extracted knowledge and frontmatter, which would move C1 from 0 to potentially 4–5 points and unlock Context freshness scoring.

---

*Cloned to `/tmp/agent-readiness-score-i18nify` — re-run after changes are pushed.*
