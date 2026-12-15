# Create a wallet and back it up

The phrase is generated in Rust from OS randomness. It reaches JavaScript
only through `exportMnemonic()`: to be shown, then to be stored; the user proves the backup by typing three of its words
back, and only then is it stored. Show it on a screen protected from
captures (`usePreventScreenCapture` from `expo-screen-capture`, as
`examples/expo/app/create.tsx` does).

<!-- include: examples/expo/src/recipes/backup.ts -->
```ts
/**
 * Recipe 1: create a wallet and make the user prove the backup before
 * anything is stored.
 */
import { Wallet, type WalletVault } from '@ysnksy/react-native-wallet-core';

export async function createWallet(): Promise<{
  wallet: Wallet;
  words: string[];
}> {
  // The phrase is generated in Rust; it reaches JS only here, to be shown.
  const wallet = await Wallet.create({ words: 12 });
  return { wallet, words: wallet.exportMnemonic().split(' ') };
}

/** Three distinct word positions (0-based) to ask back, in order. */
export function backupChallenge(wordCount: number, count = 3): number[] {
  const picked = new Set<number>();
  while (picked.size < count) {
    picked.add(Math.floor(Math.random() * wordCount));
  }
  return [...picked].sort((a, b) => a - b);
}

/** True when every answer matches its word (case and spaces ignored). */
export function checkBackup(
  words: readonly string[],
  challenge: readonly number[],
  answers: readonly string[]
): boolean {
  return challenge.every(
    (position, i) => (answers[i] ?? '').trim().toLowerCase() === words[position]
  );
}

/** Stores the phrase once the backup is confirmed. Prompts on Android. */
export async function saveWallet(
  vault: WalletVault,
  id: string,
  wallet: Wallet
): Promise<void> {
  await vault.saveWallet(id, wallet.exportMnemonic());
}
```

`saveWallet` stores the phrase as a this-device-only item behind the
user's current biometrics: never synced, never in backups. With
`createExpoSecureStore` the passcode is not accepted, and adding or removing
a face or fingerprint invalidates the item (`createKeychainStore` also
accepts the passcode). A device without a screen lock or enrolled
biometrics is refused (`AuthenticationUnavailable`): see
[secure storage](../guides/secure-storage.md).
