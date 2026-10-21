```sh
# Omit the password to get a hidden prompt.
evil-winrm-rs -i windows.example.test -u 'DOMAIN\user'

# HTTPS or an existing SOCKS proxy.
evil-winrm-rs -i windows.example.test -u user --ssl
evil-winrm-rs -i windows.example.test -u user --proxy socks5h://127.0.0.1:1080

# Kerberos with a ticket file or keytab.
evil-winrm-rs -i windows.example.test -r EXAMPLE.TEST -K ticket.kirbi
evil-winrm-rs -i windows.example.test -u user@EXAMPLE.TEST --keytab client.keytab

# Client certificate authentication.
evil-winrm-rs -i windows.example.test --cert-pem client.pem --priv-key-pem client.key
evil-winrm-rs -i windows.example.test --pfx client.pfx --pfx-password-file pfx-password.txt
```

HTTP defaults to port 5985; HTTPS to 5986. Use `--port` and `--uri` for custom listeners, or `-c <name>` for a named PowerShell endpoint, including JEA.

Like the upstream clients, TLS accepts self-signed server certificates by default. Use `--verify-tls` to verify the server, or `--ca-cert ca.pem` to add your CA and enable verification. `--tls-server-name` overrides the TLS name while keeping the same network destination. Kerberos has a separate `--spn-hostname` override.

Useful connection options:

| Option | Purpose |
| --- | --- |
| `--auth ntlm\|kerberos\|certificate\|credssp\|basic\|negotiate` | Choose authentication; `negotiate` tries Kerberos, then NTLM |
| `--credssp` | Select CredSSP and HTTPS |
| `-H <NT hash>` | Authenticate with an NT hash |
| `--encryption auto\|always\|never` | Control NTLM/Kerberos message sealing independently of HTTPS |
| `--proxy <URL>` | Route WinRM through HTTP, HTTPS, SOCKS5 or SOCKS5h |
| `--password-stdin` / `--password-file <path>` | Read a password without putting it in process arguments |
| `--cd <directory>` / `--env KEY=VALUE` | Set the initial remote directory and environment |
| `--connect-timeout`, `--operation-timeout`, `--idle-timeout` | Configure connection, receive-poll and idle timeouts in seconds |
| `--retries <count>` | Retry transient HTTP failures; defaults to zero |
| `--max-envelope <bytes>` / `--max-output <bytes>` | Set SOAP envelope and per-request PSRP output limits |

`--operation-timeout` controls a receive poll, not the total command duration. Retries can repeat an operation if a response was lost after the server executed it. The output limit defaults to 64 MiB of serialized PSRP data; exceeding it closes the runspace. Set it to `0` to disable the limit.

Run `evil-winrm-rs --help` for the full option list.
