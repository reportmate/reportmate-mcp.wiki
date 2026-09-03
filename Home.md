# reportmate-mcp

`reportmate-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io)
server that exposes a ReportMate device fleet to AI agents. It registers eight
read-only tools over the ReportMate REST API, so an agent can answer questions
like "which devices have not checked in this week?" or "what does the security
module say about `WS-0001`?" without being handed raw database access.

It is a thin layer. Every tool is a single authenticated `GET` against a
`/api/v1/*` endpoint on a ReportMate API instance you already run; the server
holds no state and no database connection of its own. Mutating endpoints
(archive, delete) are deliberately not registered.

## Where it sits

Agents talk to `reportmate-mcp`; `reportmate-mcp` talks to
[reportmate-api](https://github.com/reportmate/reportmate-api), the same backend
the dashboard and the CLI use. The device agents write into that API, so
whatever the fleet has reported is what the tools return.

```
MCP client  ->  reportmate-mcp  ->  reportmate-api  ->  Postgres
                                        ^
                                        |
                            reportmate-client-win / -mac
```

## Contents

- [[Getting Started]] — install, set two environment variables, run it.
- [[Tools Reference]] — every tool, its parameters, its return shape, and the
  upstream endpoint it calls.
- [[Configuration]] — the environment variables the server reads.
- [[Client Setup]] — Claude Desktop, Claude Code, and generic MCP client config.
- [[Architecture]] — module layout, request flow, design decisions.
- [[Example Prompts]] — fleet questions and the tools that answer them.
- [[Development]] — clone, sync, lint, test, build the image.
- [[Troubleshooting]] — failure modes and their causes.

## Other ReportMate repos

| Repo | What it is |
|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | FastAPI ingest + query backend |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | Windows agent (C# / .NET) |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | Cross-platform admin CLI |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | Marketing site, reportmate.app |
