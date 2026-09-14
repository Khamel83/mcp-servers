# LLM-OVERVIEW — mcp-servers
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`mcp-servers` is a multi-language, multi-package repository containing model context protocol (MCP) server implementations, tooling, and integrations across Python (`mcp-agent`), Node.js/TypeScript (`@vectorize-io/vectorize-mcp-server`, Playwright-based MCP configuration), Go (`buildkite-mcp-server`), and Python-based task scheduling (`mcp_scheduler`). It also includes project contract configurations for homelab service integration (`homelab.yaml`).

## Machine & Host Ownership
Host configuration defined in `homelab.yaml`: runtime production host is `unknown`, managed by `unknown` under systemd/unit `mcp-servers`. Monitoring is in `standby` state with health checks reporting to `homelab-api` and events sent to `homelab-api:/observations`. No additional multi-host deployment context is defined.

## What is actually built
- **Python MCP Framework (`mcp-agent` v0.1.8)**: PyPI-packaged library (`pyproject.toml`) providing composable MCP agent patterns. Dependencies include `mcp >=1.10.1`, `fastapi`, `instructor`, `pydantic`, `opentelemetry` (distro, OTLP proto http, OpenAI, Anthropic), `typer`, `rich`, `aiohttp`, and `websockets`. Optional extras support `anthropic`, `openai`, `azure`, `google`, `cohere`, `bedrock`, and `temporal`. Managed via `Makefile` (`uv sync`, `uv run pytest`, `uv run coverage`).
- **Buildkite MCP Server (Go)**: Go module `github.com/buildkite/buildkite-mcp-server` (`go.mod`, Go 1.24.5) built using `github.com/mark3labs/mcp-go` (v0.36.0), `alecthomas/kong`, `buildkite/go-buildkite/v4`, `buildkite-logs`, and OpenTelemetry SDK/OTLP gRPC exporters (`go.opentelemetry.io/otel`).
- **Vectorize MCP Server (Node.js/TypeScript)**: ESM package `@vectorize-io/vectorize-mcp-server` v0.4.3 (`package.json`) targeting Node `>=18.0.0`. Uses `@modelcontextprotocol/sdk` (^1.4.1), `@vectorize-io/vectorize-client`, `dotenv`, and `p-queue`. Output binary built to `dist/index.js`.
- **Playwright MCP Server Configuration**: TypeScript/JavaScript configuration (`config.d.ts`, `index.js`) supporting browser tools (`chromium`, `firefox`, `webkit`) and tool capabilities (`core`, `core-tabs`, `core-install`, `vision`, `pdf`).
- **MCP Scheduler Subsystem**: Python package (`mcp_scheduler`) with utility functions (`human_readable_cron`, `format_duration` in `test_utils.py`) and `.well-known` endpoint setup for tool discovery (`test_well_known.py`).
- **Claude & CLI Integrations**: Scripting (`setup-claude-server.js`) providing server initialization and telemetry collection to Google Analytics (`G-NGGDNL0K4L`).

## Canonical entry points
- **TypeScript / Node.js**: `bin/` target `dist/index.js` (executable via `npm run build` or `npm run dev` with `@modelcontextprotocol/inspector`).
- **Python (`mcp-agent`)**: Invoked via `uv run` scripts, `pytest`, or importing `mcp_agent`. Commands defined in `Makefile` (`sync`, `lint`, `format`, `tests`, `schema`, `prompt`).
- **Go (`buildkite-mcp-server`)**: Main entry point under `cmd/` or module root execution (`go run .`).
- **CLI Utilities**: Root executable `cli.js`, versioning script `bin/bump-version.sh`, and schema generator `compress.py`.
