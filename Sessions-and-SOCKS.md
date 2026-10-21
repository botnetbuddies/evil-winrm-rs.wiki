## Session broker

The broker keeps runspaces alive after a CLI exits. Reattach later, or use the same session from an MCP client:

```sh
evil-winrm-rs --daemon --detach
evil-winrm-rs --broker -i windows.example.test -u 'DOMAIN\user'

# Use the session ID printed when you connected.
evil-winrm-rs --broker --list-sessions
evil-winrm-rs --broker --session 1
evil-winrm-rs --broker --session 1 --command 'Get-Date' --json
evil-winrm-rs --broker --session 1 --disconnect
evil-winrm-rs --broker --shutdown-daemon
```

Use `--daemon` without `--detach` to run in the foreground. `--daemon-state <path>` chooses the discovery file, which holds the loopback address and a random bearer token. The broker's `/mcp` endpoint uses that token in an `Authorization: Bearer …` header. Sessions are kept in memory and end when the daemon stops.

## SOCKS5 forwarding

Start a local listener through an existing broker session:

```sh
evil-winrm-rs --broker --session 1 --socks 127.0.0.1:1080
```

Or run it directly:

```sh
evil-winrm-rs -i windows.example.test -u user --socks 127.0.0.1:1080
```

SOCKS supports TCP CONNECT with IPv4, IPv6 and DNS names resolved on Windows. Listeners bind to loopback. Each connection gets its own runspace, up to `--socks-max-connections` (default 4), subject to server quotas. UDP and BIND are unsupported. Forwarding uses PowerShell polling, so performance depends on WinRM latency.

A CLI attached to the broker leaves its runspace open when you exit. `--disconnect` closes the selected runspace. SOCKS listeners belong to their parent session: disconnecting it closes its listeners and active forwarded connections. A listener can also be stopped with MCP's `winrm_socks_stop`; direct foreground SOCKS mode stops with Ctrl+C.

The SOCKS listener uses no-authentication negotiation and is restricted to loopback addresses. Use `--socks-max-connections` when starting it to change the connection cap.

See [MCP](MCP) for the broker's bearer-token authentication and [Logging](Logging) for transcripts.
