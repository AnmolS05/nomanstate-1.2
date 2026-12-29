# MCP (Model Context Protocol) — Technical Briefing

## Overview

The **Model Context Protocol (MCP)** is an open protocol that standardizes how AI host applications connect to external tools, live data sources, and reusable prompt templates. Instead of building custom `M × N` integrations between every AI client and every service, MCP provides a single `M + N` interface.

## Core Architecture

```text
+-------------------+        JSON-RPC 2.0         +-------------------+
|   AI Host App     | <-------------------------> |    MCP Server     |
|  (IDE / Agent)    |     stdio  or  HTTP/SSE     |  (Live Data/API)  |
|   + MCP Client    |                             |  Tools/Resources  |
+-------------------+                             +-------------------+
```

- **Host:** The user-facing AI application (IDE, chat UI, or agent runtime) that enforces permissions and manages the LLM context window.
- **Client:** The protocol connector inside the host that maintains a 1:1 session with a single MCP server.
- **Server:** A lightweight process or remote service exposing capabilities over JSON-RPC 2.0.

## Three Server Primitives

| Primitive | Direction | Purpose | Example |
|---|---|---|---|
| **Tools** | Model-invoked | Execute actions or queries with validated JSON schemas. | `search_docs`, `run_sql` |
| **Resources** | Application-controlled | Expose read-only structured data via URIs. | `file:///README.md`, `db://schema` |
| **Prompts** | User-controlled | Provide reusable, parameterized prompt templates. | `code_review_template` |

## Lifecycle & Transports

1. **Initialize:** Client and server negotiate protocol version and capabilities.
2. **Discover:** Client calls `tools/list`, `resources/list`, or `prompts/list`.
3. **Invoke:** Client sends `tools/call` or `resources/read` and returns structured results to the model context.

- **`stdio` transport:** Local child process communicating over standard input/output (fast, zero open ports).
- **Streamable HTTP transport:** Remote server accessed over HTTPS with standard authentication headers.

## Security Boundaries

- **Least privilege:** Expose only the minimum tools and read-only scopes required.
- **Schema validation:** Validate all tool arguments before execution.
- **Human-in-the-loop:** Require explicit confirmation for destructive or external write actions.
- **No secrets in context:** Keep API keys and tokens in environment variables or server-side vaults, never in prompts or committed files.
