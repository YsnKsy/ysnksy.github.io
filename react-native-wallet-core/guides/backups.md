# Backups: SLIP-39 shares and BIP-85 child wallets

## SLIP-39 (Shamir backups)

SLIP-39 splits a wallet into shares — for example 3 cards, any 2 of which
restore it — and is what Trezor ("Shamir backup"), Keystone and Sparrow use.
Shares made here restore in those wallets and the other way around.

```ts
// Split an existing wallet: one list of phrases per group.
const [shares] = await wallet.splitSlip39({ groups: [{ threshold: 2, count: 3 }] });

// Restore from any 2, in any order.
const restored = await Wallet.fromSlip39([shares[2], shares[0]]);
```

Two-level schemes are supported: e.g. "2 of my own 3 shares, *or* 1 of
mine and 3 of 5 family shares":

```ts
await wallet.splitSlip39({
  groupThreshold: 2,
  groups: [
    { threshold: 1, count: 1 }, // me
    { threshold: 1, count: 1 }, // safe deposit box
    { threshold: 3, count: 5 }, // family
  ],
});
```

Share length depends on the secret:

| Wallet | Shares |
|---|---|
| `Wallet.createForShamirBackup()` (128-bit seed) | 20 words |
| `Wallet.createForShamirBackup({ strength: 256 })` | 33 words |
| A BIP-39 wallet (its 512-bit seed) | 59 words |

A wallet created for Shamir backup, or restored from shares, has **no BIP-39
phrase**: `exportMnemonic()` throws `MnemonicUnavailable`. Store it with a
`WalletVault` like any other wallet; back it up again with `splitSlip39`.

Notes:

- `validateSlip39Share(share)` checks one share (words and checksum) as the
  user types it; combining tells whether shares fit together.
- The optional `passphrase` encrypts the backup (printable ASCII). A wrong
  passphrase restores **another, empty wallet** without error, by design.
- Shares are secrets: gate `splitSlip39` behind user authentication.

## BIP-85 (child wallets)

BIP-85 derives independent secrets from this wallet: a fresh recovery
phrase for another app or a hardware wallet, a password, a Bitcoin Core HD
seed. This wallet's single backup restores all of them.

```ts
wallet.deriveBip85Mnemonic(0);       // 12-word child phrase #0
wallet.deriveBip85Mnemonic(1, 24);   // 24-word child phrase #1
wallet.deriveBip85Mnemonic(2, 12, 'french'); // BIP-85 French wordlist
wallet.deriveBip85Hex(0, 32);        // 32 bytes of hex entropy
wallet.deriveBip85Wif(0);            // Bitcoin Core `sethdseed`
wallet.deriveBip85Xprv(0);           // child master xprv
```

Child secrets cannot be traced back to this wallet, and each index gives a
different, reproducible one. Gate them behind user authentication, like
`exportMnemonic`. The optional third argument selects a BIP-39
language; it defaults to English and uses the language index defined by
[BIP-85](https://github.com/bitcoin/bips/blob/master/bip-0085.mediawiki#bip39).
