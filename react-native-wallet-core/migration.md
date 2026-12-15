# Migrating from 0.3 to 1.0

1.0 fixed the public API (it was prepared as 0.4, never released under
that number). In TypeScript, each breaking change
below is a type error and each rename a deprecation warning. Derived
addresses, signatures and the stored vault format are unchanged.

## Breaking

**Internal helpers are no longer exported.** `guard`, `guardAsync`,
`toWalletCoreError`, `invalidArgument`, `keychainError`,
`expoSecureStoreError`, `hardwareStoreError`, `toMessageBuffer`,
`toNativeAuthorization`, `fromNativeAuthorization`,
`toNativeEvmTransaction`, `toNativeMessageFormat` and `toSignedPsbt` were
implementation details; use `isWalletCoreError` to handle errors.

**The generated bindings moved to an experimental subpath**, outside the
[versioning policy](contributing/versioning.md):

```ts
// 0.3: import { native } from '@ysnksy/react-native-wallet-core';
import * as native from '@ysnksy/react-native-wallet-core/native';
```

**`splitSlip39` returns a Promise** (its key stretching runs off the JS
thread) and accepts a `signal`:

```ts
const shares = await wallet.splitSlip39({
  groupThreshold: 1,
  groups: [{ threshold: 2, count: 3 }],
});
```

**`Account.path` is optional.** An imported key (`importPrivateKey`,
`importKeystore`) has no derivation path: `toAccount()` leaves `path` out
instead of returning `''`. Read it as `account.path ?? …` where you display
it or key on it.

**The core entry point does not require `react` as a peer dependency.**
The optional `@ysnksy/react-native-wallet-core/react` entry point adds React
hooks and declares `react` as an optional peer; apps that use it already
provide React through React Native.

## Renamed (old names deprecated)

| 0.3 | 1.0 |
|---|---|
| `uniffiInitAsync(wasm)` | `initialize(wasm)` |
| `vault.save(id, phrase)` | `vault.saveWallet(id, phrase)` |
| `vault.unlock(id, options)` | `vault.unlockWallet(id, options)` |
| `isValidAddress(chain, address, 'testnet')` | `isValidAddress(chain, address, { network: 'testnet' })` |

The vault aliases and the positional `isValidAddress` form are removed in
1.0; `uniffiInitAsync` in a later release.

## New

- `Wallet` and the signers implement `[Symbol.dispose]`: `using signer =
  wallet.getSigner('ethereum')` destroys it at the end of the block, where
  the runtime supports it.
- `Wallet.create` generates the phrase in Rust: it reaches JavaScript only
  if you call `exportMnemonic()`.
- `parseAddress` reports a failure of the core as a `WalletCoreError`
  (check it with `isWalletCoreError`).
- The `/jest` mock refuses a SLIP-39 iteration exponent above 9, and checks
  `WalletDestroyed` first in `splitSlip39`, as the core does.

Every release: [CHANGELOG](../CHANGELOG.md).
