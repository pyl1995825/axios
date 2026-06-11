# AGENTS.md

## Cursor Cloud specific instructions

This repository is the **axios** library (promise-based HTTP client for browser and Node.js). It is a published npm package, not a deployable app. There are no databases, no Docker, and no external services. The `examples/` and `sandbox/` directories are local dev harnesses for the one library.

Dependencies are installed via `npm install` (handled by the startup update script). There is no committed lockfile (`package-lock.json` is gitignored).

### Build / lint / test / run

All tasks run through Grunt (see `Gruntfile.js`) and npm scripts (see `package.json`):

- Lint: `npx grunt eslint`
- Node unit tests (mocha, includes in-process HTTP/HTTPS adapter test servers): `npx grunt mochaTest`
- Build UMD bundles into `dist/`: `npm run build` (`NODE_ENV=production grunt build`)
- Sandbox dev server (manual harness with an `/api` echo endpoint, serves `sandbox/client.html`): `npm start` (hard-coded port `3000`)
- Examples server: `npm run examples` (port 3000)

### Non-obvious caveats

- **Browser (Karma) tests:** `karma.conf.js` selects `['FirefoxHeadless', 'ChromeHeadless']` when `GITHUB_ACTIONS` is not `'false'`. Only **Google Chrome** is installed in this environment (no Firefox). Run Chrome only with:
  `CHROME_BIN=$(which google-chrome) GITHUB_ACTIONS=false npx karma start karma.conf.js --single-run --browsers ChromeHeadless`
  Running the default `npm test` / `grunt test` directly will try to launch FirefoxHeadless and fail.
- **`grunt ts` (TypeScript typings test) fails in this environment.** The pinned `typescript@4.0.5` cannot compile the much newer transitive `@types/node`/`lib.dom.d.ts` that gets installed under modern Node. All errors are inside `node_modules/@types/node/*` and `node_modules/typescript/lib/lib.dom.d.ts`, not in repo code. This is an environment/version-skew artifact, not a code defect; skip or expect this single task to fail. The library source, the Node mocha suite, the browser (Chrome) suite, and the build all pass.
- The HTTP-adapter mocha tests spin up their own ephemeral local servers; no manual service startup is needed for tests.
