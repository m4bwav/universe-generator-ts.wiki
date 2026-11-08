## Layout

- `src/`: the port, one folder per C# area (`core`, `stars`, `names`, `systems`, `planets`, `belts`, `galaxies`, `universe`, `export`). `src/index.ts` is the public surface.
- `test/golden/v1/`: the C# repository's golden files, copied from tag `v1.0.0`, with their SHA-256 in `test/golden/manifest.json`.
- `test/unit/`, `test/package/`, `test/consumers/`: unit tests, the package shape, and fixtures that install the packed tarball (ESM, CommonJS, four TypeScript setups, Bun, Deno).
- `demo/` and `scripts/build-demo.mjs`: the galaxy demo, deployed to GitHub Pages.
- `ai-docs/`: the plan, log and handoff notes. Agents start at `AGENTS.md`.

## Build and test

<!-- outputs: skip (commands only) -->
```sh
npm ci
npm run build
npm test
npm run coverage
npm run lint
npm run typecheck
npm run check
npm run test:consumers
npm run demo
```

`npm test` builds and runs the golden, unit and package tests against `dist/`, so both builds are what is tested. `npm run coverage` requires 95% of lines and 90% of branches. `npm run check` runs publint, attw and `npm pack --dry-run`.

## The rules that keep the seed promise

From `AGENTS.md`: no `Math.random`; no `Math.exp`, `log`, `pow`, trigonometry or `Math.round` outside `src/core/dmath.ts`; C# integer semantics ported explicitly; strings sorted ordinally. Never edit a golden file to make a test pass.

## Continuous integration

`ci.yml` runs lint and typecheck, tests on Node 20, 22, 24 and 26 on Linux and Node 24 on Windows and macOS, coverage and package shape, the consumer fixtures (Node, Bun, Deno) and a JSR dry run. A script checks the golden files are unchanged since the commits that added them. `pages.yml` deploys the demo on every push to master.

## Releases

`npm version <x.y.z>` makes the version commit and tag; `git push --follow-tags` starts `release.yml`. It checks the tag against `package.json` and `jsr.json`, waits for CI on that commit, packs the tarball once, tests it with the consumer fixtures, and publishes it to npm (trusted publishing) and JSR (OIDC). No npm token exists.

## The wiki

The examples are run by `ai-docs/notes/2026-11-08-wiki-verify.mjs`, whose output is saved beside it; `ai-docs/notes/2026-11-08-github-wiki.md` says how to update the wiki at a release.
