# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.5 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes to this project are documented in this file. The format is
based on Keep a Changelog and the project follows Semantic Versioning.

## [1.0.1] - 2026-08-21

### Added

- Executable examples for OpenAI Responses, OpenAI Chat, Anthropic, Gemini,
  MCP, dynamic catalogs, and a 1,000-tool catalog.
- Provider integration guide and transparent benchmark methodology.
- Stackline package catalog links and first-party documentation analytics that
  never record tool definitions or user queries.
- Trusted-publishing workflow for provenance-enabled future releases.

### Changed

- Package tarballs now include the public guides and provider examples.
- Documentation version checks now follow package metadata.

No runtime API or declaration behavior changed in this release.

## [1.0.0] - 2026-08-20

### Added

- Deterministic BM25F-style routing over names, namespaces, aliases, tags,
  descriptions, and JSON Schema text.
- Automatic normalization for MCP, OpenAI Responses, OpenAI Chat, Anthropic,
  Gemini, and canonical tool definitions.
- Bounded prefix completion, typo tolerance, uppercase acronym matching, and
  weighted action-synonym expansion.
- `search`, `select`, and budget-aware `route` APIs with ranking evidence and
  original-definition preservation.
- Incremental `add`, `remove`, `replace`, and `clear` catalog operations.
- Provider-shaped `createToolSearch` discovery helper.
- ESM, CommonJS, browser, TypeScript 3.9+, Deno, and Bun distributions.
- Security limits and regression coverage for prototype pollution, accessors,
  cyclic schemas, oversized input, and malformed long queries.
- Reproducible benchmark corpus, public documentation, CI, CodeQL, package
  smoke tests, and release artifact verification.

[1.0.1]: https://github.com/alexandroit/stackline-tool-router/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/alexandroit/stackline-tool-router/releases/tag/v1.0.0
