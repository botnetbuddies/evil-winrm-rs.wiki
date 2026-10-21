The `upload` and `download` helpers accept files and directories. Downloads also accept remote wildcards.

```powershell
upload './report.txt' 'C:\Temp\report.txt'
download 'C:\Temp\*.txt' './reports'
```

Transfers verify the checksum before replacing an existing destination. Add `--resume` to keep and verify partial files, or `--compress` for per-chunk GZIP:

```powershell
upload --resume --compress './large file.bin' 'C:\Temp\large file.bin'
download --resume --compress 'C:\Temp\large file.bin' './copy.bin'
```

Both flags can also be set globally. Resume rejects a partial file whose existing content does not match the source. Ordinary cancelled transfers attempt to remove their staging file; resumable transfers keep it for the next attempt.

A relative local path is resolved on the client machine. Remote paths use the current PowerShell directory. Quote paths containing spaces or apostrophes.

The same engine is used by MCP's `winrm_upload` and `winrm_download` tools. In MCP, local paths are on the machine hosting the MCP server. Transfer tools require a full-language PowerShell endpoint.
