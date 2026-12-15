# Test your screens with the Jest mock

`@ysnksy/react-native-wallet-core/jest` is the whole API over an in-memory
fake core: no device, no native module. Its errors, refusals and statuses
match the real core's (checked in CI); its addresses and signatures are
fake, so assert on behavior, not on values. These are the example's tests
of the recipes above:

<!-- include: examples/expo/__tests__/recipes.test.ts -->
```ts
// The recipes over the library's shipped `/jest` mock: how an app tests the
// screens that use the wallet, without a device.
import { expect, it, jest } from '@jest/globals';
import {
  createMemoryStore,
  WalletVault,
} from '@ysnksy/react-native-wallet-core';

import { listAccounts } from '@/recipes/accounts';
import {
  backupChallenge,
  checkBackup,
  createWallet,
  saveWallet,
} from '@/recipes/backup';
import { restoreWallet } from '@/recipes/restore';
import { lockWallet } from '@/recipes/session';
import { unlockWallet } from '@/recipes/unlock';

jest.mock('@ysnksy/react-native-wallet-core', () =>
  require('@ysnksy/react-native-wallet-core/jest')
);

const vault = () => new WalletVault(createMemoryStore());

it('creates, checks the backup, saves and unlocks', async () => {
  const v = vault();
  const { wallet, words } = await createWallet();
  expect(words).toHaveLength(12);
  const challenge = backupChallenge(words.length);
  expect(new Set(challenge).size).toBe(3);
  expect(checkBackup(words, challenge, ['x', 'y', 'z'])).toBe(false);
  expect(
    checkBackup(
      words,
      challenge,
      challenge.map((i) => ` ${words[i]!.toUpperCase()} `)
    )
  ).toBe(true);

  expect(await unlockWallet(v, 'main')).toEqual({ status: 'missing' });
  await saveWallet(v, 'main', wallet);
  const unlocked = await unlockWallet(v, 'main');
  expect(unlocked.status).toBe('unlocked');
  if (unlocked.status === 'unlocked') {
    expect(unlocked.wallet.exportMnemonic()).toBe(words.join(' '));
  }
});

it('refuses a mistyped phrase before touching the vault', async () => {
  const v = vault();
  const result = await restoreWallet(v, 'main', 'abandon abandon');
  expect(result).toEqual({
    ok: false,
    reason: 'Unknown word or wrong checksum',
  });
  expect(await v.list()).toEqual([]);
});

it('lists one account per chain and locks', async () => {
  const { wallet } = await createWallet();
  expect(listAccounts(wallet).map((a) => a.chain)).toEqual([
    'bitcoin',
    'litecoin',
    'dogecoin',
    'dash',
    'digibyte',
    'ravencoin',
    'ethereum',
    'solana',
    'tron',
    'cosmos',
    'stellar',
  ]);
  lockWallet(wallet);
  lockWallet(wallet);
  expect(wallet.isDestroyed).toBe(true);
});

it('replaces the session wallet, wiping the previous one', async () => {
  const { useSession } = require('@/session') as typeof import('@/session');
  const first = (await createWallet()).wallet;
  const second = (await createWallet()).wallet;
  useSession.getState().setWallet(first);
  useSession.getState().setWallet(second);
  expect(first.isDestroyed).toBe(true);
  useSession.getState().lock();
  expect(second.isDestroyed).toBe(true);
  expect(useSession.getState().wallet).toBeNull();
});
```

`createMemoryStore` stands in for the Keychain. Set up and limits:
[testing](../guides/testing.md).
