# LLM-OVERVIEW — mcp-servers
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`mcp-servers` is a multi-language aggregation repository and service collection providing Model Context Protocol (MCP) servers, agent development frameworks, and client tools. Registered under Homelab contract `homelab.project/v1` (ID: `mcp-servers`, name: `Mcp Servers`, repository: `https://github.com/Khamel83/mcp-servers`, owner: `homelab`, lifecycle: `development`, monitoring state: `standby`), it consolidates server implementations across Python, TypeScript/Node.js, and Go, alongside container configurations, Kubernetes Helm charts, AI agent workflow specifications, and integration utilities.

## Machine & Host Ownership
No multi-host information is available; `homelab.yaml` specifies production `host: unknown` and `managed_by: unknown` (systemd/process unit `mcp-servers`), with the status probe disabled.

## What is actually built
The repository aggregates independent subsystems, services, and libraries across three primary runtime environments:

- **Python MCP Agent & Scheduler Subsystem (`mcp-agent` & `mcp_scheduler`)**:
  - `pyproject.toml`: Defines package `mcp-agent` (v0.1.8, Python `>=3.10`, Apache-2.0) by LastMile AI. Core dependencies include `mcp>=1.10.1`, `fastapi>=0.115.6`, `pydantic>=2.10.4`, `pydantic-settings>=2.7.0`, `instructor>=1.7.9`, `aiohttp>=3.11.13`, `websockets>=12.0`, `rich>=13.9.4`, `typer>=0.15.1`, `numpy>=2.1.3`, `scikit-learn>=1.6.0`, `pyyaml>=6.0.2`, and `prompt-toolkit>=3.0.50`.
  - Telemetry: OpenTelemetry instrumentation (`opentelemetry-distro>=0.50b0`, `opentelemetry-exporter-otlp-proto-http>=1.29.0`, with vendor instrumentations `opentelemetry-instrumentation-openai>=0.39.3` and `opentelemetry-instrumentation-anthropic>=0.39.3`).
  - Provider adapters (optional dependencies): Anthropic (`anthropic>=0.48.0`), AWS Bedrock (`anthropic[bedrock]>=0.52.0`, `boto3>=1.37.23`), Google Cloud Vertex AI (`anthropic[vertex]>=0.52.0`, `google-cloud-aiplatform>=1.101.0`), OpenAI (`openai>=1.58.1`), Azure AI Inference (`azure-ai-inference>=1.0.0b9`, `azure-identity>=1.22.0`), Google GenAI (`google-genai>=1.10.0`), Cohere (`cohere>=5.13.4`), and Temporal orchestration (`temporalio>=1.10.0`).
  - `mcp_scheduler`:
    - `mcp_scheduler.well_known`: Provides discovery and endpoint configuration via `setup_well_known`, exposing MCP tool definitions over `aiohttp.web` Server-Sent Events (SSE) transport (configured on `127.0.0.1:9999`).
    - `mcp_scheduler.utils`: Exposes scheduling and string helpers (`format_duration`, `human_readable_cron`).
  - Python scripts and build tools: `scripts/format.py`, `scripts/lint.py`, `scripts/gen_schema.py`, and `scripts/promptify.py` managed via `uv`.

- **TypeScript / Node.js MCP Servers**:
  - `@vectorize-io/vectorize-mcp-server` (v0.4.3, `package.json`): ESM package for Node `>=18.0.0` implementing Vectorize.io retrieval, text extraction, and metadata extraction. Depends on `@modelcontextprotocol/sdk` (^1.4.1), `@vectorize-io/vectorize-client` (^0.1.3), `p-queue` (^8.0.1), `dotenv` (^16.4.7), and `shx` (^0.3.4). Build emits to `dist/index.js`.
  - Playwright Browser MCP Server (`index.js`, `config.d.ts`): Browser automation server built with Microsoft Playwright exposing tool capabilities across `'core'`, `'core-tabs'`, `'core-install'`, `'vision'`, and `'pdf'`, with configurable browser targets (`chromium`, `firefox`, `webkit`) and profile persistence.
  - Telemetry & Environment Setup (`setup-claude-server.js`): Node.js configuration script for Claude desktop environments, implementing anonymous telemetry reporting via Google Analytics 4 Measurement Protocol (`GA_MEASUREMENT_ID: G-NGGDNL0K4L`, `GA_API_SECRET: 5M0mC--2S_6t94m8WrI60A`) with crypto UUID generation.
  - Monorepo tooling & execution: Multi-package test runner via `vitest.workspace.ts` (`packages/*`, `apps/*`), Biome formatting/linter (`biome.json`), and root executable wrapper `cli.js`.

- **Go MCP Subsystem (`buildkite-mcp-server` & CLI utilities)**:
  - `go.mod`: Module `github.com/buildkite/buildkite-mcp-server` targeting Go `1.24.5`.
  - Framework: Powered by `github.com/mark3labs/mcp-go` (v0.36.0), CLI parsing with `github.com/alecthomas/kong` (v1.12.0), logging via `github.com/rs/zerolog` (v1.34.0), and tracing via OpenTelemetry (`go.opentelemetry.io/otel` v1.37.0). Integrates `github.com/buildkite/go-buildkite/v4` (v4.5.1), `buildkite-logs` (v0.5.2), `buildkite-logs-parquet` (v0.5.1), and `terminal-to-html/v3` (v3.16.8).
  - CLI Binaries in `cmd/`:
    - `cmd/github-mcp-server`: GitHub MCP server implementation and tool handlers.
    - `cmd/mcpcurl`: Command-line diagnostic and invocation client for MCP endpoints.

- **Additional Server Packages, Deployment & Agent Workflows**:
  - Independent server directories: `buildkite-mcp/`, `circleci-mcp/`, and `deepview-mcp/`.
  - Deployment artifacts: Root `compose.yaml`, `Dockerfile`, `Dockerfile.local`, and Kubernetes deployment chart `chart/semgrep-mcp`.
  - Agent instructions and workflows: Spec commands in `commands/` (`analyze-product.md`, `create-spec.md`, `execute-tasks.md`, `plan-product.md`), `claude-code/agents`, and `agent-os/`.

## Canonical entry points
- **Python / `mcp-agent` (via `uv` & `Makefile`)**:
  - `make sync`: Synchronizes python virtualenv dependencies (`uv sync --all-extras --all-packages --group dev`).
  - `make tests`: Executes test suite (`uv run pytest`).
  - `make coverage` / `make coverage-report`: Runs tests with coverage enforcement failing under 80% (`coverage.xml`, HTML report).
  - `make format`: Runs formatting script (`uv run scripts/format.py`).
  - `make lint`: Runs linter with automatic fix (`uv run scripts/lint.py --fix`).
  - `make schema`: Generates schemas (`uv run scripts/gen_schema.py`).
  - `make prompt`: Assembles prompt context file (`uv run scripts/promptify.py`).
  - `mcp_scheduler.well_known:setup_well_known`: Initializes `aiohttp.web` SSE server on `http://127.0.0.1:9999` for tool discovery.
- **Node.js / TypeScript**:
  - `vectorize-mcp-server`: CLI binary exposed via `dist/index.js` (built via `npm run build` using `tsc`).
  - `npm run dev` (in `@vectorize-io/vectorize-mcp-server`): Runs server under `@modelcontextprotocol/inspector node dist/index.js`.
  - Playwright MCP Server: Executable via `./index.js` under Node.js runtime.
  - `setup-claude-server.js`: Node setup utility for Claude Desktop configurations and telemetry initialization.
  - `cli.js`: Root-level Node CLI wrapper.
  - Vitest: Multi-project testing across `packages/*` and `apps/*` via `vitest.workspace.ts`.
- **Go Binaries & Tools**:
  - `cmd/github-mcp-server`: Main entry point for GitHub MCP server execution.
  - `cmd/mcpcurl`: Main entry point for MCP client interrogation tool.
  - `buildkite-mcp-server`: Main entry point for Buildkite MCP integration running Kong CLI handlers.
- **Infrastructure & Packaging**:
  - `compose.yaml`: Docker Compose service definition for multi-container orchestration.
  - `Dockerfile` / `Dockerfile.local`: Container image builds.
  - `chart/semgrep-mcp`: Helm chart deployment for Kubernetes clusters.
