# Getting Started

The shortest path from nothing to an agent that can answer questions about your
fleet. You need a running ReportMate API and a credential for it; this server
does not talk to a database directly.

## 1. Get a credential

A scoped API key (preferred), an OIDC bearer token, or the shared client
passphrase your API is configured with. A read-scoped key is enough for every
default tool except `application_usage_for_day`. See [[Configuration]] for how
the three are used.

## 2. Install

From a clone, using [uv](https://docs.astral.sh/uv/):

```
git clone https://github.com/reportmate/reportmate-mcp
cd reportmate-mcp
uv sync
```

`uv sync` leaves the `reportmate-mcp` command inside the clone's virtual
environment, reachable through `uv run`. To put it on your `PATH`, which the
client examples assume, install it as a uv tool instead:

```
uv tool install git+https://github.com/reportmate/reportmate-mcp
```

Or pull the published image:

```
docker pull ghcr.io/reportmate/reportmate-mcp
```

## 3. Set the environment

```
export REPORTMATE_API_URL=https://reportmate.example.com
export REPORTMATE_API_KEY=rm_yourclient_yoursecret
```

## 4. Run it once

```
uv run reportmate-mcp
```

The process starts and waits silently. That is correct: it speaks MCP over stdio
and expects a client on the other end. If your environment is wrong you will see
`REPORTMATE_API_URL not set` or `no credential` instead — but note those are
raised lazily, on the first tool call, not at startup.

Press Ctrl-C and move on.

## 5. Register it with a client

Follow [[Client Setup]] for Claude Desktop, Claude Code, or a generic client.
The short version for Claude Code, with `reportmate-mcp` on your `PATH`:

```
claude mcp add reportmate \
  -e REPORTMATE_API_URL=https://reportmate.example.com \
  -e REPORTMATE_API_KEY=rm_yourclient_yoursecret \
  -- reportmate-mcp
```

## 6. Ask something

Start with the health check, which proves the URL is right, then a summary,
which proves the credential is:

> Use the reportmate tools to check the API health, then give me a fleet summary.

From there, [[Example Prompts]] has questions worth asking, and
[[Tools Reference]] documents what each tool returns.
