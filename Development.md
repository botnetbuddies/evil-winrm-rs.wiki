```sh
cargo fmt --all -- --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
CARGO_TARGET_DIR="$PWD/target" cargo test --manifest-path vendor/psrp-rs/Cargo.toml --lib --test end_to_end
```

The local integration suite needs `pwsh` and the .NET 8 SDK:

```sh
cargo test --test local_powershell -- --ignored
```

Windows integration tests are opt-in. Set `WINRM_HOST`, `WINRM_USER` and `WINRM_PASSWORD` in your environment, then run:

```sh
cargo test --test windows_lab -- --ignored --test-threads=1
cargo test --test windows_network -- --ignored --test-threads=1
```

Other authentication methods use `WINRM_AUTH`, with optional `WINRM_TLS`, `WINRM_CCACHE`, `WINRM_CERT_PEM` and `WINRM_KEY_PEM`. Tests have been exercised against Windows 11 and Server 2025 with Windows PowerShell 5.1 and PowerShell 7. Full codepage control is not implemented.
