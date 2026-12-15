# Restore from a recovery phrase

`validateMnemonic` checks the words and the checksum without deriving
anything: use it for instant feedback while the user types. Whitespace and
case are normalized.

<!-- include: examples/expo/src/recipes/restore.ts -->
```ts
/** Recipe 2: restore from a recovery phrase and store it. */
import {
  isWalletCoreError,
  validateMnemonic,
  Wallet,
  type WalletVault,
} from '@ysnksy/react-native-wallet-core';

export type RestoreResult =
  { ok: true; wallet: Wallet } | { ok: false; reason: string };

export async function restoreWallet(
  vault: WalletVault,
  id: string,
  phrase: string
): Promise<RestoreResult> {
  // Checks words and checksum without touching the seed: instant feedback
  // while the user types.
  if (!validateMnemonic(phrase)) {
    return { ok: false, reason: 'Unknown word or wrong checksum' };
  }
  try {
    const wallet = await Wallet.fromMnemonic(phrase);
    await vault.saveWallet(id, phrase);
    return { ok: true, wallet };
  } catch (e) {
    if (isWalletCoreError(e, 'AuthenticationCanceled')) {
      return { ok: false, reason: 'Canceled' };
    }
    throw e;
  }
}
```
