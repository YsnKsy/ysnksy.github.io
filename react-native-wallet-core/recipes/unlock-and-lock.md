# Unlock with biometrics, lock in the background

Reading the phrase shows the system biometric prompt (Face ID, Touch ID or
fingerprint; `createKeychainStore` also offers the passcode).
`unlockWallet` hands the phrase to Rust without keeping a reference to it
(a JavaScript string cannot be wiped: it lasts until garbage collection). Each
outcome the user can cause has its own status, so the screen never shows a
raw error for them.

<!-- include: examples/expo/src/recipes/unlock.ts -->
```ts
/** Recipe 3: unlock the stored wallet with biometrics. */
import {
  isWalletCoreError,
  type Wallet,
  type WalletVault,
} from '@ysnksy/react-native-wallet-core';

export type UnlockResult =
  | { status: 'unlocked'; wallet: Wallet }
  | { status: 'canceled' }
  | { status: 'missing' }
  | { status: 'invalidated' };

export async function unlockWallet(
  vault: WalletVault,
  id: string
): Promise<UnlockResult> {
  try {
    const wallet = await vault.unlockWallet(id, {
      prompt: { title: 'Unlock your wallet' },
    });
    return { status: 'unlocked', wallet };
  } catch (e) {
    if (isWalletCoreError(e, 'AuthenticationCanceled')) {
      return { status: 'canceled' };
    }
    if (isWalletCoreError(e, 'VaultItemNotFound')) return { status: 'missing' };
    // Biometrics changed (or the screen lock was removed): the phrase is
    // gone from this device. Restore from the backup.
    if (isWalletCoreError(e, 'VaultItemInvalidated')) {
      return { status: 'invalidated' };
    }
    throw e;
  }
}
```

`invalidated` means the biometric set changed (or the screen lock was
removed): the OS erased the item, and the only way back is the backup.

While unlocked, the seed lives in native memory. Wipe it when the app goes
to the background:

<!-- include: examples/expo/src/recipes/session.ts -->
```ts
/**
 * Recipe 8: keep the unlocked wallet in memory only while the app is in
 * the foreground.
 */
import { AppState, type AppStateStatus } from 'react-native';
import type { Wallet } from '@ysnksy/react-native-wallet-core';

/**
 * Calls `lock` when the app goes to the background. Returns the function
 * that stops listening.
 */
export function lockOnBackground(lock: () => void): () => void {
  const subscription = AppState.addEventListener(
    'change',
    (state: AppStateStatus) => {
      // Not on 'inactive': iOS fires it for the app switcher and for system
      // prompts, Face ID included. Hide sensitive screens then instead.
      if (state === 'background') lock();
    }
  );
  return () => subscription.remove();
}

/** Wipes the seed from native memory. Safe to call twice. */
export function lockWallet(wallet: Wallet | null): void {
  if (wallet && !wallet.isDestroyed) wallet.destroy();
}
```

Any later call on a destroyed wallet throws `WalletDestroyed`: unlock again.
Where to call these in an app: [integrations](integrations.md).
