# Reproducible builds

The native libraries shipped in the package can be rebuilt from the tagged
sources and compared bit for bit with the released ones.

## What makes the build deterministic

- **Pinned toolchain**: `rust-toolchain.toml` fixes the Rust version, its
  components and targets; `rust/Cargo.lock` fixes every crate.
- **No machine paths in the binaries**: `scripts/reproducible-env.sh`
  remaps the checkout, `CARGO_HOME` and `RUSTUP_HOME` to `/build`,
  `/cargo` and `/rustup` (`--remap-path-prefix`).
- **No timestamps**: `SOURCE_DATE_EPOCH` is the tagged commit's date,
  `ZERO_AR_DATE=1` zeroes the dates in static archives (macOS `ar`), and
  incremental compilation is off.

## Rebuilding a release

```sh
git checkout vX.Y.Z         # the release to check
source scripts/reproducible-env.sh
yarn ubrn:ios:release      # on macOS, with the Xcode version of the release run
yarn ubrn:android:release  # with the NDK version of the release run
scripts/checksums.sh all
```

Compare the output with `ios-checksums.txt` / `android-checksums.txt` in
the release workflow's artifacts. The workflow itself checks that the
digests it publishes are the ones it built.

## Known limits

- iOS slices depend on the Xcode (clang, linker) version; the release run
  logs it. Android slices depend on the NDK version.
- The XCFramework's `Info.plist` and the `.a` files are compared; Xcode
  signatures, if any are added later, are not reproducible.

## Provenance and SBOM

Each release carries GitHub build attestations (SLSA provenance) for the
tarball and the native libraries, `SHA256SUMS.txt`, and CycloneDX SBOMs:

```sh
npm pack @ysnksy/react-native-wallet-core@X.Y.Z
gh attestation verify ysnksy-react-native-wallet-core-X.Y.Z.tgz --repo YsnKsy/react-native-wallet-core
npm audit signatures   # in an app: checks the npm provenance of installed packages
```
