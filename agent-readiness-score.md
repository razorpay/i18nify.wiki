# Agent Readiness Score — razorpay/i18nify

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 0 | /14 | 0% | Not Ready |
| Testing | 0 | /30 | 0% | Not Ready |
| CI/CD | 3 | /14 | 21% | Not Ready |
| **Aggregate** | **3** | **/58** | **5%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 19 failures — no repo-skill, no .agents/, no .claude/; AGENTS.md and CLAUDE.md present |
| C2 | Codebase navigability | 0 | 4 | 0/1 genuine gaps covered (0%); gap: packages/i18nify-js/src/modules/geo/ (18 src files); __tests__/ dirs excluded |
| C3 | Context freshness | 0 | 4 | agent_docs/ present (js-architecture, geo-banking, go-package, data-pipeline) but no sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project; uses CodeCov (not integrated with scoring) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC (Playwright present in packages/i18nify-js) |
| T2 | API & gRPC contract docs | 0 | 5 | npm library (i18nify-js, i18nify-react, i18nify-go) — no REST/gRPC contract applicable |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support — published npm library, no server deployment |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — no devstack deployment |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — no argo_workflows_e2e_status_total data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no agent skills wired to CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — npm publish via changesets, not Spinnaker |
| D3 | CI speed & build hygiene | 3 | 3 | p50: ~112s (<5 min); path filters on 4 workflows; jobs split by package+type (validate/coverage/playwright/danger) |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml found |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface false-positive from playwright.config.ts), dashboard: no, alert: no |

## Summary

i18nify achieves a perfect D3 score (3/3) — its monorepo CI is well-structured with path-filtered workflows per package and sub-5-minute build times. However, the repo scores Not Ready overall because it is a published npm library without devstack or Spinnaker deployment, making T3/T4/D2 permanently inapplicable. The biggest missed opportunity is the Context pillar: agent_docs/ contains four high-quality architecture docs but lack the repo-skill frontmatter format (sources/extracted_at) required for C3 credit, and no repo-skill plugin is installed for C1. The single highest-leverage fix is installing the agent-ready plugin to generate a proper repo-skill with frontmatter, which would convert the existing agent_docs into scored context signals.
