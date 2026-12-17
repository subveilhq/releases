# Subveil releases

Prebuilt binaries for the [Subveil](https://subveil.dev) CLI.

Subveil makes smaller, masked copies of PostgreSQL, MySQL and MariaDB databases. It runs inside your network or CI, so raw data never leaves your infrastructure.

- **Documentation:** [Subveil CLI documentation](https://subveil.dev/docs)
- **Database guides:** [PostgreSQL](https://subveil.dev/postgresql) · [MySQL](https://subveil.dev/mysql) · [MariaDB](https://subveil.dev/mariadb)
- **What changed in each version:** [versions/](versions/)

This repository only hosts release binaries and notes. The source is private.

## Install

### Homebrew (macOS and Linux)

```sh
brew install subveilhq/tap/subveil
```

Upgrade later with `brew update && brew upgrade subveil`. Homebrew tracks the published stable formula. Check `subveil version` after installing or upgrading.

### Manual download

1. Download the archive for your OS and architecture, and `checksums.txt`, from the [Releases](../../releases) page.
2. Verify it:

   ```sh
   shasum -a 256 -c checksums.txt --ignore-missing
   ```

3. Extract it and put `subveil` on your `PATH`, then check it:

   ```sh
   tar -xzf subveil_<version>_darwin_arm64.tar.gz subveil
   sudo mv subveil /usr/local/bin/
   subveil version
   ```

On Windows, extract the `.zip` and add `subveil.exe` to your `PATH`. On macOS, run `xattr -d com.apple.quarantine subveil` once if the download is blocked.

### CI (Linux)

```sh
curl -fsSL https://subveil.dev/install.sh | sh -s -- --version <version>
```

Add `--pg-client <major>` on Debian or Ubuntu to also install the matching PostgreSQL client tools, which PostgreSQL schema creation needs. With v0.4.0, pulling to an empty target creates its schema automatically. Use the version listed on the release page. An explicit version pin requires that version’s published archive and checksums.

## Supported databases

- [PostgreSQL 14+ data masking and subsetting](https://subveil.dev/postgresql)
- [MySQL 8.0+ data masking and subsetting](https://subveil.dev/mysql)
- [MariaDB 10.6+ data masking and subsetting](https://subveil.dev/mariadb) (using `engine: mysql`)

The versions each release was tested on are listed in its notes under [versions/](versions/) and in the [CLI documentation](https://subveil.dev/docs).

## Help

Questions and bug reports: https://subveil.dev/feedback
