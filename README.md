<div align="center">

<img src="assets/logo/omagents-logo.png" width="160" alt="OmAgents logo" />

# OmAgents

**Multi-host agent toolkit with 31 skills, MCP, and durable background jobs.**

[![License: MIT](https://img.shields.io/badge/license-MIT-9ce2bf.svg)](https://github.com/omagents/omagents/blob/main/LICENSE)
[![Hosts](https://img.shields.io/badge/hosts-OpenCode%20%7C%20Codex%20%7C%20DSH%20%7C%20Pi-5eb7ff.svg)](https://omagents.github.io/topics/hosts/)
[![GitHub](https://img.shields.io/badge/github-omagents-181717.svg?logo=github)](https://github.com/omagents)

`Less ceremony.` → `More capability.`

</div>

---

```console
omagents@github:~$ cat ABOUT
OmAgents extends OpenCode, Codex, DeepSeek Harness, and Pi
with 31 skills (16 OmAgents + 15 Superpowers), MCP integrations,
durable background jobs, adaptive Deep Research, and Python tooling.
Native tools, subagents, and interfaces stay in charge.
omagents@github:~$ _
```

## Repositories

| Repository | Role | Stack |
| --- | --- | --- |
| [`omagents/omagents`](https://github.com/omagents/omagents) | Multi-host toolkit and shared Core package: OpenCode, Codex, DeepSeek Harness, and Pi integrations; 31 skills, MCP catalog and Search Proxy, durable Job Board, Deep Research, shared LSP, and Python tooling | JavaScript / TypeScript (ESM) |
| [`omagents/omagents.github.io`](https://github.com/omagents/omagents.github.io) | User-facing documentation and public website at [omagents.github.io](https://omagents.github.io), with complete English, Simplified Chinese, Japanese, Korean, and Turkish documentation sets | Zola, SCSS, Markdown |
| [`omagents/steward`](https://github.com/omagents/steward) | Self-hosted multi-repository maintenance agent for GitHub, Gitea, and GitLab with sandboxed Pi workers, draft change requests, and fail-closed publication | Python / Podman |
| [`omagents/.github`](https://github.com/omagents/.github) | Organization profile, brand assets, and repository social-preview cards | Markdown, SVG, PNG |

## Install

Choose the package for your host. Every installer takes no host positional argument; `@omagents/core` is installed automatically as a dependency and is not a separate user plugin.

```sh
# OpenCode
npx @omagents/omagents

# Codex
npx @omagents/omagents-codex

# DeepSeek Harness
dsh plugin --profile web add @omagents/omagents-dsh

# Pi
npx @omagents/omagents-pi
```

Restart the host after installation. Node.js `^24.22.3 || >=26.13.1` is required for DSH and the repository tooling; Python-backed skills need Python 3.11+ on PATH.

## What it provides

- **Native by default.** Host tools, subagents, and interfaces stay in charge—no second agent loop, second LLM router, or mandatory methodology.
- **31 language-neutral skills.** 16 OmAgents skills plus 15 pinned Superpowers skills share one catalog on every host, with compact guided routing and on-demand bodies.
- **MCP and Search Proxy.** Built-in local and remote MCP servers, plus an automatic `Exa → Keenable → You.com` Search Proxy in `auto` mode with explicit single-provider opt-outs.
- **Durable background jobs.** OpenCode V2, DSH, and Pi observe native subagents through a scoped Job Board with honest cancellation, typed results, bounded `read_artifact` reads, and restart reconciliation.
- **Adaptive Deep Research.** Hard-budget `auto`/`quick`/`standard`/`deep` modes, lease-safe dispatch, evidence audits, trusted research tools on Pi, and Jinja2 reports.
- **Shared code intelligence.** One preview-first LSP engine across all hosts, with diagnostics, navigation, symbols, and Linux-only secure mutation.
- **Python tooling.** A persistent agent base plus on-demand project overlays that never modify an existing project `.venv`.

## Languages

The product READMEs are maintained in five languages: [English](https://github.com/omagents/omagents/blob/main/README.md), [简体中文](https://github.com/omagents/omagents/blob/main/README.zh-cn.md), [日本語](https://github.com/omagents/omagents/blob/main/README.ja.md), [한국어](https://github.com/omagents/omagents/blob/main/README.ko.md), and [Türkçe](https://github.com/omagents/omagents/blob/main/README.tr.md). The website mirrors the same five languages.

## Brand assets

This repository is the versioned source of truth for the OmAgents organization mark and repository social-preview cards.

| Asset | Files | Use |
| --- | --- | --- |
| OmAgents mark | [`assets/logo/omagents-logo.svg`](assets/logo/omagents-logo.svg), [`assets/logo/omagents-logo.png`](assets/logo/omagents-logo.png) | Organization avatar / square logo, 1024×1024 |
| Repository social previews | [`assets/social-preview/`](assets/social-preview/) | OpenGraph cards, 1280×640 |

See [`assets/README.md`](assets/README.md) for the full inventory and upload targets.

> [!NOTE]
> GitHub does not expose REST or GraphQL upload endpoints for organization avatars or repository social-preview images. The files in this repository are the backed-up source assets; upload them through the GitHub web UI when they change.

## License

OmAgents is MIT-licensed. See [`omagents/omagents` LICENSE](https://github.com/omagents/omagents/blob/main/LICENSE). The website's templates and styles retain their [valkey.io](https://valkey.io) BSD 3-Clause provenance as described in [`omagents/omagents.github.io` NOTICE](https://github.com/omagents/omagents.github.io/blob/main/NOTICE).
