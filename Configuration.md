# Configuration

All configuration is environment variables. The URL and credential are read once
in `src/reportmate_mcp/config.py` when the first tool call constructs the API
client. There is no config file and no command-line flags.

## Variables

| Variable | Required | Default | What it does |
|---|---|---|---|
| `REPORTMATE_API_URL` | yes | none | Base URL of your ReportMate API. A trailing slash is stripped. |
| `REPORTMATE_API_KEY` | one of the three | none | Scoped API key. Sent as the `X-API-Key` header. |
| `REPORTMATE_TOKEN` | one of the three | none | OIDC bearer token. Sent as `Authorization: Bearer`. |
| `REPORTMATE_PASSPHRASE` | one of the three | none | Shared client passphrase. Sent as the `X-Client-Passphrase` header. |
| `REPORTMATE_MCP_ADMIN` | no | unset | `1`, `true` or `yes` registers the admin tools. Read at startup. |

`REPORTMATE_API_URL` must be set or client construction raises
`REPORTMATE_API_URL not set`. At least one of the three credentials must be set
or it raises `no credential`.

## Credential precedence

The API key wins over the token, and the token over the passphrase.
`Config.auth_header()` sends only that one header.

Prefer a key: it is revocable and scope-limited. A read-scoped key covers every
default tool except `application_usage_for_day`, which needs `usage_aggregate`;
the admin tools need admin scope. A token gets the scopes the API maps from its
roles, and the API must have OIDC sign-in enabled. The passphrase is shared
fleet-wide and has a fixed scope set that excludes admin.

## Setting them

For a shell session:

```
export REPORTMATE_API_URL=https://reportmate.example.com
export REPORTMATE_API_KEY=rm_yourclient_yoursecret
```

MCP clients normally launch the server themselves, so the variables go in the
client's server definition rather than your shell. See [[Client Setup]].

## Fixed behaviour, not configurable

These are hard-coded in `client.py` and would need a code change:

| Setting | Value |
|---|---|
| HTTP timeout | 30 seconds |
| `Accept` header | `application/json` |
| `User-Agent` | `reportmate-mcp/<version>` |
| Transport | stdio (`mcp.run()` with no arguments) |

The version stamp is a calendar version, `YYYY.MM.DD.HHMM` in UTC, defined as a
string literal in `src/reportmate_mcp/__init__.py`. Read it from there, not from
`importlib.metadata` — packaging normalizes away the zero padding.
