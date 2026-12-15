# Addresses on every chain

Accounts are public data: display them, cache them, send them to your
backend. Defaults follow the wallets users already have (BIP-84 for
Bitcoin and Litecoin, the Phantom layout for Solana…); every chain takes
options such as `index` or `addressType`, see
[wallets and accounts](../guides/wallets-and-accounts.md).

<!-- include: examples/expo/src/recipes/accounts.ts -->
```ts
/** Recipe 4: one address per chain, safe to display and cache. */
import {
  CHAINS,
  type Account,
  type Wallet,
} from '@ysnksy/react-native-wallet-core';

export function listAccounts(wallet: Wallet): Account[] {
  return CHAINS.map((chain) => wallet.getAccount(chain));
}

/** The first `count` receive addresses of one chain (account 0). */
export function scanAddresses(wallet: Wallet, count: number): Account[] {
  return wallet.getAccounts('bitcoin', count);
}
```
