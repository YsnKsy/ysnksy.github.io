# Installation

## Requirements

| Platform | Requirement |
|---|---|
| React Native | 0.88 or later, New Architecture (TurboModules over JSI), Hermes |
| iOS | 15.1 or later (React Native 0.88's minimum); device arm64, simulator arm64 and x86_64 |
| Android | API 24 (Android 7.0) or later; `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`; the library builds with or without `newArchEnabled` set |
| Hardware store | iOS: a device or simulator with a Secure Enclave (every iPhone since the 5s); Android: a hardware-backed Keystore (TEE or StrongBox), which emulators lack: see [Secure storage](../guides/secure-storage.md#createhardwarestore-secure-enclave--android-keystore) |
| Expo | SDK 58 or later, **development builds only**: see [Expo](expo.md) |
| Web, Node | WebAssembly build of the same core, no secure storage: see [Web and Node](web-and-node.md) |

The core and native binaries are prebuilt: your app needs no Rust toolchain.
The core package and each asset package you install must use the same release
version. The iOS XCFramework ships in the core package; Android and WebAssembly
binary assets are separate packages.

The packages are published on [npm](https://www.npmjs.com/package/@ysnksy/react-native-wallet-core)
with provenance attestations: no registry setup or token is needed.

## 1. Install the package

```sh
VERSION=X.Y.Z # replace with the release version
npm install \
  @ysnksy/react-native-wallet-core@$VERSION \
  @ysnksy/react-native-wallet-core-assets-android@$VERSION
# Recommended: secure storage of recovery phrases
npm install react-native-keychain
```

For an iOS-only app, omit `...assets-android`. The main package name and
JavaScript imports are unchanged. Android builds fail with an explicit
diagnostic if the required asset package is missing or mismatched.

Optional peer dependencies, only for the matching entry points:
`viem` (`/viem`), `ethers` (`/ethers`), `@solana/kit` (`/solana-kit`),
`bitcoinjs-lib` (`/bitcoinjs`), see [Library adapters](../guides/adapters.md);
`react` (`/react`).
For Jest, use the bundled mock (`/jest`, see [Testing](../guides/testing.md)).
`@keystonehq/bc-ur-registry` and
`@ngraveio/bc-ur` are optional peers for `/airgap`; `@ubjs/wasm` is an
optional peer for WebAssembly. Install the versions specified by the core
package when using those features.

Web and Node consumers also install
`@ysnksy/react-native-wallet-core-assets-wasm` at the same version; see
[Web and Node](web-and-node.md).

`react-native-keychain` (v10 or later) is optional: the library does not
depend on any storage package. You pass the module you chose to
[`createKeychainStore`](../guides/secure-storage.md) (or
`createExpoSecureStore`, or your own
[`SecureStore`](../guides/secure-storage.md#writing-your-own-securestore)).

## 2. Link the native code

Autolinking does it. On iOS, install the pods:

```sh
cd ios && pod install
```

On Android there is nothing to do: the Gradle build picks up the module.

## 3. Configure biometrics (if you store phrases behind Face ID)

iOS needs a usage description in `Info.plist` for Face ID:

```xml
<key>NSFaceIDUsageDescription</key>
<string>Unlock your wallet with Face ID</string>
```

Android needs nothing for this library; `react-native-keychain` declares
its own permissions.

## 4. Check the install

```ts
import { coreVersion, validateMnemonic } from '@ysnksy/react-native-wallet-core';

console.log(coreVersion()); // e.g. "1.3.0": the native core is loaded
console.log(
  validateMnemonic(
    'abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about'
  )
); // true
```

If importing the package or calling `coreVersion()` throws, the native
module is not linked: see
[Troubleshooting](../troubleshooting.md#the-native-module-cannot-be-found).

## Next

- [Quick start](quick-start.md): a complete wallet flow in a few minutes.
- [Expo](expo.md): if your app uses Expo.
