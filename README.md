# craft-ai-integrations-blood

Pure Blood 0.0.24 port of `storytold/craft-ai-integrations` with first-class provider support for:

- **OpenPaths** (`https://openpaths.io`): `POST /v1/images/generations`, `POST /v1/videos/generations?async=true`, `GET /v1/videos/generations/{id}`
- **ManifoldGen** (`https://manifoldgen.com`): `POST /api/service` (`image`, `smart-resize`, `video`, `h3_video`, `lofi_loop`, `orbit_video`, `music`, `sfx`) + `GET /api/video-jobs/{id}` / `GET /api/audio-jobs/{id}`
- **Netwrck** (`https://netwrck.com`): standalone `POST /api/ra1`, `POST /api/ltx-text-to-video`, `POST /api/music-generator` (+ optional project-scoped `/api/visualnovel/tools/*`)

## Design

- Zero FFI, zero ambient network privileges (`caps: []`).
- Host apps wire Blood's native `http` package to `AiHttp`; tests use a deterministic mock layer.
- Explicit `ConsentLedger` gates all cloud requests before any bytes leave the machine.
- Dual-licensed MIT OR Apache-2.0.
