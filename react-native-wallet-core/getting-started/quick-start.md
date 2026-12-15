# Quick start

Once [installed](installation.md), in any async function of your app:

```ts
import { Wallet } from '@ysnksy/react-native-wallet-core';

const wallet = await Wallet.create({ words: 12 });   // the phrase stays in Rust
const { address } = wallet.getAccount('ethereum');   // 0x…, public data
const signer = wallet.getSigner('ethereum');         // holds a key copy
const signature = signer.signMessage('Hello');       // EIP-191, offline
signer.destroy();
wallet.destroy();                                    // wipes the seed
```

That wallet lives only in memory. The rest of this page walks through the
whole life of a real one: create it, back it up, store it, unlock it later,
derive addresses, sign, and lock. For complete, tested code per task, see
the [recipes](../recipes/README.md).

It uses
`react-native-keychain` for storage; with Expo, swap in
`createExpoSecureStore` ([Expo](expo.md)).

```ts
import * as Keychain from 'react-native-keychain';
import {
  createKeychainStore,
  isWalletCoreError,
  Wallet,
  WalletVault,
} from '@ysnksy/react-native-wallet-core';

const vault = new WalletVault(createKeychainStore(Keychain));
```

On an Android emulator (no hardware keystore), pass
`createKeychainStore(Keychain, { requireSecureHardware: false })`.

## 1. Create a wallet

```ts
const wallet = await Wallet.create({ words: 12 }); // 12, 15, 18, 21 or 24
```

The recovery phrase is generated from OS randomness, inside Rust. JavaScript
only holds an opaque handle.

## 2. Have the user back up the phrase

```ts
const phrase = wallet.exportMnemonic(); // "word1 word2 … word12"
showBackupScreen(phrase);
```

The phrase *is* the wallet: anyone who reads it owns the funds. Show it once,
on a screen protected from screenshots, and ask the user to confirm a few
words before going on. See the [security guide](../security.md).

## 3. Store it on the device

```ts
await vault.saveWallet('main', wallet.exportMnemonic());
```

The phrase goes to the iOS Keychain / Android Keystore as a
*this-device-only* item (never synced, never in backups) that needs Face
ID, Touch ID, a fingerprint or the device passcode to read back.

`'main'` is an id of your choice (`[A-Za-z0-9._-]{1,64}`): one vault can hold
several wallets.

## 4. Unlock it later

On the next launch, rebuild the wallet from storage. This shows the system
authentication prompt:

```ts
async function unlock(): Promise<Wallet | null> {
  try {
    return await vault.unlockWallet('main', {
      prompt: { title: 'Unlock your wallet' },
    });
  } catch (e) {
    if (isWalletCoreError(e, 'AuthenticationCanceled')) return null; // user tapped Cancel
    if (isWalletCoreError(e, 'VaultItemNotFound')) return null; // show onboarding
    throw e;
  }
}
```

`vault.has('main')` and `vault.list()` never prompt: use them to decide
between onboarding and the unlock screen.

## 5. Derive addresses

Accounts are public data: you can display them, cache them, send them to
your backend.

```ts
wallet.getAccount('bitcoin');                             // { address: 'bc1q…', path: "m/84'/0'/0'/0/0", … }
wallet.getAccount('bitcoin', { addressType: 'taproot' }); // bc1p…
wallet.getAccount('ethereum');                            // 0x… (same on every EVM chain)
wallet.getAccounts('ethereum', 5);                        // indexes 0…4
wallet.getAccount('solana', { index: 1 });                // Phantom-compatible layout
wallet.getAccount('tron');                                // T…
```

## 6. Sign

Signing needs a *signer*: an object that holds one private key. Destroy it
as soon as you are done.

```ts
const eth = wallet.getSigner('ethereum');
try {
  const { rawTransaction, hash } = eth.signTransaction({
    chainId: 1,
    nonce: 0,
    gasLimit: 21000,
    maxFeePerGas: 30_000_000_000n,
    maxPriorityFeePerGas: 1_000_000_000n,
    to: '0x…',
    value: 10n ** 16n, // 0.01 ETH, in wei
  });
  await yourRpc.send('eth_sendRawTransaction', [rawTransaction]);
} finally {
  eth.destroy();
}
```

The library signs offline. Fetching the nonce and fees, and broadcasting,
is your app's job. Each chain has its own guide:
[Bitcoin](../chains/bitcoin.md), [Ethereum](../chains/ethereum.md),
[Solana](../chains/solana.md), [Tron](../chains/tron.md),
[Cosmos SDK](../chains/cosmos.md), [Stellar](../chains/stellar.md).

## 7. Lock

When the user locks the app or it goes to the background, wipe the seed
from memory:

```ts
wallet.destroy();
```

Any later call on that wallet throws `WalletDestroyed`; unlock again from
the vault.
[Integration patterns](../guides/integration-patterns.md#lock-when-the-app-goes-to-the-background)
shows how to wire this to `AppState`.

## Restoring an existing wallet

```ts
import { validateMnemonic } from '@ysnksy/react-native-wallet-core';

async function restore(input: string): Promise<Wallet | null> {
  if (!validateMnemonic(input)) return null; // "Check the words"
  const wallet = await Wallet.fromMnemonic(input);
  await vault.saveWallet('main', input);
  return wallet;
}
```

Whitespace and case are normalized, so `"  Abandon  ABANDON …"` works.

## Try the example apps

[`examples/expo`](../../examples/expo/README.md) runs every
[recipe](../recipes/README.md) on a device, one screen each:
`yarn example:expo ios`. The bare `example/` app also checks the core
against reference vectors at runtime; see
[Development](../contributing/development.md#run-the-example-app).
