# Contributing to OpenDraft

Thank you for your interest in contributing to OpenDraft. Bug reports, documentation improvements, and focused pull requests are welcome.

## Development Setup

Requirements: Node.js 22.13+, npm, and `xz` available on `PATH`.

```bash
npm ci
npm run setup:engine:swift
npm run dev
```

Use `npm run setup:engine` instead of `setup:engine:swift` when working on the full local BusyTeX runtime.

## Local Checks

Run the quality pipeline before opening a pull request:

```bash
npm run quality
npm run test:e2e:ci
```

`npm run quality` checks TypeScript types, ESLint (`--max-warnings 0`), Prettier formatting, repository hygiene (`check_repository.py`), dependency audit, unit/integration coverage, and the production build.

To auto-format files with Prettier:

```bash
npm run format
```

## Guidelines

- Preserve OpenDraft's local-first boundary: do not add remote document storage, account gates, or telemetry.
- Keep UI state (`src/store`), domain contracts (`src/domain`), and persistence/compilation services (`src/services`) cleanly separated (see [Architecture](./docs/ARCHITECTURE.md)).
- Do not commit generated engine binaries, local secrets, or environment files.
- Keep pull requests focused on a single logical change with clear verification notes.

## Security

Please report security issues privately as described in [SECURITY.md](./SECURITY.md).
