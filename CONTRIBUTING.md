# Contributing

Contributions to the CMF Watch Python Client are welcome. Please search existing issues first, and discuss larger changes before implementing them.

## Development setup

Requires Python 3.9 or newer.

```bash
python -m venv .venv
```

Activate the environment and install the project with its development dependencies:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.\.venv\Scripts\Activate.ps1

python -m pip install -e ".[dev]"
python -m pytest
```

## Pull requests

- Keep changes focused and explain behavior changes.
- Add or update tests using sanitized synthetic fixtures.
- Update relevant protocol or usage documentation.
- Run `python -m pytest` and report any checks you could not run.

## Privacy

- Do not publish real health, biometric, GPS/location, or personal telemetry data.
- Never publish watch MAC addresses, pairing keys, tokens, or other credentials.
- Do not upload proprietary app binaries or raw private packet captures.
- Redact personal information from logs and screenshots.
- Report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md).
