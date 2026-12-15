# Secure storage

The Rust core stores nothing. To keep a recovery phrase between launches,
use `WalletVault` with a `SecureStore` backed by the platform keychain.

```
WalletVault  ──▶  SecureStore  ──▶  iOS Keychain / Android Keystore
 (ids, JSON,       (adapter:          (this-device-only items,
  validation)       keychain, Expo,     biometrics or passcode)
                    hardware, memory,
                    yours)
```

## `WalletVault`

```ts
import * as Keychain from 'react-native-keychain';
import { createKeychainStore, WalletVault } from '@ysnksy/react-native-wallet-core';

const vault = new WalletVault(createKeychainStore(Keychain));
```

| Method | Prompts? | |
|---|---|---|
| `saveWallet(id, mnemonic, options?)` | may, on Android (always with Expo) | Validates, normalizes and stores the phrase and its language; replaces any previous one under `id` |
| `unlockWallet(id, options?)` | yes | Reads the phrase and returns a `Wallet` using the stored language |
| `revealMnemonic(id, options?)` | yes | Returns the phrase string, for a backup screen |
| `saveSigner(id, signer, options?)` | may, on Android (always with Expo) | Stores the private key of an imported signer; replaces any previous wallet under `id` |
| `unlockSigner(id, options?)` | yes | Reads the key and returns the signer |
| `revealPrivateKey(id, options?)` | yes | Returns the key string, for a backup screen |
| `kind(id)` | never | `'mnemonic'`, `'privateKey'`, or `null` when absent |
| `has(id)` | never | `true` when a wallet is stored under `id` |
| `list()` | never | Stored ids, in creation order |
| `remove(id)` | never | Deletes the wallet; no-op when absent |

Ids match `[A-Za-z0-9._-]{1,64}`, otherwise `InvalidArgument`.

### Saving

```ts
await vault.saveWallet('main', phrase);
await vault.saveWallet('savings', otherPhrase, { passphrase: 'my 25th word' });
await vault.saveWallet('spanish', spanishPhrase, { language: 'spanish' });
await vault.saveWallet('test', phrase, { requireAuthentication: false }); // throwaway wallets only
```

- The phrase is validated first (`InvalidMnemonic`): a typo is never
  persisted. It is stored lower-case with single spaces.
- `language` defaults to English. Set it for another BIP-39 list; the vault
  stores it with the phrase and uses it automatically when unlocking.
- `requireAuthentication` defaults to `true`. Only disable it for test
  wallets. It must be a boolean: `'true'`, `1` or any other value throws
  `InvalidArgument` instead of being read differently by each store.
- `passphrase` is **not** stored unless you pass it. If you leave it out,
  pass it again at each `unlockWallet()`.

### Unlocking

```ts
const wallet = await vault.unlockWallet('main', {
  prompt: {
    title: 'Unlock wallet',
    subtitle: 'Main account',
    description: 'Confirm it is you',
    cancel: 'Cancel',          // Android
  },
  passphrase,                  // overrides a stored passphrase
  signal,                      // aborts the wait for the seed stretching
});
```

Errors you should handle:

| Code | Meaning | Typical reaction |
|---|---|---|
| `VaultItemNotFound` | nothing under this id | onboarding |
| `AuthenticationCanceled` | user dismissed the prompt | stay on the lock screen |
| `AuthenticationFailed` | failed, locked out, or biometrics changed | explain, let them retry |
| `AuthenticationUnavailable` | no passcode / biometrics set up | ask them to set a passcode |
| `VaultItemInvalidated` | Expo, hardware store: biometrics changed or key lost, item deleted | `remove(id)`, restore from backup |
| `HardwareUnavailable` | hardware store: no secure hardware or native module | use another store |
| `VaultItemCorrupted` | the item is not a wallet this library wrote | restore from backup |
| `StorageFailed` | the platform refused | retry, report |

### Revealing the phrase

```ts
const phrase = await vault.revealMnemonic('main', {
  prompt: { title: 'Show recovery phrase' },
});
```

Prefer `unlockWallet()` for everything else: it hands the phrase straight to Rust
and keeps no reference.

### Wallets imported from a private key or a keystore

A wallet imported with `importPrivateKey` or `importKeystore` has no
recovery phrase: store its signer instead.

```ts
const signer = await importKeystore(json, password); // or importPrivateKey(chain, key)
await vault.saveSigner('imported', signer);
signer.destroy();

await vault.kind('imported'); // 'privateKey', without a prompt
const again = await vault.unlockSigner('imported', { prompt });
again.address; // the same account
```

- `unlockSigner` returns the signer of the saved chain; for the UTXO
  chains (Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin), on the
  saved network and address type; for Cosmos, with the saved bech32
  `prefix` and `keyType` (stored next to the key, so an Injective key
  comes back as `inj1…`).
- A keystore is stored as its private key, not as the JSON file: the
  keystore password is not needed again, and the device's keychain is what
  protects the key.
- The key crosses JavaScript once on its way to the store, like
  `exportPrivateKey()`. The vault keeps no reference to it.
- An id holds one kind. `unlockWallet` and `revealMnemonic` on a key, or
  `unlockSigner` and `revealPrivateKey` on a phrase, throw `InvalidArgument`
  (after the prompt): call `kind(id)` first when the app does not already
  know. `kind` reads an unauthenticated list, so treat it as a hint: an
  interrupted or concurrent save can leave it wrong, and the
  `InvalidArgument` of a wrong read corrects it. Do not run two saves at
  once on the same vault.
- Saving under an existing id replaces what it held, whatever its kind.
  With `createHardwareStore` and `createExpoSecureStore`, a canceled or
  failed save leaves the previous item readable: the old copy is deleted
  only once the new one is saved. `createKeychainStore` keeps it too when
  the write fails, except when the platform refuses to overwrite an item
  created with another protection: it then deletes the old item before
  writing again, so back the secret up before changing how it is protected.
- There is nothing to restore a private key from: have the user back it up
  (`revealPrivateKey`) before relying on a store that a biometric change can
  invalidate.

### Several wallets and namespaces

```ts
await vault.saveWallet('personal', a);
await vault.saveWallet('business', b);
await vault.list(); // ['personal', 'business']

// Separate environments or apps sharing a keychain:
const devVault = new WalletVault(store, { namespace: 'myapp-dev' });
```

Items are stored under `<namespace>.wallet.<id>`. Two lists are stored
without authentication (ids are not secret): every id under
`<namespace>.index`, and the ids that hold a private key under
`<namespace>.keys`. The default namespace is `wallet-core`.

### Stored format

Each wallet is one keychain item holding JSON. A recovery phrase:

```json
{ "v": 1, "mnemonic": "abandon abandon … about", "passphrase": "optional" }
```

A private key (`network` and `addressType` on Bitcoin-like chains only):

```json
{ "v": 2, "kind": "privateKey", "chain": "bitcoin", "privateKey": "L1aW…", "network": "mainnet", "addressType": "segwit" }
```

An item that does not parse as one of these shapes, or whose key no longer
imports, raises `VaultItemCorrupted`. Any other failure of the core while
rebuilding a signer keeps its own code: only delete a wallet on
`VaultItemCorrupted` when the user has a backup.

## `createKeychainStore` (react-native-keychain)

```ts
import * as Keychain from 'react-native-keychain';

const store = createKeychainStore(Keychain, {
  accessControl: 'biometryOrPasscode', // default
  requireSecureHardware: true,         // default
});
```

Needs `react-native-keychain` v10 or later.

| `accessControl` | Who can read an authenticated item |
|---|---|
| `biometryOrPasscode` (default) | any enrolled biometry, or the device passcode |
| `biometryCurrentSetOrPasscode` | as above, but the item becomes unreadable when a face or finger is added or removed |
| `passcode` | the device passcode only |

Use `biometryCurrentSetOrPasscode` only once the user has a verified
backup.

**Android.** react-native-keychain 11 cannot enforce `passcode` or
`biometryCurrentSetOrPasscode` per read: its `KeystoreAESGCM` storage keeps
the key usable for a 5 s window after one authentication, and the device
passcode requirement is not checked per use. `createKeychainStore` therefore
refuses both on Android with `InvalidArgument` (`accessControl "<value>"
cannot be enforced by the Android keystore; use createHardwareStore`) rather
than silently weakening them. They remain accepted on iOS. Even with
`biometryOrPasscode`, a read within that 5 s window of a previous
authentication does not prompt again. For an authentication on every read,
use [`createHardwareStore`](#createhardwarestore-secure-enclave--android-keystore).

`requireSecureHardware` (Android, default `true`) requires a
hardware-backed keystore (TEE or StrongBox). Emulators and some devices
lack one: pass `false` there (development builds, or if you accept a
software keystore on those devices).

Replacing an item overwrites it in place: the previous value is deleted
first only when the platform refuses the overwrite (a change of access
control), so a failed write never loses it otherwise.

What the adapter asks the platform for:

| | Authenticated items | Unauthenticated items (index, test wallets) |
|---|---|---|
| iOS accessibility | `WhenPasscodeSetThisDeviceOnly` | `WhenUnlockedThisDeviceOnly` |
| Android storage | `KeystoreAESGCM` | `KeystoreAESGCM_NoAuth` |
| Synced / backed up | never | never |

`WhenPasscodeSetThisDeviceOnly` also means iOS **deletes** the item if the
user removes the device passcode.

## `createExpoSecureStore` (Expo)

```ts
import * as ExpoSecureStore from 'expo-secure-store';

const store = createExpoSecureStore(ExpoSecureStore, {
  service: 'wallet-core',                     // default
  savePrompt: 'Confirm to save your wallet',  // default; Android prompts on write
});
```

Protected items use the current biometric set with no passcode fallback; a
biometric change makes them unreadable for good (`VaultItemInvalidated`).
Details in [Expo](../getting-started/expo.md).

Internally it uses separate keychain services so that `has()` never
prompts: `<service>#meta` (one marker per key: its protection and slot),
`<service>` and `<service>#1` (plain values), `<service>#auth` and
`<service>#auth#1` (authenticated values). An overwrite writes to the slot
the item does not use, then switches the marker, then deletes the old
slot, so a canceled prompt keeps the previous value.

A service name cannot contain `#`, so two stores never share a keychain
service, whatever their names. Up to 1.3.0 the internal services were
`<service>.meta` and `<service>.auth`: a second store named
`<service>.meta` or `<service>.auth` overwrote the first one's markers or
values. Items written in that layout are still read, move to the current
layout on their next write, and are deleted by `remove()`, along with an
older copy that an interrupted 1.3.0 overwrite left behind, except where a
store named `<service>.auth` keeps its own value. Do not write a key
through such a store while the store `<service>` removes or rewrites the
same key. Items an overlapping store already overwrote cannot be
recovered. A legacy item is recognized by its marker (`auth`, `plain`,
`auth#1` or `plain#1`): if you use a store named `<service>.meta`
directly (not through `WalletVault`), never store one of those four
strings in it under a key that the store `<service>` also uses.

## `createHardwareStore` (Secure Enclave / Android Keystore)

```ts
import {
  createHardwareStore,
  isHardwareStoreAvailable,
  WalletVault,
} from '@ysnksy/react-native-wallet-core';

const { available, level } = await isHardwareStoreAvailable();
// level: 'secure-enclave' | 'strongbox' | 'tee' | 'none'
const vault = new WalletVault(createHardwareStore(), { namespace: 'hw' });
```

No extra package: the module ships with the library. Each item is
encrypted by its own key that never leaves the secure hardware:

| | iOS | Android |
|---|---|---|
| Key | P-256 in the Secure Enclave | AES-256-GCM in the Keystore: StrongBox when present, else the TEE |
| Encryption | ECIES (`eciesEncryptionCofactorVariableIVX963SHA256AESGCM`) | AES-GCM, random 96-bit IV |
| Ciphertext | Keychain, `WhenUnlockedThisDeviceOnly` | app-private SharedPreferences |
| `authentication: 'biometry'` (default) | `.biometryCurrentSet` | `BIOMETRIC_STRONG`, invalidated by enrollment |
| `authentication: 'biometryOrPasscode'` | `.userPresence` | `BIOMETRIC_STRONG` or device credential (API 30+) |
| Prompt on `set` | no (encrypts with the public key) | **yes**: the AES key needs authentication to encrypt too |

On Android, exclude the store's preferences file from Auto Backup. The
Keystore keys are never backed up, so a restored ciphertext can never be
decrypted: after a restore or a device transfer every item, the
`WalletVault` index included, would read as `VaultItemInvalidated`
instead of an empty store. The library cannot add the rule itself without
clashing with your app's own backup rules. In
`res/xml/data_extraction_rules.xml` (API 31+, referenced by
`android:dataExtractionRules`):

```xml
<data-extraction-rules>
  <cloud-backup>
    <exclude domain="sharedpref" path="wallet_core_hardware_store.xml" />
  </cloud-backup>
  <device-transfer>
    <exclude domain="sharedpref" path="wallet_core_hardware_store.xml" />
  </device-transfer>
</data-extraction-rules>
```

and the same `<exclude>` in the `full-backup-content` file
(`android:fullBackupContent`) for API 30 and below.

### When to choose it

`createKeychainStore` already keeps items out of backups
(`...ThisDeviceOnly`) and, on Android, encrypts them with a non-exportable
Keystore key. Over it, this store adds:

- a hardware guarantee: it refuses a software-only Android Keystore unless
  you pass `allowSoftwareKeystore` (the keychain store accepts any
  security level), and prefers StrongBox when the device has one;
- one key per item, bound to biometrics, instead of one shared key;
- on iOS, a Secure Enclave key wrapping the Keychain item, so reading the
  phrase needs the enclave as well as the Keychain.

Neither store protects against code running inside your app on a
compromised device: it can ask the key to decrypt any item stored with
`requireAuthentication: false`.

The cost is recoverability: with `'biometry'`, adding or removing a face
or a fingerprint deletes the key, and the phrase is gone from the device.

**Only enable it once the user has a verified backup** of the phrase (see
[Backups](backups.md)).

### Setup

- iOS: add `NSFaceIDUsageDescription` to `Info.plist` (Expo:
  `ios.infoPlist.NSFaceIDUsageDescription` in `app.json`).
- Android: nothing; the host activity must be a `FragmentActivity`
  (`ReactActivity` is one).
- Expo: a development build (`npx expo run:ios|android` or EAS), not Expo
  Go. The module is autolinked through the library's
  `react-native.config.js`.
- Contributors: after pulling this module, if the example app reports
  `HardwareUnavailable` on Android, delete
  `example/android/build/generated/autolinking/` (a stale autolinking cache).

### Behaviour

- `get` rejects `VaultItemInvalidated` when the key is gone or unusable
  (biometric set changed, key deleted): the key and the ciphertext are
  deleted, then `has` returns `false`. `WalletVault` keeps its own index,
  which still lists the id: call `vault.remove(id)` on this error, or
  `list()` keeps returning it and the next `unlockWallet` rejects
  `VaultItemNotFound`. Ask the user to restore from their backup. On iOS a `'biometry'` item records the biometric enrollment when
  it is written and compares it on read, since the system may keep an
  invalidated Secure Enclave key. A different enrollment alone deletes
  nothing: `get` then asks for biometrics first, and deletes the item only
  when the user authenticated and the key still refuses to decrypt. A
  failed, canceled or interrupted prompt deletes nothing. When the key
  still decrypts, the new enrollment is recorded. Other Keychain errors
  reject `StorageFailed` and delete nothing. On Android, a key the
  Keystore does not return is only taken as gone once the Keystore is
  shown to work (it can create a key) and a fresh lookup still misses it;
  a Keystore that does not answer (its daemon restarting, an I/O error)
  rejects `StorageFailed` and deletes nothing: retry later.
- A `set` that fails (`StorageFailed`, a canceled prompt) leaves the
  previous value readable, and so does a retry of it. A `remove` that
  rejects `StorageFailed` may not have removed the ciphertext: on Android
  it can come back after a restart, and then reads as `VaultItemInvalidated`.
- `has` never prompts: it only checks that a ciphertext exists.
- `set`, `get` and `remove` on one store run one at a time: a double tap
  on "Unlock" shows two prompts in a row, never two at once. Disable the
  button while a call is pending to show a single one. `has` does not
  wait behind them.
- Android: a prompt whose activity is destroyed rejects
  `AuthenticationCanceled`.
- Android, before API 30: `'biometryOrPasscode'` behaves as `'biometry'`
  (a per-use key cannot accept the device credential there), and an item
  written there keeps asking for biometrics only after the OS updates to
  API 30 or later: its key would refuse the device credential. Write it
  again to accept the passcode.
- Android: overwriting an item generates the new key next to the old one
  and drops the old one only once the new value is saved, so canceling the
  prompt keeps the previous value.
- `requireAuthentication: false` (e.g. `WalletVault`'s index) still
  encrypts with a hardware key, without a prompt. Called directly, `set`
  requires an explicit boolean: a missing or non-boolean value rejects
  `InvalidArgument` instead of storing without authentication.
- `requireStrongBox: true` (Android) rejects `HardwareUnavailable` instead
  of falling back to the TEE.
- No Secure Enclave (iOS), or no native module (web, Node, Expo Go):
  `HardwareUnavailable`.

`level: 'none'` on Android means the Keystore is software-backed (most
emulators, rare old devices). Writes then reject `HardwareUnavailable`,
unless you pass `allowSoftwareKeystore: true`: for development and tests
only (the example app does, so its e2e flow runs on emulators).

### Migrating from the Keychain store

Move one wallet at a time, in this order, so that a failure never leaves
the user without a stored copy:

```ts
const from = new WalletVault(createKeychainStore(Keychain));
const to = new WalletVault(createHardwareStore(), { namespace: 'hw' });

const phrase = await from.revealMnemonic(id, { prompt });  // 1. read
await to.saveWallet(id, phrase);                                 // 2. write
(await to.unlockWallet(id, { prompt })).destroy();               // 3. check
await from.remove(id);                                     // 4. only then delete
```

### Checking the prompted paths on a device

Maestro cannot pass a biometric prompt, so the end-to-end flow
(`example/e2e/hardware.yaml`) runs with authentication off. Before a
release, on one iOS and one Android device with biometrics enrolled, in
the example app (Create, "Stockage matériel" on, authentication on):

1. Save: Android prompts, iOS does not.
2. Unlock: the prompt shows; the wallet opens.
3. Unlock, then cancel: `AuthenticationCanceled`, nothing deleted.
4. Add a fingerprint or re-enroll the face, then unlock:
   `VaultItemInvalidated`, and the wallet disappears from the list (the
   example app calls `vault.remove(id)` on this error).

## `createMemoryStore` (tests only)

```ts
import { createMemoryStore, WalletVault } from '@ysnksy/react-native-wallet-core';
const vault = new WalletVault(createMemoryStore());
```

A `Map` in memory: nothing is encrypted and nothing survives a reload. Use
it in tests and storybooks, never in a release build.

## Writing your own `SecureStore`

Any object with these four methods works:

```ts
import { WalletCoreError, type SecureStore } from '@ysnksy/react-native-wallet-core';

const myStore: SecureStore = {
  async set(key, value, { requireAuthentication }) { /* … */ },
  async get(key, { prompt } = {}) { /* … resolve null when absent */ },
  async has(key) { /* … must never prompt */ },
  async remove(key) { /* … */ },
};
```

The contract:

- `get` resolves `null` when there is no item.
- `has` must not trigger an authentication prompt (`WalletVault.list()` and
  `has()` rely on it).
- `set` replaces the item. Access control is fixed at creation, so delete
  then write rather than update in place.
- Reject with a `WalletCoreError` whose code is `AuthenticationCanceled`,
  `AuthenticationFailed`, `AuthenticationUnavailable`, `VaultItemInvalidated`,
  `HardwareUnavailable` or `StorageFailed`, so callers handle every adapter
  the same way. The built-in stores pass a `WalletCoreError` raised during a
  call through unchanged and map only other rejections.
- Keep items device-only and out of backups.

## Platform behaviour worth knowing

- **iOS reinstall.** Keychain items can survive an app uninstall on iOS. If
  your app must start clean after a reinstall, keep a "first launch" flag
  in regular storage and `remove()` stale wallets when it is missing.
- **Android backup.** Keystore keys are never backed up, so encrypted items
  restored by Auto Backup are unreadable. Exclude the keychain storage from
  backup, or treat `VaultItemCorrupted` / `StorageFailed` after a restore as
  "restore from recovery phrase". `createHardwareStore()` keeps its
  ciphertexts in `shared_prefs/wallet_core_hardware_store.xml`: exclude it
  (`<exclude domain="sharedpref" path="wallet_core_hardware_store.xml"/>`
  in your backup rules); otherwise, after a restore, `list()` still shows
  the wallets and the first `unlockWallet` rejects `VaultItemInvalidated`.
- **Biometric changes.** With `biometryCurrentSetOrPasscode`, Expo or
  `createHardwareStore()` (default `'biometry'`), a new fingerprint makes
  the item unreadable. The user's offline backup remains
  the source of truth.
