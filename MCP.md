```sh
evil-winrm-rs --mcp
```

The standalone endpoint is `http://127.0.0.1:8000/mcp`. Use `--mcp-host` and `--mcp-port` to change it. To share sessions with the CLI, connect to the broker's authenticated `/mcp` endpoint instead.

Specify `session_id` when more than one session is open. Transfer paths refer to the machine running the MCP server; uploads and downloads also accept `resume` and `compress`.

## Authentication

| Mode | Endpoint | Authentication |
| --- | --- | --- |
| Standalone `--mcp` | `http://127.0.0.1:8000/mcp` by default | No HTTP password or bearer-token authentication |
| Broker `--daemon` | `/mcp` on the address in `broker.json` | Generated bearer token required |

For broker mode, configure your MCP client with the state file's address and this header:

```http
Authorization: Bearer <broker-token>
```

`--daemon-state <path>` chooses the state file. On Linux the default is in `$XDG_STATE_HOME/evil-winrm-rs/`, or `~/.local/state/evil-winrm-rs/` when unset. On Windows it is under `%LOCALAPPDATA%\evil-winrm-rs\`. The token changes when the daemon restarts. There is no configurable MCP password/token flag.

The username and password supplied to `winrm_login` authenticate to the Windows host. They are separate from access to the MCP endpoint.

## Tools

| Tool | Arguments |
| --- | --- |
| `winrm_login` | `ip`, authentication settings, optional transport/startup settings; returns a session ID |
| `list_sessions` | No arguments |
| `winrm_execute` | `command`, optional `session_id` |
| `winrm_upload` | `local_path`, optional `remote_path`, `session_id`, `resume`, `compress` |
| `winrm_download` | `remote_path`, `local_path`, optional `session_id`, `resume`, `compress` |
| `winrm_logout` | Optional `session_id` |
| `winrm_socks_start` | Optional `session_id`, `bind`, `max_connections` |
| `winrm_socks_stop` | `listener_id` |
| `winrm_socks_list` | No arguments |

The server exposes each tool's full input schema during discovery. Login accepts `auth`, `encryption`, `proxy`, `ssl`, PEM or PFX identities, CA and TLS-name settings, ccache/keytab options, and session limits.

Commands from CLI and MCP clients share the selected broker runspace. Requests in one session are serialized; different sessions retain separate variables and working directories.

MCP commands currently have no centralized session transcript. See [Logging](Logging) for CLI transcripts and daemon diagnostics.
