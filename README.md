# GHOST TOOLEX — Public Tool Catalog

This repository is the **public, signed tool catalog** consumed by the GHOST TOOLEX Android app.

## Contents

- `manifest.json` — signed catalog index (ECDSA P-256 owner signature)
- `tools/` — formula tool definitions (JSON)
- `web_tools/` — self-contained, fully offline HTML mini-apps

## Security model

- This repository intentionally contains **no signing keys, no private owner configuration, and no application source code**.
- The app verifies `manifest.json` against the owner public key compiled into the app.
- Every downloaded tool package is verified against its SHA-256 digest from the signed manifest.
- Web tools are offline-first: they contain no telemetry and perform no background network calls.

## Updates

The catalog is maintained by the app owner. Only manifest updates signed by the owner key are accepted by the app.
