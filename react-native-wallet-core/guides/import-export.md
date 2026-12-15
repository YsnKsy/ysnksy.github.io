# Importing and exporting

Besides HD wallets, the library imports and exports single private keys and
Ethereum keystores, in the formats other wallets use.

> Every export returns a secret as a JavaScript string, which cannot be
> wiped from memory. Gate exports behind a fresh authentication, never
> log the result, and drop it as soon as it has been shown or saved.

## Summary

| Chain | Import with | Accepted formats | Export with | Export format |
|---|---|---|---|---|
| Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin | `importPrivateKey(chain, wif, options)` | WIF | `exportPrivateKey()` | WIF |
| Ethereum / EVM | `importPrivateKey('ethereum', key)` | 64 hex chars, `0x` optional | `exportPrivateKey()` | `0x`-hex (MetaMask) |
| Ethereum / EVM | `importKeystore(json, password)` | Web3 Secret Storage v3 (geth, MetaMask, MEW) | `exportKeystore(password)` | Web3 v3 JSON |
| Solana | `importPrivateKey('solana', key)` | base58 64-byte keypair, base58 32-byte secret, JSON byte array | `exportPrivateKey()` / `exportKeypairJson()` | base58 keypair (Phantom) / JSON array (solana-keygen) |
| Tron | `importPrivateKey('tron', key)` | 64 hex chars, `0x` optional | `exportPrivateKey()` | 64 hex chars, no prefix (TronLink) |
| Cosmos SDK | `importPrivateKey('cosmos', key, { chainId })` | 64 hex chars, `0x` optional | `exportPrivateKey()` | 64 hex chars, no prefix (Keplr) |
| Stellar | `importPrivateKey('stellar', seed)` | `S…` secret seed (StrKey) | `exportPrivateKey()` | `S…` (Freighter, Lobstr) |
| HD wallet | `Wallet.fromMnemonic(phrase, { language })` | BIP-39 wordlist selected by language (English by default) | `exportMnemonic()` | words |
| HD wallet | `Wallet.fromSlip39(shares)` | SLIP-39 shares (Trezor Shamir backup) | `splitSlip39(options)` | SLIP-39 shares |
| HD wallet (child secrets) | — | — | `deriveBip85Mnemonic` / `Hex` / `Wif` / `Xprv` | BIP-85 |
| HD wallet (watch-only) | — | — | `exportXpub(chain)`, `exportDescriptors(chain)` | xpub / ypub / zpub / Ltub / dgub…, output descriptors |
| Multisig cosigner | — | — | `exportMultisigKey(chain, options?)` | BIP-48 P2WSH or BIP-87 Taproot xpub |

## Private keys

`importPrivateKey(chain, key, options?)` returns a signer, like
`wallet.getSigner()`, but with no `path`. Destroy it after use.

```ts
import { importPrivateKey } from '@ysnksy/react-native-wallet-core';

const eth = importPrivateKey('ethereum', '0x4c0883a6…');
eth.address; // 0x…

const trx = importPrivateKey('tron', '4c0883a6…');

const sol = importPrivateKey('solana', '5Kd3…');         // Phantom export
const sol2 = importPrivateKey('solana', '[12,34,…,56]'); // solana-keygen id.json

const btc = importPrivateKey('bitcoin', 'L1aW…');                                  // segwit by default
const btcLegacy = importPrivateKey('bitcoin', 'L1aW…', { addressType: 'legacy' });
const tbtc = importPrivateKey('bitcoin', 'cN…', { network: 'testnet' });
const doge = importPrivateKey('dogecoin', 'Q…');
```

Notes:

- **Bitcoin-like chains.** A WIF does not say which address type it was
  used with: the same key gives a `1…`, `3…`, `bc1q…` or `bc1p…` address.
  Pass the `addressType` the user expects (default `segwit`, `legacy` for
  Dogecoin). The `network` must match the WIF prefix (`mainnet` by default),
  else `InvalidKey`.
- **Solana.** A 64-byte keypair whose public half does not match its secret
  half is rejected (`InvalidKey`).
- An unparseable key throws `InvalidKey`; nothing about the key appears in
  the error.

To keep an imported key on the device, store its signer in the vault
(`vault.saveSigner(id, signer)`): see
[Secure storage](secure-storage.md#wallets-imported-from-a-private-key-or-a-keystore).

### Exporting

```ts
signer.exportPrivateKey();     // format per chain, see the table
solSigner.exportKeypairJson(); // '[12,34,…]', for solana-keygen
```

On a signer derived from a wallet, this exports the key of that one account
only. Exporting the recovery phrase (`wallet.exportMnemonic()`) exports
every account on every chain.

## Ethereum keystores (Web3 Secret Storage v3)

```ts
import { importKeystore, isWalletCoreError } from '@ysnksy/react-native-wallet-core';

try {
  const signer = await importKeystore(json, password);
} catch (e) {
  if (isWalletCoreError(e, 'WrongPassword')) showError('Wrong password');
  else if (isWalletCoreError(e, 'InvalidKeystore')) showError('Not a keystore file');
  else throw e;
}
```

- Supports the `scrypt` and `pbkdf2` (HMAC-SHA256) KDFs with `aes-128-ctr`,
  as geth, MetaMask and MyEtherWallet produce them.
- Runs on a background thread and returns a `Promise`; accepts
  `{ signal }`.
- `WrongPassword` also covers a corrupted file (the MAC does not match).
- KDF parameters of the file are **capped** so a crafted keystore cannot
  exhaust the phone: scrypt `r` at most 32, `p` at most 16 and memory (128·r·n) at most
  256 MiB with a bounded CPU cost (reason "scrypt parameters exceed device
  limits"),
  PBKDF2 at most 10 000 000 rounds, salt at most 1 024 bytes. Files above
  the caps raise `InvalidKeystore`.

### Exporting a keystore

```ts
const json = await signer.exportKeystore(password);                         // standard
const quick = await signer.exportKeystore(password, { strength: 'light' }); // faster, weaker
```

| `strength` | scrypt `n` | Memory | Time on a recent phone | |
|---|---|---|---|---|
| `standard` (default) | 2¹⁸ | ≈256 MiB | ~1 s | Same as geth / MetaMask |
| `light` | 2¹² | ≈4 MiB | much faster | Weaker against brute force: only with a strong password |

The keystore is encrypted, so it is the safest way to move a key to
another wallet or a file. Its strength is the password's.

## Recovery phrases

Generation and import support all ten BIP-39 wordlists. English remains the
default. Set the language when restoring a non-English phrase:

```ts
const wallet = await Wallet.fromMnemonic(phrase, { language: 'spanish' });
await vault.saveWallet('main', wallet.exportMnemonic(), {
  language: wallet.mnemonicLanguage,
});
const restored = await vault.unlockWallet('main');
```

The vault stores the selected language with the phrase, so unlock reuses it.
Older vault records have no language field and continue to default to
English. The phrase itself does not identify its wordlist; select it
explicitly rather than guessing.

BIP-39 warns that many wallets may not accept non-English phrases. Generate
them only when the wallet that will restore them supports that list
([BIP-39](https://bitcoin.org/bip-39/)).

```ts
const phrase = wallet.exportMnemonic();              // from an unlocked wallet
const phrase2 = await vault.revealMnemonic('main');  // from storage, with a prompt
```

`exportMnemonic()` throws `MnemonicUnavailable` on a wallet that has no
phrase to export.

## Shamir shares and child wallets

SLIP-39 shares and BIP-85 children are secrets like the phrase: export
them through the same checklist below. See [Backups](backups.md).

## Watch-only exports

Extended public keys and addresses cannot spend, but they reveal the
user's history. See
[Wallets and accounts](wallets-and-accounts.md#extended-public-keys-watch-only).

## Checklist for an export screen

1. Ask for a fresh biometric / passcode authentication right before the
   export, even if the app is unlocked (`vault.revealMnemonic` does it for
   you).
2. Hide the screen from screenshots and the app switcher (`FLAG_SECURE` on
   Android, a privacy overlay on iOS).
3. Keep the secret out of React state that outlives the screen, state
   stores, AsyncStorage, logs, analytics and crash reports.
4. Clear the clipboard after a timeout if you offer "copy".
