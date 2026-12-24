# Architecture

How the server is put together and why it is shaped the way it is. The whole
implementation is about 1,300 lines across six files.

## Modules

| Module | Responsibility |
|---|---|
| `config.py` | `Config`, a frozen dataclass. `from_env()` validates and resolves `REPORTMATE_API_URL` plus one credential; `auth_header()` picks the header. |
| `client.py` | `ReportMateClient`, a wrapper around an `httpx.AsyncClient` with the base URL, auth header, `Accept`, and `User-Agent` baked in. `request(method, path, params, json)`, plus `get`, `get_text` and `aclose`. A non-2xx response raises with the API's message. |
| `server.py` | The `FastMCP("reportmate")` instance, the `MODULES` tuple, the `Scope` model, and the 37 read tools. |
| `admin.py` | The 16 admin tools and the operator-approval prompt, registered only when `REPORTMATE_MCP_ADMIN` is set. |
| `__init__.py` | `__version__`, the calendar version literal. |
| `__main__.py` | `main()` — calls `mcp.run()`. Registered as the `reportmate-mcp` console script. |

## Request flow

A tool call travels one hop and comes back:

```
agent -> MCP client -> stdio -> FastMCP dispatch -> tool function
      -> ReportMateClient.request() -> HTTPS /api/v1/... -> ReportMate API
```

Most tool functions only build a request. The shared helpers and the exceptions
are:

- `query()` drops unset values and comma-joins lists; `exact()` JSON-encodes
  names that may contain a comma.
- `segment()` URL-encodes each path argument as exactly one segment, so an
  argument cannot address a different endpoint.
- `search_devices` filters in Python when given a query.
- `report_filter_values` and the application tools reject scope fields the
  endpoint would ignore.
- Admin tools that delete data or write inventory states ask the operator for
  approval first.

## Lazy client construction

`server.py` holds a module-level `_client` that starts as `None`. The `client()`
helper builds it on first use:

```python
def client() -> ReportMateClient:
    global _client
    if _client is None:
        _client = ReportMateClient(Config.from_env())
    return _client
```

That is deliberate — the module imports cleanly with no environment set, which
is what lets the test suite import `server` and enumerate tools without
credentials. The cost is that a bad configuration surfaces as a failed tool
call rather than a failed startup.

The client is created once and reused for the process lifetime, so httpx keeps
the connection pool warm across tool calls. `aclose()` exists on the client but
nothing in the server calls it; the process exiting is the cleanup.

## The MODULES tuple

`server.py` defines the ten collection modules that match the dashboard tabs:

```
inventory  installs  applications  system  management
identity   hardware  peripherals   security  network
```

`get_device_module` and `module_report` type `module` as a `Literal` of the same
ten names, so the tool schema restricts it and other values are rejected
locally.

## Design decisions

**Read-only by default.** Write tools live in `admin.py` and exist only when
`REPORTMATE_MCP_ADMIN` is set. Approval comes from the client through MCP
elicitation, not from a tool argument, because the model fills in arguments and
may be acting on text a device reported.

**Question-shaped, not endpoint-shaped.** Tools are shaped around questions
rather than one per endpoint. `tests/test_parity.py` requires every API
operation and query parameter to be reached by a tool or excluded with a reason.

**Thin.** No caching and no retries. Responses are passed through, apart from
`search_devices` unwrapping the device array. Reports are paged by their
`limit` and `offset` arguments.

**Single-tenant per process.** Credentials come from the process environment, so
one running server is one fleet with one identity. Multiple fleets means
multiple server entries in your client config.

## Packaging

Hatchling builds a wheel from `src/reportmate_mcp`, with the version read from
the `__version__` literal in `__init__.py`. The `Dockerfile` is a
`python:3.12-slim` base that copies `pyproject.toml`, `README.md`, and `src`,
runs `pip install .`, and sets `reportmate-mcp` as the entry point. Environment
variables are supplied at run time; nothing is baked into the image.
