# Releasing

Releases are cut automatically by semantic-release on `main`. The native
build, verification and publishing pipeline is in
`.github/workflows/release.yml`: semantic-release dispatches it on the
`vX.Y.Z` tag it pushed (a tag pushed with `GITHUB_TOKEN` starts no
workflow by itself; a tag pushed by a person does).

## Steps

1. Merge Conventional Commits into `main`.
2. Run `yarn release:dry-run` to preview the next version and release notes.
3. The *Semantic Release* workflow analyzes commits since the previous tag:
   `feat` creates a minor release, `fix`/`perf`/`revert` creates a patch
   release, and `BREAKING CHANGE:` creates a major release.
4. semantic-release updates `package.json`,
   `rust/wallet-core/Cargo.toml`, `rust/Cargo.lock`,
   `rust/fuzz/Cargo.lock`, `README.md`, `THIRD-PARTY-LICENSES` and
   `CHANGELOG.md`, then commits and pushes
   `chore(release): X.Y.Z` and tag `vX.Y.Z`.
5. *Semantic Release* dispatches *Release* on the tag, which builds native binaries, validates the
   package, publishes the core and platform variants to npm with provenance
   (trusted publishing over OIDC, no stored token), and creates the GitHub
   release.

## One-time setup (before the first release)

The `publish` job authenticates to npm with trusted publishing (OIDC): no
npm token exists anywhere. Before the first release:

1. The repository is public (npm provenance refuses private repositories).
2. In the repository settings, create the environment `npm`: deployment
   branches and tags limited to tags `v*`, a required reviewer, and
   "Prevent self-review" on. Add a tag ruleset on `v*` that restricts
   creation, update and deletion, with a bypass for the semantic-release
   push. A tag runs the `release.yml` of its own commit, so the check in
   the workflow that the tag is on `main` binds only reviewed workflows,
   and the ruleset stops tags pushed by hand only: if the bypass goes to
   GitHub Actions, any workflow holding `GITHUB_TOKEN` with
   `contents: write` (from a branch anyone with write access pushes) can
   create a `v*` tag. The required reviewer is the gate: before approving,
   check that the tag's commit is a `chore(release)` commit on `main`.
   "Prevent self-review" blocks only the person who started the run. A
   semantic-release dispatch is started by `github-actions[bot]`, so the
   maintainer who merged can approve it, and the tag-commit check above is
   the only control; a run you started yourself (a tag pushed or a
   dispatch by hand) needs another reviewer.
   A narrower bypass: push tags with a GitHub App token or deploy key, and
   give the bypass to that actor.
3. On npmjs.com, the `@ysnksy` scope exists and each package exists:
   `@ysnksy/react-native-wallet-core`,
   `@ysnksy/react-native-wallet-core-assets-android`,
   `@ysnksy/react-native-wallet-core-assets-wasm`. A trusted publisher can
   only be added to an existing package: if one is missing, publish a
   placeholder version of it once by hand (`0.0.0-bootstrap`, never a real
   version) with `npm publish --tag bootstrap`. npm still makes the first
   version of a package `latest`; the first release takes `latest` from it.
   It is the only manual publish this project allows; once the first
   release is out, deprecate it
   (`npm deprecate <package>@0.0.0-bootstrap "placeholder"`).
4. For each package, add the trusted publisher: owner `YsnKsy`, repository
   `react-native-wallet-core`, workflow `release.yml`, environment `npm`.
   Then, in the package settings, require trusted publishing and disallow
   tokens.

Merge the first `fix`/`feat` commit only after these steps: it starts a
release at once.

## Commit conventions

```text
feat(js): add wallet export
fix(core): reject invalid derivation paths
perf(core): reduce signing allocation
feat(core): change key derivation

BREAKING CHANGE: Key derivation now requires an explicit version.
```

Commits without a recognized release type, such as `docs:` or `test:`, do not
create a release.

No manual version bump or tag is normally required. Never run `npm publish`
by hand (except the one-time placeholder above): only the Release workflow
publishes packages. To recover a failed *Release* run, use **Re-run failed
jobs**: it reuses the run's artifacts. **Re-run all jobs** rebuilds them, and
`publish` refuses a tarball that differs from one already on npm.

## What the workflow does

| Job | Runner | Steps |
|---|---|---|
| `ios-binaries` | macOS | `yarn ubrn:ios:release` (release build, stripped); check the committed bindings match; upload `WalletCoreFramework.xcframework` |
| `android-binaries` | Ubuntu | `yarn ubrn:android:release`; check the bindings; upload `android/src/main/jniLibs` |
| `package` | Ubuntu, read-only token | check the tag equals `v` + `package.json` version; download both binaries; lint, typecheck, Jest; build the WebAssembly core and run the cross-implementation suite; `yarn prepare`; `yarn package:check` and `yarn package:variants`; lint the tarball; verify native checksums; generate SBOMs; upload the release files |
| `publish` | Ubuntu, environment `npm` | only a tag on `main` passes; no dependency install; verify `SHA256SUMS.txt`; attest provenance; publish to npm (skips what an earlier attempt already published, fails on a different tarball; one publish at a time across tags; dist-tag `latest` only if the version is above npm's current `latest`, `backport` otherwise); create the GitHub release, or finish a draft an earlier attempt left |

## Reproducibility and verification

`yarn package:variants` produces the core package (including the iOS
XCFramework) plus separate Android and WebAssembly binary packages. Native
libraries are built from the tagged Rust source and the workflow fails if
generated bindings drift.

To audit a version, compare the tag, GitHub release and workflow run; rebuild
native binaries and WASM locally when needed, then verify the SHA-256
checksums published with the release.
