# Troubleshooting

Failure modes you can trace to something specific in the code, and what to do
about each.

## The server starts and prints nothing

Expected. `mcp.run()` uses the stdio transport, so the process reads MCP frames
from stdin and writes to stdout. There is no banner, no log line, and no port.
If you want to see it work, register it with a client ([[Client Setup]]) or
drive it with the MCP Inspector.

## A configuration error appears on the first tool call, not at startup

Also expected, and worth knowing when you are debugging. `server.py` builds the
API client lazily inside `client()`, so `Config.from_env()` does not run until a
tool is invoked. A missing variable therefore shows up as a failed tool call in
the agent's transcript rather than a process that refuses to start.

The two messages:

| Message | Cause |
|---|---|
| `REPORTMATE_API_URL not set (e.g. https://api.reportmate.app)` | `REPORTMATE_API_URL` missing or empty. |
| `no credential: set REPORTMATE_API_KEY (preferred), REPORTMATE_TOKEN or REPORTMATE_PASSPHRASE` | None of the three credential variables is set. |

The usual cause is that the variables are set in your shell but not in the MCP
client's server definition. The client launches the process itself and it does
not inherit your interactive shell's environment. Put them in the `env` block.

## 401 from every tool except `api_health`

That pattern is diagnostic, not a coincidence: `/api/v1/health/ready` is
unauthenticated upstream, so `api_health` succeeds regardless of your
credential while everything else fails. It means the URL is right and the API is
up, and the credential is wrong, revoked, or not accepted by that instance.

Only one credential is sent: the API key wins over `REPORTMATE_TOKEN`, which
wins over `REPORTMATE_PASSPHRASE`. A stale key will shadow a working
passphrase. Unset it to fall back.

## 403 from a tool

The credential is valid but lacks the scope the request needs. Most default
tools need `read`; `application_usage_for_day` needs `usage_aggregate`; admin
tools need admin scope. The shared passphrase can read but has no admin scope,
so admin tools can return 403 with it as well as with an under-scoped key.

## 404 on `get_device` or `get_device_module`

The serial number does not exist in that fleet. Nothing validates it locally, so
a typo goes straight upstream. Confirm it with `search_devices` first. Serial
number is ReportMate's primary device identifier — a hostname or asset tag will
not work here.

## A module name is rejected

`module` on `get_device_module` and `module_report` is restricted to the ten
names by the tool schema; other values are rejected locally. For full install
records use `module_report` with `module="installs"` and `full=true`; for
certificates use `certificates_report`.

## 422 from a tool

A value is outside the API's bounds. For example, `recent_events` accepts a
`limit` of 1 to 1000, and `search_devices` with no query accepts 1 to 1000 or
`0` for no cap.

## A tool times out

`ReportMateClient` sets a 30-second httpx timeout and does not retry. The
fleet-wide tools — `module_report` for any module, `application_usage`, and
`search_devices` with a query or no limit — pull every device's data in one request, so
they are the ones that hit it on a large fleet or a cold database. Retry once;
if it is consistent, the API side needs attention rather than the MCP server.

## The agent's context fills up, or it truncates the answer

Responses reach the model largely as the API sends them. `get_device` returns
every module for a device, and `module_report` returns every device unless
`limit` is set. Most other reports page at 100 rows, and
`search_management_logs` summarizes by default.

Steer the question narrower: `get_device_info` or `get_device_module` instead of
`get_device`, and filters or a `limit` on reports.

## `search_devices` returns too much, or the wrong things

The filter is a substring match against the whole device record converted to a
string:

```python
devices = [d for d in devices if q in str(d).lower()][offset:]
```

So a query matches any field, including ones you did not mean, and there is no
field-scoped or structured query syntax. With a query, the full device list is
fetched from the API before filtering, so a query does not reduce the API call,
only the result handed back.

## The Docker container exits immediately

The client must launch it with `-i` so stdin stays attached; a stdio server with
no stdin has nothing to read and ends. Do not pass `-t` — a TTY corrupts the
protocol stream. The working argument list is in [[Client Setup]].

## The tool list does not match this wiki

Check the version. `__version__` in `src/reportmate_mcp/__init__.py` is a
calendar stamp, `YYYY.MM.DD.HHMM` in UTC, and the server reports it to the
client. Note that an installed package's metadata version is PEP 440-normalized
(`2026.07.20.0057` becomes `2026.7.20.57`), so the literal in the source is the
form to compare against.
