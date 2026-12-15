# Core concepts

What you need to know to use the library well. Terms are also in the
[glossary](../reference/glossary.md).

## Recovery phrase (BIP-39)

A wallet starts from a **recovery phrase** (mnemonic) of 12, 15, 18, 21 or
24 words. English is the default; `generateMnemonic`, `Wallet.create` and
`Wallet.fromMnemonic` also accept an explicit BIP-39 wordlist language.
The words encode random entropy (128 to 256 bits) plus a checksum, so a
typo is almost always detected by `validateMnemonic`.

The phrase is stretched (PBKDF2-HMAC-SHA512, 2 048 rounds) into a 64-byte
**seed**. This takes a noticeable moment on a phone, so `Wallet.fromMnemonic`
runs it on a background thread and returns a `Promise`.

### Passphrase ("25th word")

An optional BIP-39 passphrase changes the seed completely: the same phrase
with another passphrase is another wallet, with other addresses. There is no
"wrong passphrase" error, just a different (empty) wallet.

```ts
const wallet = await Wallet.fromMnemonic(phrase, { passphrase: 'correct horse' });
```

Losing the passphrase loses the funds. By default `WalletVault.saveWallet` does not
store it: pass `passphrase` to store it alongside the phrase, or ask the user
for it at each `unlockWallet()`.

## Hierarchical deterministic (HD) derivation

From one seed, the wallet derives a tree of key pairs. A **derivation path**
names a node in that tree:

```
m / 84' / 0' / 0' / 0 / 5
│   │     │    │    │   └─ address index
│   │     │    │    └───── change: 0 = receive, 1 = change (UTXO chains)
│   │     │    └────────── account
│   │     └─────────────── coin type (SLIP-44): 0 BTC, 60 ETH, 501 SOL…
│   └───────────────────── purpose: 44, 49, 84, 86
└───────────────────────── master key
```

A `'` marks a *hardened* segment. Paths accept `'`, `h` or `H` and are
returned with `'`. Segments must be plain decimal integers below 2³¹; depth
is limited to 255.

- secp256k1 chains (Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin,
  Ethereum, Tron, Cosmos) use
  **BIP-32**.
- Solana and Stellar use **SLIP-0010** ed25519, which only allows hardened
  segments.

### Default paths

You rarely write paths yourself: options `account`, `index` (and for UTXO
chains `addressType`, `change`, `network`) build the standard path. These
match MetaMask, Phantom, TronLink, Keplr, Freighter, Sparrow, Electrum,
Trezor and Ledger Live, so a phrase imported elsewhere shows the same
addresses.

| Chain | Default path | Notes |
|---|---|---|
| Bitcoin | `m/84'/0'/{account}'/{change}/{index}` | purpose 44 / 49 / 84 / 86 by address type |
| Litecoin | `m/84'/2'/{account}'/{change}/{index}` | no Taproot |
| Dogecoin | `m/44'/3'/{account}'/{change}/{index}` | legacy only |
| Dash | `m/44'/5'/{account}'/{change}/{index}` | legacy only |
| DigiByte | `m/84'/20'/{account}'/{change}/{index}` | purpose 44 / 49 / 84 by address type |
| Ravencoin | `m/44'/175'/{account}'/{change}/{index}` | legacy only |
| Testnets (UTXO) | coin type `1` | `network: 'testnet'` |
| Ethereum / EVM | `m/44'/60'/{account}'/0/{index}` | MetaMask layout |
| Tron | `m/44'/195'/{account}'/0/{index}` | TronLink layout |
| Cosmos SDK | `m/44'/{coinType}'/{account}'/0/{index}` | Keplr layout; coin type 118, or the preset's (60 for Injective/Evmos) |
| Solana | `m/44'/501'/{index}'/0'` | Phantom / Solflare / Backpack; `account` is ignored |
| Stellar | `m/44'/148'/{index}'` | SEP-0005 (Freighter, Lobstr, Ledger); `account` is ignored |

Pass `path` to override everything, for instance the `solana-keygen` /
Ledger layout `m/44'/501'/{index}'`, or a Ledger Live Ethereum path
`m/44'/60'/{index}'/0/0`:

```ts
wallet.getAccount('solana', { path: "m/44'/501'/0'" });
wallet.getAccount('ethereum', { path: "m/44'/60'/3'/0/0" });
```

## Address types (Bitcoin-like chains)

| `addressType` | Script | Purpose | Bitcoin | Litecoin | DigiByte | Dogecoin, Dash, Ravencoin |
|---|---|---|---|---|---|---|
| `legacy` | P2PKH | 44 | `1…` | `L…` | `D…` | `D…`, `X…`, `R…` |
| `nested-segwit` | P2SH-P2WPKH | 49 | `3…` | `M…` | `S…` | — |
| `segwit` (default BTC, LTC, DGB) | P2WPKH | 84 | `bc1q…` | `ltc1q…` | `dgb1q…` | — |
| `taproot` | P2TR | 86 | `bc1p…` | — | — | — |

Dogecoin, Dash and Ravencoin default to `legacy`. Asking for an unsupported combination throws
`UnsupportedAddressType`.

## One address for every EVM chain

`'ethereum'` covers Ethereum and every EVM chain (Polygon, Arbitrum,
Optimism, Base, BNB Chain, Avalanche C-Chain…). The address is the same
everywhere; the network is chosen by the transaction's `chainId` when you
sign.

## Accounts versus signers

| | `Account` | Signer (`EthereumSigner`, `UtxoSigner`, …) |
|---|---|---|
| What | address, public key, path | an object holding one private key |
| Secret? | no: display it, cache it, send it to your backend | yes: lives in Rust memory |
| Lifetime | a plain JS object | must be `destroy()`ed |
| Get it with | `wallet.getAccount()` | `wallet.getSigner()`, `importPrivateKey()`, `importKeystore()` |

## The memory model

Secrets never live in JavaScript unless you export them.

- `Wallet` and signers are thin wrappers around **opaque Rust objects**.
  The seed and keys sit in `Zeroizing` buffers in native memory.
- **`destroy()` wipes** them. Later calls throw `WalletDestroyed`. Public
  data (`address`, `publicKey`) stays readable on signers.
- Each signer holds **its own copy** of its key: destroying the wallet does
  not destroy signers derived from it, and destroying a signer does not
  touch the wallet.
- Secrets reach JavaScript only through explicit exports:
  `exportMnemonic`, `exportPrivateKey`, `exportKeypairJson` (Solana) and
  `exportKeystore` (encrypted). JavaScript strings cannot be wiped, so gate
  those behind authentication and drop the result quickly.

## Synchronous and asynchronous calls

Most calls are synchronous: derivation and signing are fast. Three
operations are slow by design and run on a **background thread**, returning
a `Promise`:

| Operation | Why it is slow |
|---|---|
| `Wallet.create`, `Wallet.fromMnemonic`, `WalletVault.unlockWallet` | BIP-39 seed stretching (PBKDF2) |
| `importKeystore` | scrypt or PBKDF2 key derivation |
| `EthereumSigner.exportKeystore` | scrypt (`standard`: ≈256 MiB, ~1 s) |

They accept an `AbortSignal` (`{ signal }`). Aborting rejects the promise
with `Aborted`; the native work may still finish in the background and its
result is dropped.

## No network, no storage, no logging

The core is pure computation. It does not:

- fetch balances, nonces, fees or UTXOs;
- broadcast transactions;
- write anything to disk (`WalletVault` stores through the `SecureStore`
  *you* pass in);
- log.

That keeps the security boundary small and lets you use any RPC provider,
indexer or backend.
