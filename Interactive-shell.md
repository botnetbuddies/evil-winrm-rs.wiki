| Command | What it does |
| --- | --- |
| `upload <local> [remote]` | Upload a file or directory |
| `download <remote> [local]` | Download a file, directory or wildcard match |
| `loadps <script>` | Load local PowerShell functions into the session |
| `runps <file\|-\|URL> [args...]` | Run a script with positional or named arguments |
| `loaddll <assembly.dll>` | Import cmdlets from a managed assembly |
| `runexe <assembly.exe> [args...]` | Run a managed assembly's entry point; also available as `Invoke-Binary` |
| `services` | List services and their executable paths |
| `menu` | Show helper usage and functions loaded during the session |
| `clear` / `cls` | Clear the terminal |
| `exit` / `quit` / Ctrl+D | Leave the shell |

The upstream `Dll-Loader`, `Donut-Loader`, `Bypass-4MSI` and `Patch-ETW` helpers are also included. `menu` lists them. Script-based helpers are unavailable in JEA sessions.

Quote paths containing spaces. Tab completes commands and paths, including `.\` paths; a second Tab lists alternatives. Backticks, trailing pipes and unfinished quotes or blocks continue onto the next line. Multiline pastes stay together. Ctrl+C cancels the current input, command or transfer and keeps the session open.

Use `--scripts <directory>` and `--executables <directory>` for local search paths, `--log` or `--log-file` for a transcript, and `--no-colors` or `NO_COLOR` to disable colors.

For transfer options, see [File transfers](File-transfers). For transcripts and history, see [Logging](Logging).
