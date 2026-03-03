# Raycast Extensions

This is the official open-source monorepo for [Raycast](https://raycast.com/) extensions, containing ~1900+ independent extensions, templates, migrations tooling, and developer documentation.

## Cursor Cloud specific instructions

### Architecture

- **No root-level `package.json`** — each extension under `extensions/` is a fully independent npm package. There is no workspace manager (no pnpm-workspace, lerna, nx, turbo).
- Key top-level directories beyond `extensions/`: `templates/` (CLI tool `create-raycast-extension`), `migrations/` (`@raycast/migration` codemods), `scripts/` (repo utilities/bots), `docs/` (API documentation), `examples/` (example extensions).

### Working on an extension

```bash
cd extensions/<extension-name>
npm install
npm run build   # Build via `ray build`
npm run lint    # Lint via `ray lint` (ESLint + Prettier + manifest validation)
```

- The `ray` CLI is provided by `@raycast/api` (installed as a dependency per-extension).
- `npm run dev` (`ray develop`) requires the Raycast macOS desktop app and **will not work on Linux**. On Cursor Cloud (Linux), use `npm run build` and `npm run lint` to validate changes.
- Some extensions have additional scripts (e.g., `fix-lint`). Check each extension's `package.json`.

### Templates CLI (`/templates`)

```bash
cd templates
npm install
npm run build      # Build with tsup
npm test           # Type-check with tsc
```

### Migrations tool (`/migrations`)

```bash
cd migrations
npm install
```

Usage: `npx @raycast/migration .` inside an extension directory to auto-migrate to newer `@raycast/api` versions.

### Important caveats

- **Raycast is macOS-only**: End-to-end testing of extensions (rendering in Raycast UI) is impossible on Linux. Lint, build, and type-checking are the primary validation tools available on Cursor Cloud.
- **No shared node_modules**: When modifying an extension, you must `npm install` in that specific extension's directory. There is no root install command.
- **CI runs on macOS**: The GitHub Actions build/publish workflow (`extensions_build_publish.yml`) runs on `macos-14` with the proprietary `ray` CLI and access tokens.
- **Swift extensions**: ~23 extensions include native Swift packages. These require Xcode and won't compile on Linux.
