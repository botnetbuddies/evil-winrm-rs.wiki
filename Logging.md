## Session transcripts

Add `--log` for an automatically named transcript, or choose a file with `--log-file`:

```sh
evil-winrm-rs -i windows.example.test -u user --log-file session.log
evil-winrm-rs --broker --session 1 --log-file session.log
```

Transcripts record submitted commands and their rendered output, including error and warning records. A chosen log file is opened in append mode. Command text is recorded verbatim. Terminal clear-screen events do not add escape sequences to the transcript.

Automatic logs are named `session-<UUID>.log` in the application's state directory:

| Platform | Default directory |
| --- | --- |
| Linux | `~/.local/state/evil-winrm-rs/`, or `$XDG_STATE_HOME/evil-winrm-rs/` |
| Windows | `%LOCALAPPDATA%\evil-winrm-rs\` |

CLI logging also works with `--command` and with CLI clients attached to the broker. It is per client: it does not record commands submitted by other attached clients or through MCP. There is currently no centralized broker/MCP transcript.

## History

Interactive command history is persistent and separated by host/user. It is stored in the same state directory using a name derived from that identity. History is separate from the optional transcript.

## Diagnostics

`--debug` enables client diagnostics on stderr. In detached daemon mode, process diagnostics go to a `.log` file beside the broker state file. These diagnostics are separate from PowerShell session transcripts.
