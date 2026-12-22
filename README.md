# gopower-z

[![CI](https://github.com/ljagiello/gopower-z/actions/workflows/ci.yml/badge.svg)](https://github.com/ljagiello/gopower-z/actions/workflows/ci.yml)
[![CodeQL](https://github.com/ljagiello/gopower-z/actions/workflows/codeql.yml/badge.svg)](https://github.com/ljagiello/gopower-z/actions/workflows/codeql.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/ljagiello/gopower-z.svg)](https://pkg.go.dev/github.com/ljagiello/gopower-z)

`powerz` is a read-only command-line client and Go library for the
**ChargerLAB POWER-Z KM003C** USB-C power meter (USB `5fc9:0063`). It is
designed for people and AI agents alike. Piped output is JSON with units in
the field names, errors are structured with stable exit codes, and
`powerz schema` describes the whole interface.

[![The powerz dashboard: VBUS, IBUS and power with their range, energy and charge, CC and D+/D− lines, and a power sparkline](docs/images/watch.png)](https://powerz.jagiello.dev/#dashboard)

On a terminal, plain `powerz` opens this live dashboard
([see it running](https://powerz.jagiello.dev/#dashboard)).

```sh
# macOS
brew install libusb pkgconf
# Debian/Ubuntu
sudo apt install libusb-1.0-0-dev pkg-config

go install github.com/ljagiello/gopower-z/cmd/powerz@latest

# live dashboard (or one JSON reading when piped)
powerz

# min/mean/max, percentiles, time bins and level changes of V·A·W, Wh, mAh, USB-PD contract
powerz measure --duration 10s

# model, firmware, serial, settings
powerz info

# decoded USB Power Delivery traffic
powerz pd --duration 30s

# machine-readable reference for agents
powerz schema

# shell completion (bash, zsh, fish, powershell)
powerz completion zsh
```

Prebuilt binaries are attached to
[GitHub Releases](https://github.com/ljagiello/gopower-z/releases) for macOS
(arm64, x86_64; libusb is built in) and Linux (arm64, x86_64; glibc 2.28 or
newer, plus the libusb 1.0 runtime package, e.g. `libusb-1.0-0` on
Debian/Ubuntu or `libusbx` on RHEL 8/9). See `INSTALL.txt` in the archive.

powerz only ever sends a small whitelist of read requests. It cannot change
meter settings, trigger fast-charge protocols (so it cannot raise VBUS), or
touch firmware.

## Documentation

Documentation lives at **https://powerz.jagiello.dev**:

- [CLI reference and agent guide](https://powerz.jagiello.dev/cli)
- [KM003C USB protocol](https://powerz.jagiello.dev/protocol)
- [Hardware notes](https://powerz.jagiello.dev/hardware)
- [Official software reverse engineering](https://powerz.jagiello.dev/official-software-re)
- [Firmware analysis](https://powerz.jagiello.dev/firmware)

The pages are written as HTML in [`docs/`](docs/). [`site/`](site/) wraps them
in the site layout and builds the search index; Vercel deploys it on every push
to `main` that touches `docs/` or `site/`.

## License

[Apache License 2.0](LICENSE).

Created by [Lukasz Jagiello](https://lukasz.jagiello.org). Write-up:
[lukasz.jagiello.org/projects/gopower-z](https://lukasz.jagiello.org/projects/gopower-z).
