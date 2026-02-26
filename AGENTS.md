# AGENTS.md

## Cursor Cloud specific instructions

This is **axios** v0.21.1, a Promise-based HTTP client library for browser and Node.js.

### Node.js version

Requires **Node.js 16** (nvm default is set to 16). The CI matrix tests on 12/14/16. Do not use Node 18+ as dev dependencies are incompatible.

### Key commands

See `CONTRIBUTING.md` and `package.json` scripts for full details. Quick reference:

- **Lint:** `npx grunt eslint`
- **Unit tests (Mocha):** `npx grunt mochaTest` (41 Node.js tests in `test/unit/`)
- **Browser tests (Karma):** `npx grunt karma:single` (268 specs x 2 browsers — ChromeHeadless + FirefoxHeadless)
- **Full test suite:** `npm test` (runs eslint + mocha + karma + ts)
- **Build:** `npm run build` (Webpack production bundle to `dist/`)
- **Sandbox server:** `npm start` (port 3000), then `node ./sandbox/client.js` for a quick smoke test

### Known issues

- The `ts` Grunt task (`grunt ts`) fails with `Cannot find type definition file for 'minimatch'`. This is a pre-existing repo issue (the `typings/` directory referenced in `Gruntfile.js` does not exist). The ESLint, Mocha, and Karma tasks all pass cleanly.

### Browser testing

Karma auto-selects `FirefoxHeadless` + `ChromeHeadless` (since `GITHUB_ACTIONS` env var logic defaults to headless). Firefox ESR is installed from `ppa:mozillateam/ppa` and symlinked as `/usr/local/bin/firefox`.
