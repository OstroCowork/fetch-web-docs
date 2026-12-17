# Web & API Docs Fetch MCP (`fetch-web-docs`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/fetch-web-docs)
[![Category](https://img.shields.io/badge/Category-documentation-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/fetch-web-docs)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/fetch-web-docs)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/fetch-web-docs)

Fetches live technical documentation and converts HTML pages into clean LLM-friendly Markdown.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`documentation`)
- **Publisher Tier:** `official_optional` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@kazuph/mcp-fetch"]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **HTML-to-Markdown Conversion:** Retrieves remote API references, library docs, and technical articles and strips boilerplate markup into clean Markdown suitable for LLM context windows.
- **Chat Invocation:** Attach explicitly in chat via `@mcp:fetch-web-docs` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:fetch-web-docs Fetch the latest TypeScript 5.x release notes and summarize breaking changes.`
- `@mcp:fetch-web-docs Retrieve the Vitest configuration reference and verify supported pool options.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/fetch-web-docs](https://marketplace.ostrojs.com/mcp/fetch-web-docs)
- **Repository:** [https://github.com/OstroCowork/fetch-web-docs](https://github.com/OstroCowork/fetch-web-docs)
- **Issues:** [https://github.com/OstroCowork/fetch-web-docs/issues](https://github.com/OstroCowork/fetch-web-docs/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
