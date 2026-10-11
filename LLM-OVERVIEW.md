# LLM-OVERVIEW — mcp-servers
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is

A multi-language monorepo aggregating Model Context Protocol (MCP) servers and the `mcp-agent` framework. The repository (`https://github.com/Khamel83/mcp-servers`) is a homelab-owned collection of accessible MCP server implementations plus the upstream `mcp-agent` Python framework. It is not a single deployable service; it is a curated inventory of independent MCP server projects, each with its own build system, language runtime, and dependency graph.

The `homelab.yaml` project contract declares `lifecycle: development`, `monitoring.state: standby`, and no production host or managed-by target. Recent commits are janitor-driven branch/worktree inventory updates plus initial MCP server onboarding (`feat: Add all accessible MCP servers as regular files`, `feat: Add initial MCP servers`).

## Machine & Host Ownership

No multi-host information is available. The `homelab.yaml` records `runtime.production.host: unknown` and `managed_by: unknown`; the status probe is disabled. This repo does not currently run on any known production machine.

## What is actually built

### Subsystem inventory (by language/runtime)

**Python — `mcp-agent` framework** (`pyproject.toml`, `Makefile`)
- Package: `mcp-agent` v0.1.8, Apache-2.0, by Sarmad Qadri / lastmile-ai
- Core deps: `fastapi`, `pydantic`, `pydantic-settings`, `typer`, `rich`, `aiohttp`, `websockets`, `mcp>=1.10.1`, `opentelemetry-distro`, `instructor`, `numpy`, `scikit-learn`, `prompt-toolkit`
- Optional extras: `temporal` (temporalio), `anthropic` (+bedrock/vertex), `openai`, `azure`, `google`, `cohere`, `langchain`
- Build/test: `uv sync --all-extras --all-packages --group dev`; `uv run pytest`; coverage gate at 80%; `scripts/format.py`, `scripts/lint.py`, `scripts/gen_schema.py`, `scripts/promptify.py`
- Makefile targets: `sync`, `format`, `lint`, `tests`, `coverage`, `coverage-report`, `schema`, `prompt`

**Python — `mcp_scheduler`** (tests: `test_well_known.py`, `test_utils.py`)
- Module `mcp_scheduler.well_known`: `setup_well_known` — registers a well-known endpoint on an MCP server (SSE transport), exposing tool metadata (name, description, parameters)
- Module `mcp_scheduler.utils`: `format_duration(seconds)` → human string; `human_readable_cron(cron_expr)` → natural-language schedule description
- Test fixtures use `unittest.mock` to stub `DummyServer` / `DummyTool` with `config.server_name`, `server_version`, `server_address`, `server_port`, `transport`

**Node.js/TypeScript — `vectorize-mcp-server`** (`package.json`)
- Package: `@vectorize-io/vectorize-mcp-server` v0.4.3, ISC
- Deps: `@modelcontextprotocol/sdk ^1.4.1`, `@vectorize-io/vectorize-client ^0.1.3`, `dotenv`, `p-queue`, `shx`
- Scripts: `build` (tsc + chmod 755 dist/index.js), `dev` (build + MCP inspector), `lint`/`lint:fix` (eslint), `format` (prettier), `release` (build + npm publish)
- Keywords: mcp, vectorize, retrieval, metadata-extraction, text-extraction

**Node.js/TypeScript — Playwright MCP** (`config.d.ts`, `index.js`, `vitest.workspace.ts`)
- Microsoft Playwright MCP server; Apache-2.0
- `Config` type: `browser.browserName` (`chromium|firefox|webkit`), in-memory profile flag, tool capabilities (`core`, `core-tabs`, `core-install`, `vision`, `pdf`)
- Entry: `index.js` (ESM, `#!/usr/bin/env node`)
- Vitest workspace: `packages/*`, `apps/*`

**Go — `buildkite-mcp-server`** (`go.mod`)
- Module: `github.com/buildkite/buildkite-mcp-server`, Go 1.24.5
- Deps: `github.com/mark3labs/mcp-go v0.36.0`, `github.com/buildkite/go-buildkite/v4`, `github.com/buildkite/buildkite-logs`, `github.com/wolfeidau/buildkite-logs-parquet`, `github.com/alecthomas/kong` (CLI), `github.com/rs/zerolog`, OpenTelemetry SDK + OTLP gRPC exporter, Apache Arrow/Parquet for log extraction

**Other directories present** (from tree): `agent-os/`, `chart/semgrep-mcp/`, `circleci-mcp/`, `claude-code/agents/`, `cmd/github-mcp-server/`, `cmd/mcpcurl/`, `deepview-mcp/`, `bin/bump-version.sh`, `compress.py`, `cli.js`, `compose.yaml`, `Dockerfile`, `Dockerfile.local`, `codecov.yml`, `biome.json`

### Cross-cutting configuration
- `homelab.yaml`: schema `homelab.project/v1`; project id `mcp-servers`; kind `service`; lifecycle `development`; owner `homelab`; monitoring `standby`; no required/optional dependencies; no secrets references; docs index `README.md`
- `compose.yaml` + `Dockerfile` + `Dockerfile.local`: container orchestration present but no deployment target
- `biome.json`: JS/TS linter/formatter config (likely for Playwright MCP or vectorize)
- `codecov.yml`: CI coverage reporting
- `vitest.workspace.ts`: monorepo test workspace spanning `packages/*` and `apps/*`

### Documentation files present
`README.md`, `AGENT.md`, `CLAUDE.md`, `CONTEXT.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `DEVELOPMENT.md`, `DOCKER.md`, `FAQ.md`, `PRIVACY.md`, `RELEASING.md`, `SECURITY.md`, `SUPPORT.md`, `CODEOWNERS`, `CODE_OF_CONDUCT.md`, `LICENSE`/`LICENSE.md`, `LLMS.txt`, `commands/` (analyze-product.md, create-spec.md, execute-tasks.md, plan-product.md)

## Canonical entry points

| Subsystem | Entry point | Language |
|---|---|---|
| mcp-agent framework | `src/mcp_agent/` (Python package, `uv run`) | Python |
| mcp_scheduler | `mcp_scheduler.well_known:setup_well_known` | Python |
| vectorize-mcp-server | `dist/index.js` (bin: `vectorize-mcp-server`) | Node.js |
| Playwright MCP | `index.js` | Node.js |
| buildkite-mcp-server | `main` package (Go, kong CLI) | Go |
| github-mcp-server | `cmd/github-mcp-server/` | Go (inferred) |
| mcpcurl | `cmd/mcpcurl/` | Go (inferred) |

## Gotchas

- This is a multi-project monorepo; there is no single build or test command. Each subsystem has its own toolchain (uv/pytest, npm/tsc, go build, vitest).
- The `homelab.yaml` is the authoritative project contract; it declares no production runtime, no health checks, and no secret references.
- The status probe is disabled (`JANITOR_RUN_STATUS_PROBE=1` to enable `scripts/status.py`).
- No `AGENTS.md` is present in the repository; the header references it as the behavior authority but it does not exist on disk.
- The `README.md` and `pyproject.toml` reflect the upstream `mcp-agent` project (lastmile-ai), not the homelab wrapper — the homelab contract in `homelab.yaml` is the local source of truth.
- `setup-claude-server.js` contains hardcoded Google Analytics credentials (`GA_MEASUREMENT_ID`, `GA_API_SECRET`) — treat as sensitive; do not propagate.
- The `1080_60.mp4` file at repo root is an unexplained binary artifact.

<!-- janitor:brief-provenance
{"body_sha256": "da978e903e885b574cf710fb6c60d1dd0c083a2ee11207c6a8bf7961af0bc0f0", "default_branch": "main", "generated_at": "2026-10-04T12:51:56+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "a897337feaf2baf00bc0216e4e1e0c6efa441a6dd88e03374b57e5d23aa0aa51", "Makefile": "73607824fcde3e43b8635510631afcb5b12562153e06105e6991e6f7013f3149", "README.md": "55dad9e1d77a7e1e2a733a0102697d1231f50c5da276479176b9df765dcfc139", "config.d.ts": "d32353912e7a7a47853bdb1667888cb58ad4d5787463970ef25713209bc6a7e2", "go.mod": "877071b6beb1ed1fba43ea7b9583d045ad988cab2bec5b3605b676a381fa9b79", "homelab.yaml": "238a8415170deca7e1b5b57c695667e931b9bec1201f180dd0e8c181f62a52b4", "index.js": "fcfc7a6fcc39f09194bfa10c0178320864b80ed4f8515f9fea250965dd996792", "package.json": "b718323273917ad489653e41a53a0b5a8774e1a788bcb4da0861cdf1355fec3f", "pyproject.toml": "d021d2e26931ec58acbac8c6471e3aa925298d957408a92e7b1a1bd324df65ff", "setup-claude-server.js": "8696105d9371f07a61a88e74d88d9d080dd1a55442211bf9de0561ab1c40b5ec", "test_utils.py": "d90f1e6cc8b4242b32a1125cc3b3b214fcac38d1eb6aa9b3a72e815a99dc65b5", "test_well_known.py": "0d8fa62ca6151921aae7ae2ce9ea33573dce89689aeb613a92c31bd3a5567093", "vitest.workspace.ts": "fb6d47920198637027df8fb936aecff83ecd9aa9089815a3d03ec67453128267"}, "lifecycle": "archived", "observed_default_branch_sha": "106af48efc7ee76a5c609a834dedf6180c1988b3", "origin_repository": "Khamel83/mcp-servers", "prompt_sha256": "e3a717d428fadca3f0613c4e7320ca634032787794403adcbd3c480b34ecc46b", "repository": "Khamel83/mcp-servers", "repository_id": "R_kgDOPaJhzg", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:51:09+00:00", "source_sha": "49fb92b135486a99e94de75384ecff693438522b", "source_status": "local_commit", "visibility": "public"}
-->
