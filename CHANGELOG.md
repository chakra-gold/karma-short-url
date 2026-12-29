# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2024-07-06]

### Added

- `/:key/:id` route, to read a short URL stored under a key other than the default `REDIS_KEY`.
- Redis user and password support (`REDIS_USER`, `REDIS_PASSWORD`), with the new variables in `env.example`.
- `scripts/backup.sh`, which saves an RDB snapshot of Redis into `./backups/`.

### Changed

- README rewritten with configuration, the REST routes and examples.

### Fixed

- Redis connection setup.

## [2024-07-04]

### Added

- First version: Express server with `GET /new?url=` to create a short ID (`short-unique-id`) stored in Redis,
  `GET /:id` to read it back as JSON, and `.env` configuration.
