```sh
printf '%s\n' "$WINRM_PASSWORD" | evil-winrm-rs \
  -i windows.example.test -u 'DOMAIN\user' --password-stdin \
  --command 'Get-Date' --json --exit-code

# Leave stdin available for a script by reading the password from a file.
evil-winrm-rs -i windows.example.test -u user \
  --password-file password.txt --command 'runps - -Name example' < script.ps1
```

`--json` writes one result object to stdout, including output streams, errors and status. Diagnostics and progress go to stderr. `--exit-code` returns the remote numeric exit code when available; otherwise commands use success/failure status. Both options require `--command`.

`runps` accepts local files, stdin (`-`) and HTTP(S) URLs. Scripts support UTF-8, BOM-marked UTF-16 and Latin-1. URL and stdin scripts are limited to 16 MiB.
