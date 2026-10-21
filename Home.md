evil-winrm-rs is an interactive WinRM shell for Linux and Windows, written in Rust. It keeps a persistent PowerShell runspace and includes file transfers, script loading, completion and multiline editing.

## Start here

```sh
evil-winrm-rs -i windows.example.test -u 'DOMAIN\user'
```

Omit the password for a hidden prompt. Inside the shell, `menu` lists helpers. `evil-winrm-rs --help` lists command-line options.

## Guides

- [Build and install](Build-and-install): native dependencies, Windows builds, optional features and Docker.
- [Connections and authentication](Connections-and-authentication): NTLM, Kerberos, CredSSP, certificates, proxies, TLS and connection limits.
- [Interactive shell](Interactive-shell): helpers, completion, multiline input and cancellation.
- [File transfers](File-transfers): upload/download, directories, wildcards, resume and compression.
- [Automation](Automation): command execution, script inputs, JSON and exit status.
- [Sessions and SOCKS](Sessions-and-SOCKS): reusable broker sessions and TCP forwarding through Windows.
- [MCP](MCP): endpoints, authentication and tool schemas.
- [Logging](Logging): transcripts, history and diagnostics.
- [Development](Development): local and Windows integration tests.
