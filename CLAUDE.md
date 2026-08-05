# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start with nodemon (watches `src/`, auto-restarts on changes) |
| `pnpm dev:unwatch` | Run `src/index.ts` once with tsx (no watching) |
| `pnpm build` | Bundle with esbuild via `config/esbuild.config.mts` → `dist/` |
| `pnpm start` | Run the built output `dist/index.js` |
| `pnpm lint` | ESLint + `tsc --noEmit` type-check |
| `pnpm format` | Format all files with Prettier |

There is no test script yet.

## Architecture

This is a **Node.js + TypeScript backend scaffold** (`nodejs-falsework`). The `src/` directory is intentionally bare — add your application code there.

- **Runtime**: Node.js ≥ 22.13.0, pnpm ≥ 9.15.0 (enforced in `engines`).
- **TypeScript 6**: `target: ES2022`, `module: Node16` / `moduleResolution: Node16`, strict mode on.
- **Config loading**: `jiti` loads TypeScript config files (esbuild, ESLint, Prettier) at runtime — configs use `.mts` / `.ts` extensions and are written in ESM.
- **Build**: esbuild bundles `src/index.ts` → `dist/index.js` as **CommonJS (CJS)** with minification. `dotenv` is marked as `external` so it resolves from `node_modules` at runtime rather than being inlined.
- **Environment**: `dotenv` is a production dependency. Import it via `import 'dotenv/config'` at the entry point to load `.env`.

## Code Quality

- **ESLint**: Flat config (`eslint.config.ts`) using `typescript-eslint` recommended rules. `no-explicit-any` and `no-unused-expressions` are turned off; `no-unused-vars` is a warning (ignores `_`-prefixed names).
- **Prettier**: Single quotes, tab indentation (width 4), trailing commas everywhere, print width 150, LF line endings.
- **Git hooks** (via `simple-git-hooks`): `pre-commit` runs lint + format; `pre-push` runs format.
- **ts-node**: Used by nodemon with `transpileOnly: true` (skips type-checking for speed).
