# Expo

The library contains native code, so it works in Expo apps built as a
**development build** (`expo prebuild`, `npx expo run:ios|android` or EAS
Build) with SDK 58 (React Native 0.88) or later.

It does **not** work in Expo Go, which cannot load native code that is not
bundled into it. On **Expo Web**, the same API runs on the WebAssembly
build of the core: see [Web and Node](web-and-node.md).

A complete Expo Router app, with a screen per step (create and back up,
restore, biometric unlock, addresses, viem, @solana/kit, bitcoinjs, lock on
background), lives in [`examples/expo`](../../examples/expo/README.md).

## Install

The packages are on npm, no registry setup needed:

```sh
VERSION=X.Y.Z # replace with the release version
npx expo install \
  @ysnksy/react-native-wallet-core@$VERSION \
  @ysnksy/react-native-wallet-core-assets-android@$VERSION \
  expo-secure-store expo-dev-client
npx expo run:ios   # or run:android, or eas build
```

The iOS XCFramework ships in the core package; install the matching Android
asset package when targeting Android. Nothing goes in `app.json` for this
library: Expo autolinks it.

## Configure Face ID

Declare the Face ID usage through the `expo-secure-store` config plugin:

```json
{
  "expo": {
    "plugins": [
      ["expo-secure-store", { "faceIDPermission": "Unlock your wallet with Face ID" }]
    ]
  }
}
```

## Store phrases with `createExpoSecureStore`

```ts
import * as ExpoSecureStore from 'expo-secure-store';
import {
  createExpoSecureStore,
  isWalletCoreError,
  Wallet,
  WalletVault,
} from '@ysnksy/react-native-wallet-core';

const vault = new WalletVault(createExpoSecureStore(ExpoSecureStore));

const wallet = await Wallet.create();
// … show wallet.exportMnemonic() and have the user confirm the backup …
await vault.saveWallet('main', wallet.exportMnemonic());

try {
  const unlocked = await vault.unlockWallet('main', { prompt: { title: 'Unlock' } });
} catch (e) {
  if (isWalletCoreError(e, 'VaultItemInvalidated')) {
    // Biometrics changed: the phrase is gone from this device.
    showRestoreFromBackup();
  }
}
```

`createExpoSecureStore(module, options)` accepts:

| Option | Default | |
|---|---|---|
| `service` | `wallet-core` | Keychain service prefix, `[A-Za-z0-9._-]{1,64}` |
| `savePrompt` | `Confirm to save your wallet` | Android asks for biometrics on writes too: this is that prompt |

Upgrading from 1.3.0 or earlier needs no step: stored items are still read,
and each moves to the current internal layout on its next write. An item
rewritten that way is no longer visible to 1.3.0 if you downgrade. See
[Secure storage](../guides/secure-storage.md#createexposecurestore-expo).

### What differs from `react-native-keychain`

`expo-secure-store` ties protected items to the **current biometric set**,
with **no passcode fallback**:

- Adding or removing a face or a fingerprint deletes protected items. The
  next read rejects with `VaultItemInvalidated`.
- A user whose biometrics fail cannot fall back to the passcode.
- The prompt is a single line: `prompt.title`, else `description`, else
  `subtitle`.
- Android asks for biometrics on **writes** too (`savePrompt`).

Consequence: **only save a phrase once the user has a verified backup.**
If you need a passcode fallback, `react-native-keychain` with
`createKeychainStore` also works in Expo development builds: see
[Secure storage](../guides/secure-storage.md).

## EAS Build

Nothing specific: the packages are public on npm, so the EAS install step
needs no token. Install the core and the Android asset package at the same
version, as above.

## Troubleshooting

- *Cannot find native module* in Expo Go: expected, use a development
  build.
- After adding the package, rebuild the native app (`npx expo run:ios`):
  a JS reload is not enough.
