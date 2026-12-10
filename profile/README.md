<div align="center">

# evalvcr

**Local-first AI-agent & MCP evaluation and deterministic VCR cassette testing suite.**

Record LLM and MCP (`stdio` + Streamable HTTP) interactions once, scrub secrets and PII automatically before disk writes, and replay deterministically in TypeScript, Python (`pytest`), Docker, or GitHub Actions — with zero third-party runtime dependencies and zero telemetry.

[![CI](https://github.com/evalvcr/evalvcr/actions/workflows/ci.yml/badge.svg)](https://github.com/evalvcr/evalvcr/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/evalvcr?color=10b981)](https://www.npmjs.com/package/evalvcr)
[![PyPI](https://img.shields.io/pypi/v/evalvcr?color=3776ab)](https://pypi.org/project/evalvcr/)
[![Docker Hub](https://img.shields.io/docker/v/evalvcr/evalvcr?sort=semver&label=docker)](https://hub.docker.com/r/evalvcr/evalvcr)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17957/badge)](https://www.bestpractices.dev/projects/17957)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](https://github.com/evalvcr/evalvcr/blob/main/LICENSE)

**[Documentation](https://evalvcr.mintlify.site)** · **[Interactive Playground](https://evalvcr.vercel.app)** · **[GitHub Marketplace](https://github.com/marketplace/actions/evalvcr)** · **[Good First Issues](https://github.com/evalvcr/evalvcr/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** · **[Sponsor](https://github.com/sponsors/northgardtracker)**

</div>

---

## Repositories

| Repository | Purpose |
| :--- | :--- |
| **[evalvcr/evalvcr](https://github.com/evalvcr/evalvcr)** | Core monorepo: TypeScript SDK & CLI (`evalvcr`, `@evalvcr/scorers`, `@evalvcr/storage-neon`), pure-Python companion & `pytest` plugin, interactive browser Playground, Docker image, and docs. |
| **[evalvcr/evalvcr-action](https://github.com/evalvcr/evalvcr-action)** | Lightweight standalone Composite GitHub Action published on GitHub Marketplace (Job Summary, SARIF 2.1.0, and opt-in sticky PR comments). |

## Install

```bash
# TypeScript
npm install -D evalvcr @evalvcr/scorers

# Python
pip install "evalvcr[pytest]"

# Docker
docker pull evalvcr/evalvcr:latest
```

## Security & Community

- **Security Policy & Private Reporting:** [SECURITY.md](https://github.com/evalvcr/evalvcr/blob/main/SECURITY.md)
- **Contributing & Roadmap:** [CONTRIBUTING.md](https://github.com/evalvcr/evalvcr/blob/main/CONTRIBUTING.md) · [v0.3 Roadmap](https://github.com/evalvcr/evalvcr/issues/71)
- **Discussions:** [evalvcr/evalvcr Discussions](https://github.com/evalvcr/evalvcr/discussions)
