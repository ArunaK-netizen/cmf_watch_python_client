# CMF Watch Python Client

An independent Python library and command-line client for communicating with CMF by Nothing smartwatches over Bluetooth LE. This project is separate from the [native Android companion app](https://github.com/ArunaK-netizen/cmf_watch_client).

## Features

- BLE scanning, pairing, session authentication, and watch communication using Bleak.
- Protocol framing, cryptography, and telemetry decoders for supported watch data.
- Python API, command-line tools, and JSON telemetry export.
- Experiment recording utilities for research workflows.

Watch model, firmware, operating-system, and Bluetooth adapter compatibility may vary. Protocol support is not guaranteed for every watch or feature.

## Requirements

- Python 3.9+
- Bluetooth Low Energy adapter supported by Bleak
- A compatible CMF/Nothing watch

## Install

```bash
python -m pip install .
cmf-watch-client --help
```

For development:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## CLI quickstart

```bash
cmf-watch-client scan
cmf-watch-client pair
cmf-watch-client sync --out health_sync_latest.json
```

Pairing and synchronization require a nearby compatible watch. Keep exported health data and credentials private.

## Python API

```python
import asyncio
from cmf_watch_client import CmfWatchClient, JSONStorageExporter

async def main():
    client = CmfWatchClient("WATCH_BLE_ADDRESS")
    await client.connect()
    await client.authenticate_session()
    telemetry = await client.sync_health_data(timeout=20.0)
    JSONStorageExporter("health_export.json").export(telemetry, {})
    await client.disconnect()

asyncio.run(main())
```

The watch address shown here is a placeholder. Never commit real device addresses, pairing keys, credentials, personal health data, or location data.

## Repository layout

- `cmf_watch_client/` — current Python package.
- `cmf_client/` — backwards-compatible import namespace.
- `tests/` — tests and sanitized fixtures.
- `examples/` — example scripts and synthetic data.
- `docs/` — protocol and reverse-engineering references.

## Privacy and security

Telemetry and credentials are sensitive. Use synthetic data in tests and public reports. See [SECURITY.md](SECURITY.md) for private vulnerability reporting and [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

## License

MIT. See [LICENSE](LICENSE).
