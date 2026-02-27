# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

This is a tech blog / learning repository containing:
- `articles/` — Chinese-language technical blog posts (Markdown, not runnable)
- `sources/MultiPageWebpackDemos/` — The only runnable project: a Webpack 3 multi-page React demo

### Critical: Node.js version requirement

The demo project depends on `node-sass` 4.x, which requires **Node.js 10** (v10.24.1). The update script handles this via `nvm use 10`. Do not attempt to use Node 18+ — native module compilation will fail.

### Running the demo

All commands run from `sources/MultiPageWebpackDemos/`:

- `npm start` — starts webpack-dev-server on `localhost:8080` (pages at `/dist/index.html`, `/dist/cat.html`, `/dist/dog.html`)
- `npm run build:dev` — dev build with watch mode
- `npm run build:prod` — production build (renamed from `build:pros` in readme)

### Missing upstream dependencies

The webpack config uses `exports-loader`, `es6-promise`, and `whatwg-fetch` via `webpack.ProvidePlugin`, but these are not declared in `package.json`. The update script installs them as dev dependencies to avoid build errors with `webpack-dev-server`.

### No lint or test setup

This project has no ESLint, no automated tests (`npm test` just echoes an error message), and no CI. Verification is limited to successful webpack builds and visual inspection of served pages.
