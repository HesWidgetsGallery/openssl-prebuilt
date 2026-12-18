# HesWidgetsGallery / openssl-prebuilt

Cleanroom prebuilt binaries of official upstream **OpenSSL 3.5 LTS** releases for HesOrg C++ projects (including `HesSecurity`).

- **Zero private code** and **zero OpenSSL source files** are stored in this repository.
- Every release archive is compiled cleanly via GitHub Actions directly from the official upstream `openssl-<version>.tar.gz` tarball verified against its official SHA-256 checksum.
- Supported platforms:
  - `win-x64-msvc` (MSVC x64 shared `libcrypto` / `libssl`)
  - `macos-arm64` (Apple Silicon, relocatable `@rpath` dylibs)
  - `macos-x64` (Intel macOS, relocatable `@rpath` dylibs)
  - `linux-x64` (`x86_64` shared libraries)
  - `linux-arm64` (`aarch64` shared libraries)

## License

- Workflow and packaging scripts in this repository are licensed under the Apache License 2.0.
- Distributed OpenSSL binaries are built unmodified from official upstream OpenSSL releases under the [Apache License 2.0](https://github.com/openssl/openssl/blob/master/LICENSE.txt).
