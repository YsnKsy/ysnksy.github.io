# Development

Building, testing and changing the library from source. The pull request
process is in [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Prerequisites

| Tool | Version / note |
|---|---|
| Node.js | see `.nvmrc` (24.x) |
| Yarn | 4 (bundled: `.yarn/releases`, enabled by Corepack) |
| Rust | stable, with `clippy` and `rustfmt` |
| iOS | Xcode 26, CocoaPods (via `bundle install` in `example/`) |
| Android | JDK 17, Android SDK and NDK, `cargo-ndk` |
| Rust targets | iOS: `aarch64-apple-ios aarch64-apple-ios-sim x86_64-apple-ios`; Android: `aarch64-linux-android armv7-linux-androideabi x86_64-linux-android i686-linux-android` |
| Optional | `cargo-audit`, nightly + `cargo-fuzz`, Maestro |

```sh
rustup target add aarch64-apple-ios aarch64-apple-ios-sim x86_64-apple-ios
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android i686-linux-android
cargo install cargo-ndk --version 4.1.2 --locked   # the version CI uses
```

`yarn doctor` checks these (`--ios`, `--android` for the platform tools)
and prints the fix for each one missing.

## Install

```sh
yarn
```

The repository is a Yarn workspace: the library at the root, the demo app
in `example/`. npm is not supported for development.

## Build the Rust core and bindings

The native libraries are not committed. Build them before running the
example app:

```sh
yarn ubrn:ios        # debug XCFramework + bindings + pod install in example/ios
yarn ubrn:android    # debug jniLibs + bindings
```

Release builds, as in the published package: the static library built
alone with LTO (`scripts/build-native-lto.sh`: a plain `cargo build`
skips LTO because the crate is also an rlib), packaged by ubrn with
`--no-cargo`, then stripped:

```sh
yarn ubrn:ios:release
yarn ubrn:android:release
```

`yarn ubrn:clean` deletes everything ubrn generates.

> **Changing the Rust API?** Rebuild with `ubrn` and commit the regenerated
> `src/generated` and `cpp/generated`. CI rebuilds them and fails on any
> difference.

## Run the example app

```sh
yarn ubrn:ios
yarn example ios       # or: yarn ubrn:android && yarn example android
yarn example start     # Metro, if not started automatically
```

The app (`example/src/`) has Create, Import, Accounts, Export and Sign
screens, and a Checks screen comparing the core to reference vectors on
the device. It uses the library from source: JavaScript changes reload
instantly; Rust or native changes need a `ubrn` rebuild and an app rebuild.

To edit native code in an IDE, open `example/ios/WalletCoreExample.xcworkspace`
(sources under *Pods → Development Pods → ReactNativeWalletCore*) or
`example/android` in Android Studio.

## Tests and checks

| Command | What |
|---|---|
| `yarn test` | Jest, TypeScript layer (fake native module) |
| `yarn typecheck` | `tsc` |
| `yarn lint` / `yarn lint --fix` | ESLint + Prettier |
| `yarn rust:test` | `cargo test` |
| `yarn rust:lint` | `cargo clippy --all-targets -D warnings` |
| `cargo fmt --manifest-path rust/Cargo.toml --all` | Rust formatting |
| `yarn rust:audit` | RustSec audit (`cargo install cargo-audit --version 0.23.0 --locked`) |
| `yarn rust:fuzz <target>` | fuzz one target |
| `yarn package:check` | npm tarball content and binary sizes |
| `yarn package:variants` | release core and platform binary package archives (after native and WASM builds) |
| `yarn wasm:build` | WebAssembly core into `src/generated/wasm` (see [Web and Node](../getting-started/web-and-node.md)) |
| `yarn test:cross` | cross-implementation suite: real core (WebAssembly) vs viem, ethers, @solana/kit, bitcoinjs-lib |
| `yarn docs:api` | TypeDoc API reference into `docs/api` |
| `yarn docs:check` | docs show the example's files unchanged (`docs:includes`, `--write` to update) and their TypeScript compiles against the API (`docs:snippets`), and every public declaration has JSDoc (`docs:coverage`) |
| `yarn docs:site` | build the documentation site (`website/`, Docusaurus over `docs/`); `yarn workspace react-native-wallet-core-website start` serves it with live reload |
| `yarn release:dry-run` | preview semantic-release's next version and release notes |

### Rust tests

Test vectors live next to the code and in `rust/wallet-core/tests/vectors/`.
New features should come with official vectors where a standard publishes
them, and with rejection tests for malformed input.

The KDF crates are compiled with optimizations even in the dev profile, so
`cargo test` stays fast.

### TypeScript tests

`src/__tests__/fakeNative.ts` stands in for the generated bindings: it
records calls and throws errors shaped like the real ones (`{ tag, inner }`).
Tests check the mapping of options, argument validation and error
conversion, not the crypto (that is Rust's job).

`src/__cross__/` runs the public API over the real core compiled to
WebAssembly, and requires byte-identical results with viem, ethers and
@solana/kit for the same keys, and PSBTs that bitcoinjs-lib validates and
finalizes. Build the core first: `yarn wasm:build && yarn test:cross`.

Property tests (`rust/wallet-core/src/proptests.rs`, proptest) check
invariants on random inputs: sign → verify/recover on every chain, SLIP-39
split → combine, derivation path round trips.

### Fuzzing

```sh
rustup toolchain install nightly
cargo install cargo-fuzz --version 0.13.2 --locked
cd rust/fuzz
cargo +nightly fuzz list
cargo +nightly fuzz run -O psbt -- -max_total_time=300 -rss_limit_mb=2048 -timeout=20 -max_len=262144
```

Targets: `mnemonic`, `derivation_path`, `private_key_import`, `keystore`,
`psbt`, `solana_transaction`, `cosmos_transaction`, `stellar_transaction`,
`tron_transaction`, `evm_transaction`, `evm_typed_data`,
`address_validation`, `message_verify` (BIP-322 / legacy), `descriptor`,
`slip39`, `evm_recover`, `evm_authorization`, `solana_verify`; some take
other flags in CI (`rust/fuzz/README.md`). A crash is saved under
`artifacts/<target>/`: add a regression test in `wallet-core` before
fixing. Details in [rust/fuzz/README.md](../../rust/fuzz/README.md).

### End-to-end tests

CI runs the Maestro flow on the iOS simulator (`e2e-ios`) and on an
Android emulator (`e2e-android`). Locally, on iOS:

```sh
yarn ubrn:ios:release
cd example && bundle install && bundle exec pod install --project-directory=ios && cd ..
xcodebuild -workspace example/ios/WalletCoreExample.xcworkspace \
  -scheme WalletCoreExample -configuration Release \
  -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath example/ios/build/e2e \
  CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO build
xcrun simctl install booted example/ios/build/e2e/Build/Products/Release-iphonesimulator/WalletCoreExample.app
maestro test example/e2e/wallet.yaml
```

The Release build must be signed, ad hoc is enough (`CODE_SIGN_IDENTITY=-`):
an unsigned app has no entitlements and every Keychain write fails
(`errSecMissingEntitlement`).

## Continuous integration

| Workflow | Trigger | Jobs |
|---|---|---|
| `ci.yml` | push / PR to `main`, merge queue | lint + typecheck + Jest; Rust fmt, clippy, test, audit, and a check that `k256` stays out of shipped code; JS build; Android and iOS example builds (with the bindings drift check); Maestro e2e on the iOS simulator and an Android emulator; WebAssembly build + cross-implementation suite; TypeDoc |
| `semantic-release.yml` | push to `main` | analyzes Conventional Commits and creates the version/tag |
| `scorecard.yml` | push to `main`, weekly | OpenSSF Scorecard (skipped while the repository is private) |
| `fuzz.yml` | PRs touching `rust/` (60 s per target), weekly (30 min), manual | every fuzz target; uploads crash reproducers |
| `release.yml` | tag `v*` | see [Releasing](releasing.md) |

## Adding a feature: checklist

1. Rust: implement in `rust/wallet-core`, export with `#[uniffi::export]`,
   add vectors and rejection tests, keep secrets in `Zeroizing`, never put
   secrets in errors.
2. If it parses outside input, add or extend a fuzz target.
3. Regenerate the bindings (`yarn ubrn:ios` or `yarn ubrn:android`, and
   `yarn wasm:build`) and commit `src/generated` and `cpp/generated`.
4. TypeScript: expose it idiomatically in `src/`, validate arguments,
   wrap calls in `guard()`, export from `src/api.ts`, add Jest tests
   (and extend `fakeNative.ts` and the shipped mock `src/jest/fakeCore.ts`),
   and a cross-implementation test when another library implements it.
5. Example app: add it to a screen; add a reference check to the Checks
   screen and the Maestro flow if relevant.
6. Docs: update the relevant pages under `docs/` and the
   [API reference](../reference/api.md).
