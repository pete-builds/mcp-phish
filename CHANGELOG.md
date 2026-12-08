# Changelog

All notable changes to this project will be documented in this file. The
format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- **FastMCP 4.0.10 on MCP Python SDK 2.2.0** (from FastMCP 3.4.7 on SDK
  1.28.1). The tool surface, its wire annotations and the `/health` route are
  unchanged. Annotation reads in tests moved to the SDK v2 snake_case names,
  and any FastMCP deprecation warning now fails the suite.
- The image sets `FASTMCP_CHECK_FOR_UPDATES=off`, so the server no longer asks
  pypi.org for FastMCP's latest version on every start.
- The `health` tool's description no longer shows its Returns block or its
  "Idempotent. Example" paragraph to clients:
  FastMCP 4 parses a no-argument tool's docstring the way it already parsed tools
  with arguments. Release parity declared the difference against 0.2.2 (#123).

### Fixed

- **Abandoned MCP sessions were never reaped.** Measured on the live session
  manager: `session_idle_timeout` was None on `main` (the `mcp==1.28.1` pin
  predates the SDK's 1800 second default) and stays None under FastMCP 4,
  which passes its own setting, default None, to the SDK. `main()` now sets
  1800 seconds unless `FASTMCP_HTTP_SESSION_IDLE_TIMEOUT` is set, in which case
  the operator's value wins.

### Added

- `tests/test_lan_host.py` boots the real entrypoint and requires an MCP
  `initialize` sent with a LAN `Host` header to be answered, with a control
  that requires the loopback-guarded build of the same server to answer 421.
  It also reads the idle timeout off the live session manager (1800 by
  default, an operator value left alone) and proves a 1 second override reaps
  a real session on a running server while the default keeps it.

## [0.2.2] - 2026-09-09

### Fixed

- **Date-keyed vault reads never read the vault.** `get_show`, `get_reviews`
  and `get_audio` passed the date as a plain string into a `$1::date`
  parameter; asyncpg raises `DataError` before Postgres sees the query, and
  every caller swallowed it and fell back to the live API with a traceback in
  the log on each call. Dates are now coerced to `datetime.date` before every
  date-typed parameter, and the fake-pool tests assert the parameter type.
- **Postgres DSN was not URL-encoded.** A password containing `@`, `/`, `:`,
  `#` or `?` split the DSN in the wrong place and pointed the pool at a host
  that does not exist, after which the vault silently disappeared. User and
  password are percent-encoded now.
- **`health()` reported both upstreams as `reachable: true` unconditionally.**
  Each client records the outcome of its most recent call; `reachable` is
  false when the latest call failed, and the new `last_error` field carries
  the message.
- **The response cache never evicted anything.** Expired rows were filtered
  on read and left on disk forever. `init()` now sweeps once and `put()`
  sweeps every 100 writes; `evict_expired()` is public for callers that want
  it sooner.

## [0.2.1] - 2026-08-16

### Fixed

- **Restored the Python 3.13 base image.** A Dependabot digest bump had carried
  the Dockerfile `FROM` tag from `python:3.13-slim` to `python:3.14-slim`, and
  the deployed container was running Python 3.14.7. Every other version surface
  in this repo targets 3.13: `requires-python`, the ruff and mypy targets, the
  CI matrix, and `requirements*.lock` (compiled with `--python-version 3.13`).
  The runtime was therefore one no lockfile or check had ever exercised. Both
  build stages are back on `python:3.13-slim`, pinned to a current digest.

### Added

- **CI asserts the image's Python minor version.** The `build-image` job now
  runs the built image's own interpreter and fails if it is not 3.13. Nothing
  previously executed the image's Python (every job uses `setup-python`), which
  is why the version drift stayed green through CI for its entire life.

### Added (batch validation + community aliases)

- **`validate_song_slugs(slugs)` tool.** Partitions a list of up to 50
  candidate slugs into `valid` and `unknown`. Single SELECT against the
  vault when enabled; falls back to per-slug `get_song` lookups against the
  live phish.net API when not. Designed for downstream form-validation
  flows (e.g. phish-game's date-pick screen).
- **`SlugValidation` model.** New frozen Pydantic shape:
  `{valid: list[str], unknown: list[str]}`. Existing models remain
  byte-identical.
- **`VaultReader.validate_slugs(slugs)`.** Single round-trip set lookup
  against `songs.slug` via `slug = ANY($1::text[])`.

### Changed

- **`search_songs` is now alias-aware.** The vault SQL LEFT JOINs the new
  community-curated `song_aliases_local` table (seeded by phish-vault
  migration 003). Fans typing "yem", "rnr", "dwd" find the canonical
  song. The live (non-vault) path is unchanged.

### Added (Phase 3 — Vault read path)

- **Vault-backed read path.** When `VAULT_ENABLED=true`, all read tools
  serve answers from the phish-vault Postgres database instead of the live
  phish.net / phish.in APIs. Hot-window shows (newer than
  `VAULT_HOT_WINDOW_HOURS`, default 24h) always read live so very recent
  shows do not lag the daily ETL.
- **Two new vault-only analytical tools:**
  - `venue_history(venue_slug, limit)` — every show at a venue, newest first.
  - `songs_by_gap(limit)` — songs ordered by current gap (shows since last
    play), descending. Most-overdue songs at the top.
- **VaultReader** (`src/mcp_phish/vault.py`) — async read facade over
  Postgres via `asyncpg`. Pool created lazily on first vault read so the
  server boots without blocking on the database.
- **Health degrades on stale ETL.** `health()` now reports `vault.enabled`,
  `vault.last_etl_run`, `vault.staleness_hours`, and `vault.stale`. When the
  last ETL run is older than `VAULT_MAX_STALE_HOURS` (default 36h),
  `status` flips to `"degraded"` and `vault.stale=true`.
- **Vault failures fall back to live.** Any exception in the vault path is
  logged and the live API path is used, so the MCP stays available if the
  database is down.
- **New env vars** (all default to disabled, so behavior is unchanged for
  anyone running without vault): `VAULT_ENABLED`, `VAULT_HOT_WINDOW_HOURS`,
  `VAULT_MAX_STALE_HOURS`, `PG_HOST`, `PG_PORT`, `PG_DB`, `PG_USER`,
  `PG_PASSWORD`. See `.env.example`.
- **Compose joins the `phish-vault_default` external network** so
  `mcp-phish` can resolve the `postgres` container by name. No-op when
  vault is disabled.

### Changed

- `Health` model gained a required `vault: VaultHealth` field. Existing
  shapes (`Show`, `Song`, `Track`, etc.) are byte-identical to Phase 1.
- `build_server()` accepts new keyword-only args `vault_reader` and
  `vault_pool` (both `None` by default). Backward-compatible.
- `asyncpg>=0.29` added as a runtime dependency. Regenerate
  `requirements.lock` on nix1 with
  `uv pip compile requirements.in -o requirements.lock --generate-hashes
  --python-version 3.13 --python-platform linux` before deploy.

### Added (Phase 1 — initial release)

- Initial 12-tool surface across phish.net v5 and phish.in v2:
  - `search_shows`, `get_show`, `recent_shows`
  - `search_songs`, `get_song`, `song_history`, `jam_chart`
  - `get_reviews`
  - `get_audio`, `get_track`, `search_audio_tracks`
  - `health`
- Frozen Pydantic public-contract models (`ShowSummary`, `Show`,
  `SetlistEntry`, `Song`, `Performance`, `NotableJam`, `Review`, `Track`,
  `ShowAudio`, `Venue`, `Health`).
- Opaque KV cache in `aiosqlite` keyed by `(endpoint, params_hash)`, single
  24h TTL by default.
- Per-instance token-bucket throttle for both upstreams, configurable via
  `THROTTLE_PHISHNET_RPS` and `THROTTLE_PHISHIN_RPS`. State exposed in
  `health()`.
- Stub mode (default) returns realistic data without network or API key.
- Streamable HTTP transport on port 3705.
- Standard error contract (`{error, code, details}`) on every tool failure.
- Hardened Dockerfile (UID 1000, read-only rootfs, no-new-privileges,
  hash-locked deps), docker-compose with cache volume, CI gates (ruff +
  mypy strict + pytest 80% min + Trivy fs+image), Dependabot.
