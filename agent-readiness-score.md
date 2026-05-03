# Agent Readiness Score — razorpay/i18nify

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

---

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 16.7% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 2 | /15 | 13.3% | Not Ready |
| **Aggregate** | **6** | **/67** | **9.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days; excluded from denominator, T_MAX reduced by 3)`.

---

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures (>12 threshold) — `.agents/` scaffold entirely absent; no repo-skill, no agentfill, no extracted knowledge docs. Root `AGENTS.md` and `CLAUDE.md` present (2 passes). |
| C2 | Codebase navigability | 4 | 4 | Script flagged 3 dirs: `geo/` is covered by `agent_docs/geo-banking.md` (linked from root AGENTS.md); `geo/__tests__/` and `phoneNumber/__tests__/` are test dirs — not genuine domain gaps. Adjusted coverage: 100%. |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with `sources`/`extracted_at` frontmatter. Freshness Score: 0/4. |
| T1 (UT) | Unit test coverage | 0 | 3 | No SonarQube project found for i18nify. Coverage tracked via Codecov but not queryable. |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No SonarQube SLIT project found. |
| T1 (E2E) | E2E coverage | 0 | 5 | No SonarQube E2E project found. Playwright tests run in CI but not tracked in Sonar. |
| T2 | API & gRPC contract docs | 0 | 5 | JS library — no gRPC, no OpenAPI/Swagger spec. No contract documentation beyond TypeScript types. |
| T3 | Devstack v2 readiness | 0 | 6 | Not in kube-manifests `dev/i18nify/`; no helmfile in repo; no traefik data in nonprod. No devstack support. |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No kube deployment data in dev-serve cluster for i18nify namespace. |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo_workflows_e2e_status_total data in last 7 days; excluded from denominator. |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; none of the 5 standard skills (code-review, pre-mortem, risk-assessment, log-volume-optimizer, baseline-observability) present or wired to CI. |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3 folder, app.json name match, generic grep — all 3 passes failed). |
| D3 | CI speed & build hygiene | 2 | 3 | p50: 92s across last 5 PRs (PRs 623–627). Path filters present (4 workflow filters). Jobs split by type. No `razorpay/actions/docker-image-build-push` (JS library — Docker not applicable). No harbor cache. |
| D4 | Take-it-live config | 0 | 1 | `take-it-live.yaml` absent. |

---

## Summary

i18nify has a strong foundation for human developer navigation — the root `AGENTS.md` is substantive and well-linked to dedicated `agent_docs/` covering JS architecture, geo/banking, Go, and data pipelines, earning full marks on C2. However, the full agentic scaffold (`.agents/skills/`, extracted knowledge with frontmatter, agentfill) is entirely absent, leaving C1 at zero. The testing pillar scores zero across the board: the repo uses Codecov rather than SonarQube, making coverage unqueryable via the standard scoring mechanism, and there is no devstack footprint (no kube-manifests entry, no spinacode pipeline). The highest-leverage single fix is **onboarding to SonarQube** for unit test coverage reporting, which would immediately unlock T1 scoring; the second priority is **setting up devstack v2** (`kube-manifests/dev/i18nify/`), which unlocks T3 and T4.

---

*Cloned to `/tmp/agent-readiness-score-i18nify` — re-run after changes are pushed.*
