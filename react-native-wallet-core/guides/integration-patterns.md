# Integration patterns

Patterns for wiring the library into a real app. For complete, tested code
per task, see the [recipes](../recipes/README.md).

## Use the React hooks

The optional `@ysnksy/react-native-wallet-core/react` entry point provides
`WalletProvider` and `useWallet`. The provider keeps the native `Wallet`
handle in a ref; React state contains only its status and public accounts.
Configure the vault once, then wrap the part of the app that needs the
session:

```tsx
import * as Keychain from 'react-native-keychain';
import {
  createKeychainStore,
  isWalletCoreError,
  WalletVault,
} from '@ysnksy/react-native-wallet-core';
import { WalletProvider, useWallet } from '@ysnksy/react-native-wallet-core/react';

// Module level: a vault created during render is a new object each time,
// and the provider locks its wallet whenever `vault` changes.
const vault = new WalletVault(createKeychainStore(Keychain));

export function WalletApp() {
  return (
    <WalletProvider vault={vault} walletId="main">
      <WalletScreen />
    </WalletProvider>
  );
}

function WalletScreen() {
  const {
    status,
    accounts,
    createWallet,
    restoreWallet,
    unlockWallet,
    saveWallet,
    lock,
  } = useWallet();

  async function createAndBackUp() {
    const phrase = await createWallet();
    await showAndConfirmRecoveryPhrase(phrase);
    await saveWallet();
  }

  async function restore(phrase: string) {
    await restoreWallet(phrase);
    await saveWallet();
  }

  async function unlock() {
    try {
      await unlockWallet({ prompt: { title: 'Unlock wallet' } });
    } catch (error) {
      // The user dismissed the prompt: stay locked, show nothing.
      if (isWalletCoreError(error) && error.code === 'AuthenticationCanceled') {
        return;
      }
      throw error;
    }
  }

  // Public accounts are in state: no need to reach the wallet to render them.
  const address = accounts.find((account) => account.chain === 'ethereum')?.address;
  const busy = status === 'loading'; // disable the buttons: one operation at a time
  return null; // Render status, accounts and address in the app UI.
}
```

`createWallet()` returns the recovery phrase once so the app can present
and confirm its backup before calling `saveWallet()`. Do not put that phrase
in React state, logs, or navigation state. If creation or restoration used a
BIP-39 passphrase, provide the same passphrase to `saveWallet({ passphrase })`;
the provider verifies it against the active wallet and tracks only whether
one was used, not the secret itself. Saving temporarily exports the phrase
through JavaScript to pass it to `WalletVault`; see [Security](../security.md)
for the limits of zeroization across that boundary.
`withWallet()` throws `WalletDestroyed` when no wallet is active. A wallet or
signer deliberately retained from its callback can outlive `lock()`: destroy
signers after use, and treat `lock()` as destroying the provider-owned
wallet, not revoking escaped signers or cancelling in-flight work.

The provider starts locked and does not unlock automatically. Call `lock()`
before creating, restoring or unlocking another wallet; a new operation does
not silently replace an active session, nor one still in progress: a second
call while `status` is `'loading'` (a double tap) throws `InvalidArgument`
instead of opening a second biometric prompt. `lock()` cancels the operation
in progress. `lock()` also does not handle app
backgrounding; see [Lock when the app goes to the background](#lock-when-the-app-goes-to-the-background).

The provider locks and destroys its wallet when it unmounts, when its
`vault` or `walletId` prop changes, and when an `<Activity mode="hidden">`
above it hides it (React cleans up the Effects of hidden content); the
status then reads `'locked'`. To keep a session across hidden tabs, place
the provider above the `<Activity>` boundaries. An app with several stored
wallets renders `<WalletProvider key={walletId} walletId={walletId} …>`:
switching the key locks the previous wallet, then the screen below calls
`unlockWallet()`.

## Lock when the app goes to the background

```tsx
import { useEffect } from 'react';
import { AppState } from 'react-native';

export function useAutoLock(lock: () => void) {
  useEffect(() => {
    const sub = AppState.addEventListener('change', (state) => {
      if (state === 'background') lock();
    });
    return () => sub.remove();
  }, [lock]);
}
```

On iOS, `inactive` fires for the app switcher and for system prompts,
including the Face ID prompt itself. Lock on `background`, and cover
sensitive screens with a privacy overlay on `inactive`.

## Sign with a short-lived signer

Signers copy a private key into native memory. Create them for one
operation and destroy them in `finally`:

```ts
import type { Chain, DeriveOptionsFor, SignerFor, Wallet } from '@ysnksy/react-native-wallet-core';

function signWith<C extends Chain, T>(
  wallet: Wallet,
  chain: C,
  options: DeriveOptionsFor<C> | undefined,
  fn: (signer: SignerFor<C>) => T
): T {
  const signer = wallet.getSigner(chain, options);
  try {
    return fn(signer);
  } finally {
    signer.destroy();
  }
}

const signed = signWith(wallet, 'ethereum', { index: 0 }, (s) => s.signTransaction(tx));
```

## Confirm before signing

The core signs exactly what it is given. Show the user what they sign,
decoded from the data you are about to pass in, never from a separate
description supplied by a server or dapp:

- **EVM:** recipient, value, `chainId` (and its network name), the decoded
  contract call (`data`), the maximum fee.
- **Bitcoin-like:** the outputs and the `fee` of the PSBT. Mark change
  outputs that go back to the wallet. `fee` is absent when an input amount
  is not verified (SegWit inputs without their full previous transaction):
  refuse to sign, or ask the PSBT's author for `nonWitnessUtxo`.
- **Solana / Tron:** decode the instructions or contract before signing.
- **EIP-712:** the domain (name, chain, verifying contract) and the
  message. Refuse opaque or unknown typed data rather than sign blindly.

## Abort slow operations

```ts
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 10_000);
try {
  const signer = await importKeystore(json, password, { signal: controller.signal });
} catch (e) {
  if (isWalletCoreError(e, 'Aborted')) showError('Took too long');
  else throw e;
} finally {
  clearTimeout(timeout);
}
```

Aborting rejects the promise; the native work may still finish, and its
result is discarded.

## Handle errors in one place

```ts
import { isWalletCoreError, type WalletErrorCode } from '@ysnksy/react-native-wallet-core';

const MESSAGES: Partial<Record<WalletErrorCode, string>> = {
  AuthenticationUnavailable: 'Set a device passcode to use your wallet.',
  InvalidMnemonic: 'Check your recovery phrase.',
  WrongPassword: 'Wrong password.',
  VaultItemInvalidated:
    'Your biometrics changed. Restore your wallet from its recovery phrase.',
};

export function userMessage(e: unknown): string | null {
  if (isWalletCoreError(e, 'AuthenticationCanceled')) return null; // say nothing
  if (!isWalletCoreError(e)) return 'Something went wrong.';
  return MESSAGES[e.code] ?? 'Something went wrong.';
}
```

`WalletCoreError` messages never contain secrets, so they are safe to log;
the arguments you passed in may not be. All codes are in
[Errors](../reference/errors.md).

## Validate addresses from user input

```ts
import { isValidAddress } from '@ysnksy/react-native-wallet-core';

isValidAddress('bitcoin', input);            // mainnet
isValidAddress('bitcoin', input, { network: 'testnet' });
isValidAddress('ethereum', input);           // EIP-55 checksum enforced on mixed case
isValidAddress('solana', input);
isValidAddress('tron', input);
```

## Testing your app with Jest

The native module does not exist under Jest, which runs in Node. Three
options:

1. **Use the bundled mock**: the whole public API over an in-memory fake
   core. Addresses and signatures are deterministic fakes that the fake
   verifiers accept, so app logic (onboarding, signing flows, error
   handling) can be tested. See [Testing](testing.md).

   ```js
   // jest.setup.js
   jest.mock('@ysnksy/react-native-wallet-core', () =>
     require('@ysnksy/react-native-wallet-core/jest')
   );
   // For `@ysnksy/react-native-wallet-core/react`, which loads the core
   // without going through the package root.
   require('@ysnksy/react-native-wallet-core/jest');
   ```

2. **Test the real crypto in Node** with the WebAssembly build (see
   [Web and Node](../getting-started/web-and-node.md)).

3. **Test end to end** on a simulator or emulator (Detox, Maestro). The
   repository's own flow, `example/e2e/wallet.yaml`, runs on both iOS and
   Android in CI.

`createMemoryStore()` is a `SecureStore` you can pass to `WalletVault` when
testing your storage logic wherever the native module is available.

## Multiple wallets

```ts
const ids = await vault.list(); // never prompts
```

Unlock wallets one at a time, on demand, rather than all at launch: each
unlock is an authentication prompt and a seed in memory.

## EVM chains

Keep a table of chain ids and use the same `EthereumSigner` for all of
them:

```ts
const CHAIN_IDS = {
  ethereum: 1, optimism: 10, bsc: 56, polygon: 137, base: 8453, arbitrum: 42161,
} as const;

eth.signTransaction({ ...tx, chainId: CHAIN_IDS.polygon });
```

Take `chainId` from your own configuration, never from a dapp request
without checking it against the network the user selected.
