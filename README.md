# Holm for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/man15h/holm
- Image: `ghcr.io/man15h/holm:0.5.0`
- Container port: 3000
- The package mounts an offline-safe `config.yml` and requires a deployment-time `HOLM_SECRET_KEY`; no secret is committed.
- Real NAS evidence: `C:\Users\guan\Documents\TOS应用上架\publish\extra100-holm-runtime-20261203.json`
- ARM64 runtime evidence: `publish/extra100-holm-runtime-arm64-20261204-fixed4.json`
- ARM64 screenshot: `precheck-screenshots/extra100/holm/arm64/runtime-fixed4.png`
- The tested ARM fixture pre-created the bind-mounted data directory with uid 1000 ownership. This remains an install-time packaging prerequisite and is not yet an official-submission approval.
- Submission status: offline_only_not_submitted
- App IDs: `holm-extra-tnas`, `holm-extra-tnas-arm64`
- Package version: `1.0.1`
