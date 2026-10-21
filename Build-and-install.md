## Build from source

Requires Rust 1.98 or newer and a C compiler. The default features use native Kerberos/GSSAPI and OpenSSL libraries.

### Fedora

```sh
sudo dnf install gcc krb5-devel openssl-devel clang-devel pkgconf-pkg-config
cargo build --release --locked
```

### Debian / Ubuntu

```sh
sudo apt install build-essential libkrb5-dev libssl-dev pkg-config libclang-dev
cargo build --release --locked
```

Package names differ by distribution. Fedora's [clang-devel package](https://packages.fedoraproject.org/pkgs/llvm/clang-devel/) provides the libclang development library used by bindgen.

The executable is `target/release/evil-winrm-rs` (`evil-winrm-rs.exe` on Windows). Examples below assume it is on your `PATH`.

### Optional features

Kerberos, MCP, CredSSP and PKCS#12 support are enabled by default. CredSSP and PKCS#12 require OpenSSL; Linux Kerberos also needs GSSAPI. To omit the OpenSSL dependency:

```sh
cargo build --release --locked --no-default-features --features kerberos,mcp
```

### Windows

Windows uses SSPI for Kerberos passwords and the current logon identity. Explicit ccache/kirbi files and keytabs use a separate Kerberos context.

For a native MSVC build, install Visual Studio C++ build tools and the full x64 OpenSSL development package described in the [rust-openssl installation guide](https://github.com/rust-openssl/rust-openssl#windows). Point Cargo at its headers and MSVC libraries. Adjust the installation path below to match your machine:

```powershell
$env:OPENSSL_DIR = 'C:\Program Files\OpenSSL-Win64'
$env:OPENSSL_LIB_DIR = Join-Path $env:OPENSSL_DIR 'lib\VC\x64\MD'
$env:OPENSSL_STATIC = '0'
$env:PATH = "$(Join-Path $env:OPENSSL_DIR 'bin');$env:PATH"
cargo build --release --locked
```

This build uses OpenSSL DLLs from that `bin` directory, which must remain on `PATH` when running the executable. GitHub's Windows CI uses its preinstalled OpenSSL at `C:\Program Files\OpenSSL` with the same library layout.

Cross-compiling the default build for Windows GNU requires target-compatible OpenSSL:

```sh
X86_64_PC_WINDOWS_GNU_OPENSSL_DIR=/path/to/mingw64 \
X86_64_PC_WINDOWS_GNU_OPENSSL_STATIC=1 \
cargo build --release --locked --target x86_64-pc-windows-gnu
```

## Docker

```sh
docker build -t evil-winrm-rs .
docker run --rm -it -v "$PWD:/data" evil-winrm-rs -i windows.example.test -u user
```
