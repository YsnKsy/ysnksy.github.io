# Wallets and accounts

`Wallet` is the HD wallet: one recovery phrase, every chain, any number of
accounts.

## Creating and restoring

```ts
import { generateMnemonic, validateMnemonic, Wallet } from '@ysnksy/react-native-wallet-core';

// New wallet, new phrase.
const wallet = await Wallet.create();                      // 12 words
const wallet24 = await Wallet.create({ words: 24 });
const withPassphrase = await Wallet.create({ passphrase: 'extra words' });

// Existing phrase.
const restored = await Wallet.fromMnemonic(phrase);
const restoredWithPassphrase = await Wallet.fromMnemonic(phrase, { passphrase });

// Just the phrase, no wallet.
const fresh = generateMnemonic(12);
validateMnemonic(fresh); // true
```

`Wallet.create` and `Wallet.fromMnemonic` run the seed stretching off the JS
thread and accept `{ signal }` to abort the wait.

`fromMnemonic` throws `InvalidMnemonic` for a phrase that fails validation
(unknown word, bad checksum, or a word count other than 12, 15, 18, 21 or
24). Check with `validateMnemonic` first to show a
friendly error.

### Shamir backups (SLIP-39)

```ts
const restored = await Wallet.fromSlip39([share1, share2], { passphrase });
const shamirWallet = Wallet.createForShamirBackup();   // seed only, no BIP-39 phrase
const shares = await shamirWallet.splitSlip39({ groups: [{ threshold: 2, count: 3 }] });
```

Wallets created or restored this way have no BIP-39 phrase:
`exportMnemonic()` throws `MnemonicUnavailable`. Addresses and signing work
the same. See [Backups](backups.md).

## Reading accounts

```ts
const account = wallet.getAccount('bitcoin');
// {
//   chain: 'bitcoin',
//   path: "m/84'/0'/0'/0/0",
//   address: 'bc1q…',
//   publicKey: '02…',          // 33-byte compressed secp256k1, hex
//   addressType: 'segwit',     // UTXO chains only
//   network: 'mainnet',        // UTXO chains only
// }
```

Options, all optional:

| Option | Chains | Default | |
|---|---|---|---|
| `index` | all | `0` | Last path component (Solana, Stellar: the account segment) |
| `account` | all but Solana and Stellar | `0` | Account segment |
| `path` | all | — | Explicit path; overrides `index` and `account` |
| `addressType` | UTXO | `segwit` (BTC, LTC, DGB), `legacy` (DOGE, DASH, RVN) | `legacy`, `nested-segwit`, `segwit`, `taproot` |
| `network` | UTXO | `mainnet` | `mainnet` or `testnet` |
| `change` | UTXO | `false` | Use the internal (change) chain |

`index` and `account` must be integers in `[0, 2³¹)`, else
`InvalidArgument`.

```ts
wallet.getAccount('bitcoin', { addressType: 'taproot', index: 3 });
wallet.getAccount('bitcoin', { change: true });                  // m/84'/0'/0'/1/0
wallet.getAccount('bitcoin', { network: 'testnet' });            // tb1q…, m/84'/1'/0'/0/0
wallet.getAccount('litecoin', { addressType: 'nested-segwit' }); // M…
wallet.getAccount('ethereum', { account: 1 });                   // m/44'/60'/1'/0/0
wallet.getAccount('solana', { path: "m/44'/501'/0'" });          // solana-keygen layout
```

### Several accounts at once

`getAccounts(chain, count, options)` returns `count` consecutive accounts
from `startIndex` (default 0). `count` is limited to `[0, 1000]`.

```ts
const firstTen = wallet.getAccounts('ethereum', 10);
const nextTen = wallet.getAccounts('ethereum', 10, { startIndex: 10 });
const taproot = wallet.getAccounts('bitcoin', 20, { addressType: 'taproot' });
```

### Discovering used accounts (gap limit)

When restoring a phrase, scan until a run of unused addresses (the *gap
limit*, usually 20 for Bitcoin) using your indexer:

```ts
async function discover(gap = 20): Promise<Account[]> {
  const used: Account[] = [];
  let start = 0;
  for (;;) {
    const batch = wallet.getAccounts('bitcoin', gap, { startIndex: start });
    const activity = await indexer.hasHistory(batch.map((a) => a.address));
    const found = batch.filter((_, i) => activity[i]);
    if (found.length === 0) return used;
    used.push(...found);
    start += gap;
  }
}
```

Account derivation is synchronous and cheap; the network calls dominate.

## Pasting an address

`parseAddress` tells which chains a pasted or scanned address belongs to,
so a send screen does not have to ask first:

```ts
import { parseAddress } from '@ysnksy/react-native-wallet-core';

const matches = parseAddress(clipboardText);
if (matches.length === 0) {
  // Not an address (payment URIs like `bitcoin:…?amount=` are not parsed).
} else if (matches.length === 1) {
  const { chain, network, kind } = matches[0]; // e.g. bitcoin, mainnet, p2wpkh
} else {
  // e.g. a `3…` address, valid on Bitcoin and Litecoin: let the user choose.
}
```

Surrounding whitespace is ignored. `network` is only set for the UTXO
chains (Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin). See the
[API reference](../reference/api.md) ("Chains and addresses").

## Getting a signer

```ts
const btc = wallet.getSigner('bitcoin', { addressType: 'taproot' });
const eth = wallet.getSigner('ethereum', { index: 2 });
const sol = wallet.getSigner('solana');
const trx = wallet.getSigner('tron');
```

The return type follows the chain: `EthereumSigner`, `UtxoSigner`,
`SolanaSigner`, `TronSigner`, `CosmosSigner` or `StellarSigner`. Each signer:

- has `chain`, `path`, `address`, `publicKey`, `isDestroyed` and
  `toAccount()`;
- signs (see the chain guides);
- can export its private key (`exportPrivateKey()`);
- **must be destroyed** (`destroy()`) after use: it owns a copy of its
  key in native memory.

```ts
const signer = wallet.getSigner('ethereum');
try {
  console.log(signer.signMessage('Hello'));
} finally {
  signer.destroy();
}
```

## Master fingerprint

```ts
wallet.fingerprint; // 8 hex characters, e.g. '73c5da0a'
```

The BIP-32 fingerprint of the master key. PSBT creators (Sparrow, BDK, a
backend) store it in each input's derivation info, which is how
`wallet.signPsbt` recognizes the inputs it owns. Send it to your backend
together with the xpub when you set up watch-only tracking.

## Extended public keys (watch-only)

An account's extended public key lets a backend or another wallet derive
every receive and change address of that account without any secret.

```ts
wallet.exportXpub('bitcoin');                                   // zpub… (native SegWit, account 0)
wallet.exportXpub('bitcoin', { addressType: 'nested-segwit' }); // ypub…
wallet.exportXpub('bitcoin', { addressType: 'legacy' });        // xpub…
wallet.exportXpub('bitcoin', { addressType: 'taproot' });       // xpub… (no SLIP-132 prefix for Taproot)
wallet.exportXpub('bitcoin', { network: 'testnet' });           // vpub…
wallet.exportXpub('litecoin', { addressType: 'legacy' });       // Ltub…
wallet.exportXpub('dogecoin');                                  // dgub…
wallet.exportXpub('bitcoin', { account: 1 });

wallet.exportXpubAtPath("m/44'/60'/0'");                        // xpub at any secp256k1 path
```

The prefixes follow SLIP-132, so Sparrow, Electrum and block explorers
import them directly.

An xpub cannot spend, but it reveals every address of the account and
therefore the user's whole history and balance. Treat it as private data.

### Output descriptors

Descriptors carry the key origin and script type, so Bitcoin Core, Sparrow
and BDK import them without guessing:

```ts
wallet.exportDescriptors('bitcoin');                         // { receive, change, multipath }
wallet.exportDescriptors('bitcoin', { addressType: 'taproot' });
wallet.exportMultisigKey('bitcoin');                         // BIP-48 cosigner key
wallet.exportMultisigKey('bitcoin', { scriptType: 'taproot' }); // BIP-87 key
```

See [Descriptors and multisig](multisig-and-descriptors.md).

## Child wallets (BIP-85)

`deriveBip85Mnemonic(index)`, `deriveBip85Hex`, `deriveBip85Wif` and
`deriveBip85Xprv` derive independent secrets that this wallet's backup
restores. See [Backups](backups.md#bip-85-child-wallets).

## Signing a PSBT with the whole wallet

`wallet.signPsbt(psbt, { chain: 'bitcoin' })` signs every input the wallet
owns on that chain, across accounts and address types, using the BIP-32
derivations embedded in the PSBT. The chain is required: a PSBT carries no
chain marker, and keys of another coin type are never derived for it. See
[Bitcoin](../chains/bitcoin.md#signing-with-the-whole-wallet).

## Exporting the phrase

```ts
const phrase = wallet.exportMnemonic();
```

Gate it behind a fresh authentication, never log it, and drop the string
as soon as it has been shown. When the phrase is in a `WalletVault`,
`vault.revealMnemonic(id)` reads it with an authentication prompt.

## Destroying

```ts
wallet.destroy();
wallet.isDestroyed;            // true
wallet.getAccount('ethereum'); // throws WalletDestroyed
```

Signers already derived keep working until they are destroyed themselves.
