# reportmate-mcp

`reportmate-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io)
server that exposes a ReportMate device fleet to AI agents. It registers 37
read-only tools over the ReportMate REST API, so an agent can answer questions
like "which devices have not checked in this week?" or "what does the security
module say about `WS-0001`?" without being handed raw database access.

It is a thin layer over the `/api/v1/*` endpoints of a ReportMate API instance
you already run; the server holds no state and no database connection of its
own. Mutating tools are off by default. Setting `REPORTMATE_MCP_ADMIN=1` adds 16
lifecycle and maintenance tools, which need an admin-scoped credential; those
that delete data or write inventory states ask the operator for approval through
the client.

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

- [[Getting Started]] — install, set the URL and a credential, run it.
- [[Tools Reference]] — every tool, its parameters, its return shape, and the
  upstream endpoint it calls.
- [[Configuration]] — the environment variables the server reads.
- [[Client Setup]] — Claude Desktop, Claude Code, and generic MCP client config.
- [[Architecture]] — module layout, request flow, design decisions.
- [[Example Prompts]] — fleet questions and the tools that answer them.
- [[Development]] — clone, sync, lint, test, build the image.
- [[Troubleshooting]] — failure modes and their causes.

## Other ReportMate repos

| Repo | Wiki | What it is |
|---|---|---|
| [reportmate-api](https://github.com/reportmate/reportmate-api) | [wiki](https://github.com/reportmate/reportmate-api/wiki) | FastAPI ingest + query backend; the API every tool calls |
| [reportmate-app-web](https://github.com/reportmate/reportmate-app-web) | [wiki](https://github.com/reportmate/reportmate-app-web/wiki) | Next.js dashboard |
| [reportmate-client-win](https://github.com/reportmate/reportmate-client-win) | [wiki](https://github.com/reportmate/reportmate-client-win/wiki) | Windows agent (C# / .NET), `managedreportsrunner` |
| [reportmate-client-mac](https://github.com/reportmate/reportmate-client-mac) | [wiki](https://github.com/reportmate/reportmate-client-mac/wiki) | macOS agent |
| [reportmate-cli](https://github.com/reportmate/reportmate-cli) | [wiki](https://github.com/reportmate/reportmate-cli/wiki) | Cross-platform admin CLI, `reportmateutil` |
| [terraform-azurerm-reportmate](https://github.com/reportmate/terraform-azurerm-reportmate) | [wiki](https://github.com/reportmate/terraform-azurerm-reportmate/wiki) | Azure deployment module |
| [terraform-aws-reportmate](https://github.com/reportmate/terraform-aws-reportmate) | [wiki](https://github.com/reportmate/terraform-aws-reportmate/wiki) | AWS deployment module |
| [selfhosted-docker-reportmate](https://github.com/reportmate/selfhosted-docker-reportmate) | [wiki](https://github.com/reportmate/selfhosted-docker-reportmate/wiki) | Docker Compose stack + Packer appliance |
| [reportmate-website](https://github.com/reportmate/reportmate-website) | [wiki](https://github.com/reportmate/reportmate-website/wiki) | Marketing site, reportmate.app |
