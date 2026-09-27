<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=f3d5da7307acb26223ad21be666e1348979b193093e2a94f16cdc45f0f409750 managed=d5d81a55a7ba8ab5ebbd0cb9f37380bae46808f7091990c171fd8d9d5cd01315 -->
# LLM-OVERVIEW — mcp-servers
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
A composite repository containing Model Context Protocol (MCP) servers, client tooling, agent frameworks, deployment artifacts, and reference documentation. The repository consolidates standard reference implementations of MCP servers (everything, fetch, filesystem, git), integrations for external services (Sentry, Semgrep, GitHub), testing utilities (`mcpcurl`, `mcp-test-client`, e2e test suites), agent orchestration toolkits (`mcp-agent`, Serena), and documentation for embedded database technologies (libSQL).

## Machine & Host Ownership
- **Repository**: `mcp-servers`
- **Checkout Path**: `/Volumes/2TB_SSD/GitHub/mcp-servers`
- **Host Context**: Local development and testing environment; no production runtime or live daemon is marked as running or active within repository evidence. External services referenced in documentation (such as Sentry APIs, Turso endpoints, and GitHub APIs) are third-party targets requiring explicit credentials and network connectivity.

## What is actually built
The repository contains multiple independent subsystems across Python, Go, and TypeScript/Node.js ecosystems:

- **Reference MCP Servers (`src/`)**:
  - `src/everything` (`@modelcontextprotocol/server-everything`): Node.js reference server implementing tools, resource templates (100 static test resources), prompt templates, sampling, progress notifications, and elicitation. Supports `stdio`, HTTP+SSE, and Streamable HTTP transports.
  - `src/fetch` (`mcp-server-fetch`): Python package using `uv`/pip that fetches web pages and converts HTML to markdown with configurable length chunking and robot.txt compliance.
  - `src/filesystem` (`@modelcontextprotocol/server-filesystem`): Node.js server providing scoped filesystem operations (reading, writing, directory listing, regex/glob search, diff-based editing) guarded by static command-line paths or dynamic MCP Roots (`roots/list`).
  - `src/git` (`mcp-server-git`): Python server exposing git repository management (status, diffs, branch management, log, commit, add, reset).
- **Client & Diagnostic Tooling**:
  - `cmd/mcpcurl`: Go CLI application (Go 1.21+) connecting to MCP servers via stdio, reading `tools/list` schemas, and generating interactive CLI subcommands dynamically.
  - `packages/mcp-test-client`: Node.js/TypeScript CLI powered by Vercel AI SDK and GPT-4 to interact with MCP servers over stdio or remote SSE (supporting OAuth 2.1 with PKCE).
  - `e2e/`: Go integration test harness (`--tags e2e`) executing black-box tests against `github-mcp-server` Docker containers interacting with the GitHub API.
- **Provider Middleware & Charts**:
  - `packages/mcp-server` (`@sentry/mcp-server`): Stdio MCP middleware for Sentry API with OpenAI-powered natural language query translation for issues and events (`search_issues`, `search_events`).
  - `chart/semgrep-mcp`: Helm chart configuring Kubernetes deployment for the `semgrep/mcp:main` Docker container.
- **Agent Frameworks**:
  - `mcp-agent` (root `README.md`): Python agent framework orchestrating composable patterns (Augmented LLM, Swarm, Parallel, Evaluator-Optimizer, Router) using MCP servers managed by `MCPApp` and `MCPConnectionManager`.
  - `serena-extracted/serena-main`: Python-based coding agent toolkit and MCP server providing semantic code editing and language server integrations (LSP via `solidlsp`).
- **Vendored Documentation**:
  - `docs/libsql/`: Specifications and documentation for the libSQL database engine and `@libsql/client` TypeScript driver.

## Canonical entry points
- **Go CLI Tools**:
  - Build `mcpcurl`: `cd cmd/mcpcurl && go build -o mcpcurl`
  - Execute `mcpcurl`: `./mcpcurl --stdio-server-cmd="<server command>" tools [command] [flags]`
  - Run E2E tests: `GITHUB_MCP_SERVER_E2E_TOKEN=[REDACTED] go test -v --tags e2e ./e2e`
- **Node.js Servers & Clients**:
  - Run Everything server: `npx @modelcontextprotocol/server-everything [stdio|sse|streamableHttp]`
  - Run Filesystem server: `npx @modelcontextprotocol/server-filesystem <allowed-directory-paths>`
  - Run Sentry MCP server: `npx @sentry/mcp-server@latest --access-token=[REDACTED] --host=<host>`
  - Build and launch MCP Test Client: `pnpm install && pnpm build && pnpm mcp-test-client`
- **Python MCP Servers & Agents**:
  - Run Fetch server: `uvx mcp-server-fetch` or `python -m mcp_server_fetch`
  - Run Git server: `uvx mcp-server-git --repository <path>` or `python -m mcp_server_git --repository <path>`
  - Run Serena server: `uvx --from git+https://github.com/oraios/serena serena start-mcp-server` or `uv run serena start-mcp-server`
  - Run mcp-agent apps: `uv run main.py` (after configuring `mcp_agent.config.yaml` and credentials)
- **Kubernetes / Helm**:
  - Deploy Semgrep MCP: `helm install my-semgrep-mcp ./chart/semgrep-mcp`
<!-- janitor:end:overview -->
