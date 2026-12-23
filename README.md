# Oktofak CLI

Work with [Oktofak](https://oktofak.oktopusolutions.com) from the command line: invoices, payments, waybills and SAT downloads.

## Install

macOS and Linux:

```sh
curl -fsSL https://github.com/OktopusSolutions/oktofak-cli/releases/latest/download/install.sh | sh
```

Run it again to update. On Windows, use WSL or download `oktofak-windows-x64.tar.gz` from [Releases](https://github.com/OktopusSolutions/oktofak-cli/releases).

Every release includes `checksums.txt` with the SHA-256 of each file; the installer verifies it.

## Get started

```sh
oktofak login
oktofak status
oktofak --help
```

Documentation: https://oktofak.oktopusolutions.com/docs/api-v2#cli

This repository only hosts releases. © Oktopus Solutions. All rights reserved.
