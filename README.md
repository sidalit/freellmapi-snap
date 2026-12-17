<div align="center">

<img src="snap/gui/freellmapi.png" alt="FreeLLMAPI logo" width="128" />

# FreeLLMAPI

**A local OpenAI-compatible gateway for your AI providers**

[![freellmapi](https://snapcraft.io/freellmapi/badge.svg)](https://snapcraft.io/freellmapi)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi), a local gateway that routes requests across AI providers through a single API.

</div>

---

## Getting Started

<a href="https://snapcraft.io/freellmapi"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install freellmapi
```

The `freellmapi.server` service starts automatically. Open the [dashboard](http://127.0.0.1:3001) to finish setup, add providers and create an API key. Set your OpenAI-compatible client's base URL to `http://127.0.0.1:3001/v1`.

Run `freellmapi --help` for CLI commands or `freellmapi keys --help` for provider key management. The `keys` commands use a [dashboard session token](https://github.com/tashfeenahmed/freellmapi/tree/main/cli#provider-keys).

The database and its encryption key are stored under `/var/snap/freellmapi/common`. Back them up together.

## Configure

There are no `snap set` options.

## Limitations

- The dashboard and API listen on `127.0.0.1` for clients on the same machine.
- Use `--dry-run` to preview host agent settings and apply them manually. The snap cannot read your existing settings, so the preview shows a complete file under `~/snap/freellmapi/`. Merge its lines into your own file. Launch host agents directly. The CLI's `doctor` command has limited visibility into host settings.

## Build

```bash
git clone https://github.com/sidalit/freellmapi-snap.git
cd freellmapi-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/freellmapi-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/tashfeenahmed/freellmapi/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/freellmapi-snap/blob/main/LICENSE).
