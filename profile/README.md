<div align="center">

<img src="https://raw.githubusercontent.com/omagents/.github/main/assets/logo/omagents-logo.png" width="140" alt="OmAgents logo" />

# OmAgents

**Multi-host agent toolkit with 31 skills, MCP, and durable background jobs.**

[![License: MIT](https://img.shields.io/badge/license-MIT-9ce2bf.svg)](https://github.com/omagents/omagents/blob/main/LICENSE)
[![Hosts](https://img.shields.io/badge/hosts-OpenCode%20%7C%20Codex%20%7C%20DSH%20%7C%20Pi-5eb7ff.svg)](https://omagents.github.io/topics/hosts/)

`native tools` → `native subagents` → `no second agent loop`

</div>

---

OmAgents extends **OpenCode**, **Codex**, **DeepSeek Harness (DSH)**, and **Pi** with 31 skills (16 OmAgents + 15 Superpowers), MCP integrations, durable background jobs, adaptive Deep Research, a shared LSP engine, and Python tooling. A shared Core package keeps state and host-neutral behavior consistent while native host tools, subagents, and interfaces remain in charge.

```console
$ npx @omagents/omagents
$ npx @omagents/omagents-codex
$ dsh plugin --profile web add @omagents/omagents-dsh
$ npx @omagents/omagents-pi
```

## Repositories

| Repository | What it does |
| --- | --- |
| [`omagents`](https://github.com/omagents/omagents) | Multi-host toolkit, shared Core, and the OpenCode, Codex, DSH, and Pi packages |
| [`omagents.github.io`](https://github.com/omagents/omagents.github.io) | Documentation and public site at [omagents.github.io](https://omagents.github.io) in English, Simplified Chinese, Japanese, Korean, and Turkish |
| [`steward`](https://github.com/omagents/steward) | Self-hosted multi-repository maintenance agent for GitHub, Gitea, and GitLab with sandboxed Pi workers, draft change requests, and fail-closed publication |
| [`.github`](https://github.com/omagents/.github) | Organization profile, brand assets, and repository social previews |

## License

OmAgents is MIT-licensed. The website retains its valkey.io BSD 3-Clause template provenance. Brand assets and organization metadata live in
[`omagents/.github`](https://github.com/omagents/.github).
