<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/qubebunny/.github/main/profile/assets/qubebunny-horizontal-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/qubebunny/.github/main/profile/assets/qubebunny-horizontal-light.svg" />
    <img alt="QubeBunny" src="https://raw.githubusercontent.com/qubebunny/.github/main/profile/assets/qubebunny-horizontal-light.svg" width="380" />
  </picture>


  <p><strong>Zero-trust security auditing, token benchmarks, and verified registry infrastructure for AI agent skills and MCP servers.</strong></p>

  <p>
    <a href="https://qubebunny.dev">Website</a> ·
    <a href="https://github.com/orgs/qubebunny/discussions">Discussions</a> ·
    <a href="mailto:hello@qubebunny.dev">Security Contact</a>
  </p>
</div>

---

### Why QubeBunny

AI coding agents increasingly execute third-party `SKILL.md` modules and MCP servers with shell, filesystem, and network access. Most tools are installed without static verification, permission boundaries, or context-token cost visibility.

QubeBunny builds open-source verification tooling and a transparent, benchmark-driven registry so developers can inspect risk before execution.

### Roadmap & Core Projects

| Layer | Repository | Focus | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1 — Auditor** | `qb-cli` | Static security scanner, prompt-injection detection, and context-token estimator for `SKILL.md` & MCP servers | In Development |
| **Phase 2 — Guardrails** | `qb-guard` | Lightweight local policy proxy (`read-only` / approval gates) and secret-leak prevention | Planned |
| **Phase 3 — Registry** | `qb-hub` | Automated verification hub with reproducible Trust Grades (A–F) and token benchmarks | Planned |

### Engineering Principles

* **Evidence over hype:** Every trust grade is backed by reproducible static rules and measurable token metrics.
* **Local-first verification:** Audit packages directly in your terminal or CI/CD pipeline before installing.
* **Open security standards:** MIT / Apache-2.0 core tooling with SARIF and JSON reporting for CI integration.
