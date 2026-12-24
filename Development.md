# Development

The repo is small: six source files, two test files, three workflows. It uses
[uv](https://docs.astral.sh/uv/) for dependency management, ruff for lint, and
pytest for tests. Python 3.10 or newer.

## Clone and sync

```
git clone https://github.com/reportmate/reportmate-mcp
cd reportmate-mcp
uv sync --group dev
```

## Lint and test

The same two commands CI runs:

```
uv run ruff check .
uv run pytest -q
```

The tests never touch the network. `tests/test_mcp.py` covers credential
resolution, the read-only default, admin registration and approval, the ten
module names, path encoding, rejection of other paths, and the calendar version
stamp. `tests/test_parity.py` checks every API operation and query parameter in
`tests/openapi.json` against the tools. `pytest.ini` sets `asyncio_mode = auto`,
so async test functions need no decorator.

## Run it locally

With the URL and a credential set, the console script starts a stdio
server:

```
uv run reportmate-mcp
```

It will sit waiting for MCP protocol frames on stdin, which is correct — it is
meant to be launched by a client. To drive it by hand, use the MCP Inspector or
point a client at it as described in [[Client Setup]].

## Layout

| Path | Contents |
|---|---|
| `src/reportmate_mcp/__init__.py` | `__version__`, the calendar version literal |
| `src/reportmate_mcp/__main__.py` | `main()`, the `reportmate-mcp` console script |
| `src/reportmate_mcp/config.py` | `Config` dataclass, env resolution, auth header |
| `src/reportmate_mcp/client.py` | `ReportMateClient`, an httpx `AsyncClient` wrapper |
| `src/reportmate_mcp/server.py` | The `FastMCP` instance, `MODULES`, the read tools |
| `src/reportmate_mcp/admin.py` | The admin tools and their approval prompt |
| `tests/test_mcp.py` | Config, registration, request-shaping, approval and version tests |
| `tests/test_parity.py` | Coverage of the API by the tools |
| `tests/openapi.json` | The API spec the parity tests read |

## Adding a tool

Tools are plain async functions decorated with `@mcp.tool` in `server.py`. The
docstring becomes the tool description the agent sees, so write it as
instructions to an agent, not as an implementation note. Type annotations become
the parameter schema. Run `tests/test_parity.py`: a new API operation or
parameter must be exposed by a tool or excluded there with a reason.

Write tools go in `admin.py`. Tools are shaped around questions rather than one
per endpoint; if a question can be answered by an existing tool, do not add
another.

## CI and releases

`.github/workflows/ci.yml` runs sync, ruff, and pytest on pushes and pull
requests to `main`, with in-progress runs cancelled per ref.

`.github/workflows/build.yml` builds the `linux/amd64` image from the
`Dockerfile` and pushes it to `ghcr.io/reportmate/reportmate-mcp`. It runs on
pushes to `main`, on `v*` tags, and on pull requests — but a pull-request run
builds without pushing and does not log in to the registry. Tags applied are the
branch name, the tag name, the long commit SHA, and `latest` on the default
branch.

`.github/workflows/openapi-sync.yml` runs weekly and on demand. It regenerates
`tests/openapi.json` from the API source, runs the parity tests, and opens a
pull request when the spec changes.

Contributions go through pull requests against `main`.

## License

AGPL-3.0-or-later. A commercial license is available for organizations that
cannot meet the AGPL's terms; see `COMMERCIAL-LICENSE.md`.
