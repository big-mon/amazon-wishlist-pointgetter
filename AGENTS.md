# Repository guidance

This repository builds Devola, a Manifest V3 Chrome extension for Amazon.co.jp wishlists.

## Repository layout

- `src/`: TypeScript extension source (`src/package.json` sets `"type": "module"`). `src/index.ts` is the content-script entry point, `src/wishlist.ts` owns wishlist DOM integration, and `src/util.ts` owns product-page fetching and point parsing.
- `public/`: Static extension assets copied verbatim into `dist/` (`manifest.json`, `_locales/{en,ja}/messages.json`, `images/icon{16,48,128}.png`).
- `scripts/`: CommonJS Node scripts for building (`build-production.js`), packaging (`package-extension.js`), version syncing (`sync-version.js`), and Chrome Web Store upload (`upload-chrome-web-store.js`).
- `tests/`: CommonJS regression test suites (`util.test.js`, `wishlist.test.js`, `build.test.js`, `package-extension.test.js`).
- `.github/workflows/`: CI (`ci.yml`) and Chrome Web Store deployment (`deploy.yml`).
- `.husky/pre-commit`: Runs `scripts/sync-version.js` and stages `public/manifest.json` when its version changes.

## Architecture invariants

- Keep the extension limited to the Amazon.co.jp URLs declared in `public/manifest.json`.
- Treat selectors and DOM behavior in `src/` and `tests/` as canonical; do not copy selector lists into documentation.
- Root `package.json` is CommonJS (`scripts/*.js`, `tests/*.js`), while `src/` is ESM via `src/package.json`. Keep relative imports inside `src/` using explicit `.ts` extensions and erasable syntax per `tsconfig.json` so Node's native type stripping can load `src/*.ts` directly in tests.
- `package.json` is the package version source. Run `pnpm sync-version` when changing it so `public/manifest.json` stays aligned.
- Keep `devDependencies.esbuild` in `package.json` and `allowBuilds` in `pnpm-workspace.yaml` pinned to the exact same version.
- Do not commit generated `dist/` or `extension.zip` artifacts.

## Toolchain and completion gates

- Use the Node.js and pnpm versions pinned across `package.json` (`engines.node`, `packageManager`), `pnpm-lock.yaml`, `.node-version`, `mise.toml`, `.devcontainer/devcontainer.json`, and `.github/workflows/`; install with `pnpm install --frozen-lockfile` when the lockfile must not change.
- Tests run TypeScript through Node's native type stripping; esbuild bundles the browser script into a single Manifest V3 content script and Node copies `public/` into `dist/`. Retain a separate `pnpm type-check` gate.
- `pnpm build` removes all previous `dist/` contents before a production build (no source maps). `pnpm dev` / `pnpm watch` produce development builds with inline source maps. `pnpm zip` performs a clean production build and replaces `extension.zip`; do not package an existing `dist/` incrementally.
- Before completing a change, run `pnpm check` (runs `pnpm test`, `pnpm type-check`, and `pnpm build`).
- CI (`.github/workflows/ci.yml`) runs `pnpm test`, `pnpm type-check`, `pnpm audit --audit-level high`, and `pnpm build` on pull requests and pushes to `main`. For dependency or release maintenance, also run `pnpm audit --audit-level high` and `pnpm zip` as relevant.
- If a change affects content-script behavior, selectors, the manifest, permissions, or packaged output, load `dist/` as an unpacked extension in Chrome and verify the affected Amazon.co.jp wishlist flow manually. Record anything not manually verified.

## Sources of truth

- Commands and dependency policy: `package.json`, `pnpm-lock.yaml`, and `pnpm-workspace.yaml`
- Extension scope, permissions, and packaged entry point: `public/manifest.json`
- Runtime behavior and selectors: `src/` plus `tests/`
- CI and publishing conditions: `.github/workflows/`
- Chrome Web Store environment contract: `.env.example` and `scripts/upload-chrome-web-store.js`
- Human setup and release instructions: `README.md` and `DEPLOYMENT.md`
- User-facing data handling: `PRIVACY_POLICY.md`, checked against `src/` and `public/manifest.json`
