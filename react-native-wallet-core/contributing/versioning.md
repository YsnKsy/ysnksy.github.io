# Versioning policy

The npm package and the Rust core share one version (`coreVersion()`
returns it; a Rust test fails if they diverge).

## Before 1.0

- **Minor** (`0.x.0`): additive features.
- **Major** (`1.0.0` and later): breaking changes.
- **Patch** (`0.x.y`): fixes and additive features only.
- Only the latest minor receives security fixes.

## From 1.0

[Semantic Versioning 2.0](https://semver.org): breaking changes only in
major versions, after at least one minor release in which the old API is
deprecated (a `@deprecated` JSDoc tag and a CHANGELOG entry). The previous
major keeps receiving security fixes for 6 months.

## What counts as the public API

- Everything exported from the package entry points (`.`, `./react`,
  `./airgap`, `./jest`, the adapter subpaths), with its TypeScript types and
  documented behavior.
- Error codes (`WalletCoreError.code`): adding one is a minor change before
  1.0; renaming or removing one is breaking.
- Derived addresses and signatures for a given secret and path: changing
  them is always breaking, and treated as a security incident if
  unintended.
- The vault's stored format: a new version must read every older one.

Not public: the experimental `./native` subpath (the generated bindings,
`src/generated`), anything under `internals` in the docs. The list of
runtime exports of `.` is pinned by `src/__tests__/publicApi.test.ts`.

## Supported platforms

| | Minimum |
|---|---|
| React Native | 0.88 (New Architecture, Hermes) |
| iOS | 15.1 (React Native 0.88's `min_ios_version_supported`, used by the podspec) |
| Android | API 24 |
| Node (tooling) | 20.19 |

Raising a minimum is a minor change before 1.0 and a major one after.
