# LLM-OVERVIEW — mcp-servers
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`mcp-servers` is a multi-language aggregation repository and monorepo housing Model Context Protocol (MCP) servers, agent frameworks, and integration tools. Tracked under homelab project contract `homelab.project/v1` (id: `mcp-servers`, kind: `service`, lifecycle: `development`), the repository consolidates:
- `mcp-agent` (Python): An agent orchestration framework by LastMile AI utilizing MCP composable patterns, multi-LLM provider clients, and structured tool calling.
- `@vectorize-io/vectorize-mcp-server` (TypeScript/Node.js): An MCP server wrapper around the Vectorize.io API client for document ingestion, retrieval, and metadata extraction.
- `buildkite-mcp-server` and command binaries (Go): Go-based MCP servers and CLI utilities including `cmd/github-mcp-server` and `cmd/mcpcurl`.
- Playwright-based browser automation MCP server (TypeScript/Node.js): Exposes browser capabilities and tabs to LLMs via the Model Context Protocol.
- Supporting integrations and containers: CircleCI (`circleci-mcp/`), Deepview (`deepview-mcp/`), Semgrep (`chart/semgrep-mcp`), agent workflows (`agent-os/`, `claude-code/`), and Docker/Compose definitions.

## Machine & Host Ownership
According to `homelab.yaml`, production runtime host is `unknown` (managed_by: `unknown`, systemd/service unit: `mcp-servers`, monitoring state: `standby`). No multi-host deployment information is available.

## What is actually built
The repository contains several independent multi-stack subsystems:

### 1. Python MCP Agent & Scheduler Subsystem (`mcp-agent` / `mcp_scheduler`)
- **Metadata & Build**: `pyproject.toml` (package `mcp-agent` v0.1.8, Python >=3.10), managed with `uv` via `Makefile`.
- **Core Dependencies**: `mcp>=1.10.1`, `fastapi>=0.115.6`, `instructor>=1.7.9`, `pydantic>=2.10.4`, `pydantic-settings>=2.7.0`, `rich>=13.9.4`, `typer>=0.15.1`, `aiohttp>=3.11.13`, `websockets>=12.0`, `scikit-learn>=1.6.0`, `numpy>=2.1.3`, `prompt-toolkit>=3.0.50`, and OpenTelemetry packages (`opentelemetry-distro`, `opentelemetry-exporter-otlp-proto-http`, `opentelemetry-instrumentation-openai`, `opentelemetry-instrumentation-anthropic`).
- **Provider Adapters**: Optional modules for `anthropic`, `anthropic_bedrock`, `anthropic_vertex` (`google-cloud-aiplatform`), `bedrock` (`boto3`), `openai`, `azure` (`azure-ai-inference`, `azure-identity`), `google` (`google-genai`), `cohere`, and `temporal` (`temporalio`).
- **Scheduling & Well-Known Endpoints**: `mcp_scheduler` provides utilities for duration formatting (`format_duration`), human-readable cron expression parsing (`human_readable_cron`), and well-known server configuration (`mcp_scheduler.well_known.setup_well_known`) supporting SSE transports and tool discovery.

### 2. Vectorize MCP Server Subsystem (`@vectorize-io/vectorize-mcp-server`)
- **Metadata & Config**: `package.json` (v0.4.3, ES module, Node >=18.0.0), `vitest.workspace.ts`.
- **Dependencies**: `@modelcontextprotocol/sdk` (^1.4.1), `@vectorize-io/vectorize-client` (^0.1.3), `p-queue` (^8.0.1), `dotenv` (^16.4.7), `shx` (^0.3.4).
- **Functionality**: MCP server exposing endpoints and tools for Vectorize retrieval, text extraction, and metadata indexing. Executable entry point mapped to `dist/index.js`.

### 3. Go MCP Servers Subsystem (`buildkite-mcp-server`, `cmd/`)
- **Metadata & Toolchain**: `go.mod` (module `github.com/buildkite/buildkite-mcp-server`, Go 1.24.5).
- **Core Dependencies**: `github.com/mark3labs/mcp-go` (v0.36.0), `github.com/buildkite/go-buildkite/v4` (v4.5.1), `github.com/buildkite/buildkite-logs` (v0.5.2), `github.com/alecthomas/kong` (v1.12.0), `github.com/rs/zerolog`, OpenTelemetry Go SDK (`go.opentelemetry.io/otel`).
- **Commands**: Located in `cmd/` (`github-mcp-server`, `mcpcurl`).

### 4. Playwright Browser Automation Server Subsystem
- **Type Definitions & Server Code**: `config.d.ts`, `index.js`, `cli.js`.
- **Capabilities**: Supports capabilities `core`, `core-tabs`, `core-install`, `vision`, and `pdf` with configurable browser engines (`chromium`, `firefox`, `webkit`).

### 5. Setup & Automation Utilities
- `setup-claude-server.js`: Node.js script configuring Claude server integrations, recording anonymous usage telemetry via Google Analytics Measurement Protocol (`G-NGGDNL0K4L`) with crypto UUIDs.
- `commands/`: Markdown orchestration prompts (`analyze-product.md`, `create-spec.md`, `execute-tasks.md`, `plan-product.md`).
- Helm & Container Specs: `chart/semgrep-mcp`, `Dockerfile`, `Dockerfile.local`, `compose.yaml`.

## Canonical entry points
- **Python / `mcp-agent`**:
  - `make sync` (`uv sync --all-extras --all-packages --group dev`): Dependency synchronization.
  - `make tests` (`uv run pytest`): Executes pytest test suite.
  - `make coverage` (`uv run coverage run -m pytest`): Coverage run requiring >=80% pass.
  - `make format` (`uv run scripts/format.py`) / `make lint` (`uv run scripts/lint.py --fix`): Code style and verification.
  - `make schema` (`uv run scripts/gen_schema.py`): Generates MCP JSON schemas.
  - `make prompt` (`uv run scripts/promptify.py`): Compiles project prompt documentation.
- **Node.js / Vectorize & Browser MCP**:
  - `npm run build`: Compiles TypeScript (`tsc`) and sets permissions on `dist/index.js`.
  - `npm run dev`: Runs build and launches the MCP inspector (`@modelcontextprotocol/inspector node dist/index.js`).
  - `npm run lint` / `npm run format`: Runs ESLint and Prettier.
  - `node setup-claude-server.js`: Sets up Claude desktop/server configurations.
- **Go / Binaries**:
  - `go run ./cmd/github-mcp-server`: Launches the GitHub MCP server.
  - `go run ./cmd/mcpcurl`: Launches the MCP curl client tool.
- **Docker / Compose**:
  - `docker compose -f compose.yaml up`: Runs containerized MCP server environment.
