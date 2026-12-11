# Working notes

- Work happens on a branch and lands through a pull request. Never push to `main`.
- Every PR must pass CI (typecheck, test, build, `check:size`, gitleaks) before merge.
- Releases: bump `version` in `package.json`, merge, then push a tag `vX.Y.Z` equal to it; `release.yaml` publishes publicly to npm with provenance. Do not publish from a laptop.
- Dependency updates must pass a clean `npm ci --strict-peer-deps` at the root and in `example/`. Keep React, its test renderer and their types on the React 18 / React Native 0.76 test baseline, with Testing Library 13, Babel 7 and Jest 29. The Expo example has its own independent lockfile. Keep TypeScript 5.9 until the declaration build and type smoke tests support the newer compiler.
- Never commit secrets or tokens.
- `scripts/check-entry-graph.mjs` guards entry boundaries: the `camera` and `picker` entries may reach only core, cache, provider, theme, upload and the shared capture helpers (and storage/memory via upload), never folders, documents, document, hooks or the storage adapters, except via the explicit allow-list, and no entry may import react-dom, indexedDB or CSS.
