# API reference

Everything exported by `@ysnksy/react-native-wallet-core`. Guides explain
*how* to use these; this page lists *what* exists.

```ts
import { … } from '@ysnksy/react-native-wallet-core';
```

- [Mnemonics](#mnemonics)
- [Wallet](#wallet)
- [Single-key imports](#single-key-imports)
- [Signers](#signers): [common](#common-members) · [EthereumSigner](#ethereumsigner) · [UtxoSigner](#utxosigner) · [SolanaSigner](#solanasigner) · [TronSigner](#tronsigner) · [CosmosSigner](#cosmossigner) · [StellarSigner](#stellarsigner)
- [Chains and addresses](#chains-and-addresses)
- [Verification](#verification) · [Descriptors](#descriptors) · [SLIP-39](#slip-39)
- [Air-gapped QR signing](#air-gapped-qr-signing)
- [Subpath entry points](#subpath-entry-points): `/jest`, `/viem`, `/ethers`, `/solana-kit`, `/bitcoinjs`, `/airgap`, `/react` · `/native` (experimental)
- [Storage](#storage): [WalletVault](#walletvault) · [SecureStore](#securestore) · [adapters](#adapters)
- [Errors](#errors)
- [Low level](#low-level)
- [Types](#types)

---

## Mnemonics

### `generateMnemonic(words?: WordCount, language?: Bip39Language): string`

New BIP-39 phrase from OS randomness. `words`: 12 (default), 15, 18,
21 or 24. `language` defaults to `'english'`. Supported values are
`english`, `japanese`, `korean`, `spanish`,
`chinese-simplified`, `chinese-traditional`, `french`,
`italian`, `czech` and `portuguese`.

BIP-39 cautions that non-English phrases may not be accepted by other
wallets; keep English as the default unless the target wallet supports the
selected wordlist ([BIP-39](https://bitcoin.org/bip-39/)).
Throws `InvalidWordCount`, `InvalidArgument` (`words` not an
integer or an unsupported language), `RandomnessUnavailable`.

### `validateMnemonic(mnemonic: string, language?: Bip39Language): boolean`

`true` when the phrase is valid for the selected wordlist, including its
checksum. `language` defaults to `'english'`. Non-strings and unsupported
language values return `false`.

### `bip39Wordlist(language?: Bip39Language): readonly string[]`

The selected 2048-word BIP-39 list in index order. Defaults to English.
Each list is cached and frozen.

### `bip39EnglishWordlist(): readonly string[]`

The 2048 words of the English BIP-39 wordlist, in index order (`abandon` …
`zoo`): the list `generateMnemonic` draws from and `validateMnemonic`
accepts when the language is English. This is retained for compatibility;
use `bip39Wordlist` for another language.

---

## Wallet

HD wallet (BIP-32 / SLIP-0010) built from a recovery phrase. The constructor
is private: use the static factories.

### `Wallet.create(options?): Promise<Wallet>`

| Option | Type | Default |
|---|---|---|
| `words` | `WordCount` | `12` |
| `language` | `Bip39Language` | `'english'` |
| `passphrase` | `string` | none |
| `signal` | `AbortSignal` | none |

The phrase is generated and stretched in Rust, off the JS thread: it
reaches JavaScript only through `exportMnemonic()`. Throws
`InvalidWordCount`, `InvalidArgument` (`words` not an integer),
`RandomnessUnavailable`, `Aborted`.

### `Wallet.fromMnemonic(mnemonic, options?): Promise<Wallet>`

Restores from a phrase; whitespace, Unicode normalization and case are
normalized. Options: `language` (defaults to `'english'`),
`passphrase`, `signal`. Select the phrase's wordlist explicitly;
overlapping words can make automatic detection ambiguous. Throws
`InvalidMnemonic` (unknown word, bad checksum or wrong word count),
`InvalidArgument`, `Aborted`.

### `Wallet.fromSlip39(shares: string[], options?): Promise<Wallet>`

Restores from SLIP-39 shares, in any order. Options: `passphrase`,
`signal`. The wallet has no BIP-39 phrase. Throws `InvalidShare`,
`InvalidArgument` (`shares` not an array of strings), `Aborted`.

### `Wallet.createForShamirBackup(options?): Wallet`

New wallet from a random seed (`strength`: `128` (default) or `256` bits),
without a BIP-39 phrase, to back up with `splitSlip39`. Throws
`InvalidArgument`, `RandomnessUnavailable`.

### Properties

| | Type | |
|---|---|---|
| `fingerprint` | `string` | BIP-32 master key fingerprint, 8 hex chars |
| `isDestroyed` | `boolean` | |
| `mnemonicLanguage` | `Bip39Language` `| undefined` | phrase wordlist; undefined for SLIP-39 wallets |

### `getAccount<C extends Chain>(chain: C, options?: DeriveOptionsFor<C>): Account`

Public data of one account. See [`DeriveOptions`](#deriveoptions),
[`UtxoDeriveOptions`](#utxoderiveoptions) and
[`CosmosDeriveOptions`](#cosmosderiveoptions).

### `getAccounts<C extends Chain>(chain: C, count: number, options?: AccountsOptions<C>): Account[]`

`count` consecutive accounts (`0 ≤ count ≤ 1000`) from `startIndex`
(default 0). Options are those of `getAccount` without `index` and `path`,
plus `startIndex`.

### `getSigner<C extends Chain>(chain: C, options?: DeriveOptionsFor<C>): SignerFor<C>`

Signer holding the key of one account: `EthereumSigner`, `UtxoSigner`,
`SolanaSigner`, `TronSigner`, `CosmosSigner` or `StellarSigner`. Destroy it after use.

### `exportMnemonic(): string`

The recovery phrase. Throws `MnemonicUnavailable`, `WalletDestroyed`.

### `exportXpub(chain: UtxoChain, options?: XpubOptions): string`

Account-level extended public key with its SLIP-132 prefix.

| Option | Type | Default |
|---|---|---|
| `account` | `number` | `0` |
| `addressType` | `AddressType` | chain default |
| `network` | `Network` | `'mainnet'` |

### `exportXpubAtPath(path: string): string`

`xpub` / `tpub` at an arbitrary secp256k1 path.

### `previewPsbt(psbt: string, options: { chain: UtxoChain; network?: Network }): SigningPreview`

Read-only view of every PSBT output, using the same chain and network
parameters as `signPsbt`. It includes input amount sources. Before signing,
a fee is included only when every input has a matching previous transaction;
`witness_utxo` amounts are unverified, including for Taproot. The preview
does not determine which outputs are change; compare change with the wallet's
own descriptor.

### `signPsbt(psbt: string, options: WalletSignPsbtOptions): SignedPsbt`

Signs every input of a base64 PSBT that belongs to this wallet (by master
fingerprint and BIP-32 path), for the chain the options name. Options
(`chain` or `allowAnyCoinType` is required, not both; `InvalidArgument`
otherwise):

- `finalize` (default `true`).
- `trustWitnessUtxo` (default `false`): SegWit v0 inputs (P2WPKH,
  P2SH-P2WPKH, P2WSH) with only a `witness_utxo` are refused
  (`InvalidPsbt`), since that amount is unverified. Set it only for a PSBT
  creator you trust. Taproot and legacy inputs are unaffected.
- `chain` and `network`: sign only with keys whose origin is
  `m/{44,49,84,86,48,87}'/{coin type}'/…` for that chain (`network` defaults to
  `'mainnet'`; testnet is coin type 1). A PSBT carries no chain marker, so
  without this scope one shown as a Litecoin payment could spend the same
  seed's Bitcoin. `network` alone throws `InvalidArgument`.
- `allowAnyCoinType: true`: instead of `chain`, any key under the wallet's
  fingerprint may sign, whatever its coin type. Only for a PSBT whose
  creator you trust.

The virtual transaction of a BIP-322 message proof (`to_sign`) is refused
with `InvalidPsbt`: use `signMessage`. The guard matches a transaction with
exactly one output, of value 0, whose script starts with `OP_RETURN`, and
refuses it unless input 0 carries its full previous transaction
(`non_witness_utxo`, whose txid is the outpoint's) with a value above 0 at
that index; with version 0 it is always refused. This also stops a proof of
funds that hides the attacker's `to_spend` at input 0 and your UTXO at a
later input. A genuine burn-to-fees transaction therefore needs input 0's
full previous transaction: `witness_utxo` alone is refused. It is a
best-effort shape check, not a proof that no PSBT can double as a message
signature: show the user what they sign.

Bounds (`InvalidPsbt`, also thrown by `previewPsbt`): more than 100 000
entries, key-value pairs and map separators, over all the maps ("PSBT has
too many entries", counted before parsing), an unsigned transaction above
400 000 weight units or with more inputs and outputs than fit in them
("transaction too large"), a duplicate input outpoint, more than 20 key origins on one input, or more
than 1024 key origins under the wallet's fingerprint in the whole PSBT
("too many key origins") are refused; origin paths deeper than 16 levels
are skipped.

`signPsbt` also refuses a PSBT whose scripts take more than
2 MiB of Miniscript parsing in one call ("PSBT scripts exceed the work one
signing call does"): each witness script and Taproot leaf is parsed once
per input, and each finalized input's witness script or TapScript leaves
once more by its finalizer. The same refusal applies past 8192 Taproot
leaf commitments checked in one call: a leaf is checked once per input,
and only when one of our keys may sign it (a key-path spend checks none).
Finalizing P2WSH and Taproot script-path inputs also refuses more than
8192 signature checks, or 128 MiB hashed for their sighashes, in one call
("PSBT signatures exceed the work one signing call does"): the checks are
counted from the scripts (a repeated key counts each time, a multisig
counts its keys), not the signatures supplied. Large consolidations, Taproot
multisig ones from about 730 inputs, can exceed it even when the call adds
only one cosigner's signature: sign them with `{ finalize: false }`. Finalizing such an input also refuses a PSBT
any of whose inputs spends an output whose script exceeds 10,000 bytes.

Signing a Taproot input draws BIP-340 auxiliary randomness and may throw
`RandomnessUnavailable`. The `/jest` mock ignores
`trustWitnessUtxo`, `chain` and `network`.

### `exportDescriptors(chain: UtxoChain, options?): Descriptors`

`{ receive, change, multipath }` output descriptors with key origin and
checksum. Options: `account`, `addressType`, `network`.

### `exportMultisigKey(chain: UtxoChain, options?): string`

BIP-48 P2WSH cosigner key `[fingerprint/48'/coin'/account'/2']xpub…` by
default, or BIP-87 Taproot key `[fingerprint/87'/coin'/account']xpub…` with
`scriptType: 'taproot'`. Options: `account`, `network`, `scriptType`.

### `splitSlip39(options?): Promise<string[][]>`

SLIP-39 shares of the seed, one array per group, computed off the JS
thread (PBKDF2: up to millions of rounds with a high `iterationExponent`).
Options: `groups`
(`{ threshold, count }[]`, 1 to 16 groups, each `count` 1 to 16 and
`threshold` 1 to `count`, default one 2-of-3 group; a group with threshold 1 must have
count 1), `groupThreshold` (1 to `groups.length`, default 1),
`passphrase`, `iterationExponent` (0 to 9, default 1), `signal`.
Throws `InvalidShare`, `InvalidArgument`, `RandomnessUnavailable`, `Aborted`. Restoring refuses shares with an
exponent above 9 or a value above 512 bits (`InvalidShare`).

### BIP-85

| Method | Returns |
|---|---|
| `deriveBip85Mnemonic(index, words = 12, language = 'english')` | child BIP-39 phrase in the selected language |
| `deriveBip85Hex(index, bytes = 32)` | hex entropy, 16 to 64 bytes |
| `deriveBip85Wif(index)` | WIF (Bitcoin Core `sethdseed`) |
| `deriveBip85Xprv(index)` | child master `xprv` |

### `destroy(): void`

Wipes the seed and phrase from native memory. Later calls throw
`WalletDestroyed`. Signers already derived are not affected.

`Wallet` and every signer also implement `[Symbol.dispose]()` (the same
as `destroy()`), so `using wallet = await Wallet.fromMnemonic(…)` wipes it
at the end of the block, where the runtime defines `Symbol.dispose`
(Hermes may not: call `destroy()` there). The native handle itself is
released by the garbage collector.

---

## Single-key imports

### `importPrivateKey<C extends Chain>(chain: C, privateKey: string, options?): SignerFor<C>`

| Chain | Format | Options |
|---|---|---|
| `ethereum`, `tron` | 64 hex chars, `0x` optional | — |
| `solana` | base58 64-byte keypair, base58 32-byte secret, or JSON byte array | — |
| `bitcoin`, `litecoin`, `dogecoin`, `dash`, `digibyte`, `ravencoin` | WIF | `ImportUtxoKeyOptions`: `addressType` (chain default), `network` (`'mainnet'`) |
| `cosmos` | 64 hex chars, `0x` optional | `ImportCosmosKeyOptions`: `chainId`, `prefix`, `keyType` (as [`CosmosDeriveOptions`](#cosmosderiveoptions)) |
| `stellar` | `S…` secret seed (StrKey) | — |

Throws `InvalidKey`, `InvalidArgument`, `UnsupportedAddressType`.

### `importKeystore(json: string, password: string, options?: AsyncOptions): Promise<EthereumSigner>`

Web3 Secret Storage v3 keystore. Runs off the JS thread. Throws
`InvalidKeystore`, `WrongPassword`, `Aborted`.

---

## Signers

### Common members

All five signer classes share:

| Member | Type | |
|---|---|---|
| `chain` | `Chain` | |
| `path` | `string \| undefined` | derivation path; `undefined` for imported keys |
| `address` | `string` | still readable after `destroy()` |
| `publicKey` | `string` | hex: 33-byte compressed secp256k1, or 32-byte ed25519 |
| `isDestroyed` | `boolean` | |
| `toAccount()` | `Account` | no `path` for imported keys |
| `exportPrivateKey()` | `string` | format per chain |
| `destroy()` | `void` | wipes the key; signing and export then throw `WalletDestroyed` |

Constructors are internal: get signers from `Wallet.getSigner`,
`importPrivateKey` or `importKeystore`.

### `EthereumSigner`

| Method | Returns | |
|---|---|---|
| `exportPrivateKey()` | `string` | `0x`-hex |
| `exportKeystore(password, options?)` | `Promise<string>` | Web3 v3 JSON; `options.strength`: `'standard'` (default) or `'light'`; `options.signal` |
| `previewTransaction(tx: EvmTransactionRequest)` | `SigningPreview` | recipient, value, chain, fees and unknown calldata are identified before signing |
| `signTransaction(tx: EvmTransactionRequest)` | `SignedEvmTransaction` | EIP-1559 (default), legacy EIP-155 (`type: 'legacy'`), EIP-2930 (`'eip2930'`), EIP-7702 (`'eip7702'`) |
| `previewAuthorization(request: AuthorizationRequest)` | `SigningPreview` | delegate marked `high-risk`; chain ID 0 is called out |
| `signAuthorization(request: AuthorizationRequest)` | `SignedAuthorization` | EIP-7702 authorization `{ chainId, address, nonce, yParity, r, s }`; a missing `chainId` throws `InvalidArgument` (never defaults to 0, which authorizes on every chain) |
| `previewMessage(message: MessageInput)` | `SigningPreview` | EIP-191 text or bytes; invisible controls are escaped |
| `signMessage(message: MessageInput)` | `string` | EIP-191 `personal_sign`, 65-byte `0x`-hex |
| `previewTypedData(typedData: string \| object)` | `SigningPreview` | EIP-712 domain, primary type, message and digest; action is `unknown` until the app interprets its schema |
| `signTypedData(typedData: string \| object)` | `string` | EIP-712 `eth_signTypedData_v4`, 65-byte `0x`-hex |

### `UtxoSigner`

| Member | Type | |
|---|---|---|
| `network` | `Network` | |
| `addressType` | `AddressType` | |
| `toAccount()` | `Account` | includes `addressType` and `network` |
| `exportPrivateKey()` | `string` | WIF. With the account's xpub (`exportXpub`, `exportDescriptors`), a child key reveals every key of the account: never share both |
| `previewPsbt(psbt)` | `SigningPreview` | every input and output; fee only when all inputs have matching previous transactions |
| `signPsbt(psbt, options?)` | `SignedPsbt` | signs the inputs paying to this key (P2PKH, P2WPKH, P2SH-P2WPKH, Taproot key path); never a P2WSH or Taproot script-path (Miniscript, multisig) input: sign those with `Wallet.signPsbt`; same options and `InvalidPsbt` refusals as [`Wallet.signPsbt`](#signpsbtpsbt-string-options-walletsignpsbtoptions-signedpsbt), but no scope is required (`chain`/`network`, if given, must match this signer) |
| `previewMessage(message, options?)` | `SigningPreview` | BIP-322 or legacy message; invisible controls are escaped |
| `signMessage(message, options?)` | `string` | base64; `options.format`: `'bip322'` (Bitcoin default) or `'legacy'` (default on the other UTXO chains); throws `UnsupportedAddressType` for `'bip322'` outside Bitcoin and `'legacy'` on Taproot |

### `SolanaSigner`

| Method | Returns | |
|---|---|---|
| `exportPrivateKey()` | `string` | base58 64-byte keypair (Phantom) |
| `exportKeypairJson()` | `string` | JSON byte array (solana-keygen) |
| `previewTransaction(transaction: string)` | `SigningPreview` | System Program transfers decoded; other instructions and unresolved lookups marked unknown |
| `signTransaction(transaction: string)` | `SignedSolanaTransaction` | base64 wire-format, legacy or v0 |
| `previewMessage(message: MessageInput)` | `SigningPreview` | message bytes with invisible controls escaped |
| `signMessage(message: MessageInput)` | `string` | base58 signature; refuses transaction bytes |

### `TronSigner`

| Method | Returns | |
|---|---|---|
| `exportPrivateKey()` | `string` | 64 hex, no prefix |
| `previewTransaction(rawDataHex: string)` | `SigningPreview` | TRX transfers and `TriggerSmartContract` calls (sender, contract, call value, selector) decoded; other contract types marked unknown |
| `signTransaction(rawDataHex: string)` | `SignedTronTransaction` | txid recomputed |
| `previewMessage(message: MessageInput)` | `SigningPreview` | TIP-191 message with invisible controls escaped |
| `signMessage(message: MessageInput)` | `string` | TIP-191 (`signMessageV2`) |

### `CosmosSigner`

| Member | Returns | |
|---|---|---|
| `prefix` | `string` | bech32 prefix of `address` |
| `keyType` | `CosmosKeyType` | `'secp256k1'` or `'eth_secp256k1'` |
| `exportPrivateKey()` | `string` | 64 hex, no prefix |
| `previewDirect(request: CosmosDirectRequest)` | `SigningPreview` | bank, staking, rewards and IBC messages decoded; authz and fee grants `high-risk`; others unknown |
| `signDirect(request: CosmosDirectRequest)` | `SignedCosmosDirect` | `SIGN_MODE_DIRECT`; checks both parts first |
| `previewAmino(signDoc: string \| object)` | `SigningPreview` | amino `StdSignDoc` |
| `signAmino(signDoc: string \| object)` | `string` | base64 `r ‖ s` over the canonical JSON |
| `previewMessage(message: MessageInput)` | `SigningPreview` | message with invisible controls escaped |
| `signMessage(message: MessageInput)` | `string` | ADR-036 (Keplr `signArbitrary`), base64 `r ‖ s` |

```ts
interface CosmosDirectRequest {
  bodyBytes: Uint8Array;     // TxBody
  authInfoBytes: Uint8Array; // AuthInfo
  chainId: string;
  accountNumber: number | bigint;
}
interface SignedCosmosDirect {
  signature: string; // base64, TxRaw.signatures[0]
  txRaw: string;     // base64 TxRaw: tx_bytes to broadcast
}
```

See [Cosmos SDK](../chains/cosmos.md).

### `StellarSigner`

| Method | Returns | |
|---|---|---|
| `exportPrivateKey()` | `string` | `S…` secret seed |
| `previewTransaction(envelope: string, options: StellarNetworkOptions)` | `SigningPreview` | every classic operation decoded; account merges and signer, weight, threshold or flag changes are `high-risk`; `payloadHash` is the transaction hash |
| `signTransaction(envelope: string, options: StellarNetworkOptions)` | `SignedStellarTransaction` | base64 `TransactionEnvelope` (v1 or fee-bump); the signature is appended once after those present; Soroban and v0 envelopes throw `InvalidTransaction` |
| `previewMessage(message: MessageInput)` | `SigningPreview` | SEP-53 message with invisible controls escaped |
| `signMessage(message: MessageInput)` | `string` | SEP-53, base64 |

`StellarNetworkOptions` is `{ network: StellarNetwork }` (`'public'`,
`'testnet'`, `'futurenet'`) or `{ networkPassphrase: string }`: exactly one,
else `InvalidArgument`. `STELLAR_NETWORKS: Readonly<Record<StellarNetwork,
string>>` holds the three passphrases.

### `Signer`, `SignerFor<C>`

`Signer` is the union of the five classes. `SignerFor<'ethereum'>` is
`EthereumSigner`, `SignerFor<'solana'>` is `SolanaSigner`,
`SignerFor<'tron'>` is `TronSigner`, `SignerFor<'cosmos'>` is
`CosmosSigner`, `SignerFor<'stellar'>` is `StellarSigner`, and UTXO
chains give `UtxoSigner`.

---

## Chains and addresses

### `CHAINS: readonly Chain[]`

`['bitcoin', 'litecoin', 'dogecoin', 'dash', 'digibyte', 'ravencoin', 'ethereum', 'solana', 'tron', 'cosmos', 'stellar']`.

### `COSMOS_NETWORKS: readonly CosmosNetwork[]`, `getCosmosNetwork(chainId: string): CosmosNetwork | undefined`

Presets of Cosmos SDK networks, frozen:

```ts
interface CosmosNetwork {
  chainId: string;      // 'osmosis-1'
  name: string;
  prefix: string;       // bech32 account prefix
  coinType: number;     // SLIP-44, of the default path
  keyType: CosmosKeyType;
  denom: string;        // staking denomination, e.g. 'uosmo'
  decimals: number;
}
type CosmosKeyType = 'secp256k1' | 'eth_secp256k1';
```

### `isValidAddress(chain: Chain, address: string, options?: IsValidAddressOptions): boolean`

Checksum included. `options.network` (default `'mainnet'`) only matters for
UTXO chains; the positional form `isValidAddress(chain, address, network)`
is deprecated and removed in the next major release. EVM: all-lowercase and all-uppercase accepted, mixed case must be a
correct EIP-55 checksum. Solana: base58 of 32 bytes (PDAs accepted). Stellar: a `G…` account or `M…` muxed account, canonical StrKey with its CRC16 checksum. Base58 input is length-bounded before decoding (Solana 44 characters, Tron 35, UTXO 50), so an overlong string is `false`. Returns
`false` for a non-string address (checked first, before the chain);
throws `InvalidArgument` for an unknown chain, or an unknown network on a
UTXO chain. Cosmos: lowercase bech32 of 20 or 32 bytes; `options.prefix`
requires that prefix, otherwise only the prefixes of `COSMOS_NETWORKS` are
accepted.

`options.chainId` (EVM only, `number | bigint`): on a network whose
`EVM_NETWORKS` entry has `checksum: 'eip1191'` (Rootstock 30 and 31), a
mixed-case address may also carry that chain's EIP-1191 checksum. Other
chain ids change nothing. Throws `InvalidArgument` if it is not a
non-negative 64-bit integer.

### `toChecksumAddress(address: string, options?: ToChecksumAddressOptions): string`

The mixed-case form of an EVM address, to display it: EIP-55 by default,
the chain's EIP-1191 checksum when `options.chainId` is an EIP-1191
network (Rootstock). An EIP-55 input is converted on those networks.
Throws `InvalidAddress` for a malformed address or a wrong mixed case,
`InvalidArgument` for a non-string address or an invalid `chainId`.

`signTransaction` and `previewTransaction` accept that chain's EIP-1191
checksum in the transaction's own addresses when its `chainId` is 30 or 31.

```ts
toChecksumAddress('0x5aaeb6053f3e94c9b9a09f33669435e7ef1beaed');
// '0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed'
toChecksumAddress('0x5aaeb6053f3e94c9b9a09f33669435e7ef1beaed', { chainId: 30 });
// '0x5aaEB6053f3e94c9b9a09f33669435E7ef1bEAeD'
```

### `parseAddress(address: string): AddressMatch[]`

Every chain, network and output kind a pasted or scanned address is valid
on, with the same checks as `isValidAddress`. Never throws: an invalid
address, an empty string or a non-string gives `[]`.

```ts
interface AddressMatch {
  chain: Chain;
  kind: AddressKind;
  network?: Network; // UTXO chains only
  prefix?: string;   // cosmos only
}
```

| `AddressKind` | Chains | Address |
|---|---|---|
| `'p2pkh'` | UTXO | Pay to public key hash (`1…`, `L…`, `D…`) |
| `'p2sh'` | UTXO | Pay to script hash (`3…`, `M…`): nested SegWit or multisig, the address cannot tell |
| `'p2wpkh'` | UTXO | SegWit v0 key hash (`bc1q…`, `ltc1q…`) |
| `'p2wsh'` | UTXO | SegWit v0 script hash (`bc1q…`, longer) |
| `'p2tr'` | Bitcoin | Taproot (`bc1p…`) |
| `'evm'` | Ethereum | `0x…` |
| `'solana'` | Solana | base58 public key |
| `'tron'` | Tron | `T…` |
| `'cosmos'` | Cosmos | bech32 with a prefix of `COSMOS_NETWORKS` (`cosmos1…`, `osmo1…`) |
| `'stellar'` | Stellar | `G…` account or `M…` muxed account |

- Results follow the order of `CHAINS`, mainnet before testnet.
- Several results are possible: a Bitcoin `3…` address is also a valid
  Litecoin address (Litecoin still accepts its old P2SH version). When
  there is more than one match, ask the user which chain they mean.
- Leading and trailing whitespace (spaces, newlines) is ignored; whitespace
  inside the address gives `[]`. Upper-case bech32 (QR codes) is accepted.
- Mixed-case EVM addresses with a wrong EIP-55 checksum give `[]`.
- Payment URIs are not parsed: `bitcoin:bc1q…?amount=1` (BIP-21) and
  `ethereum:0x…` (EIP-681) give `[]`.

### `EVM_NETWORKS: readonly EvmNetwork[]`, `getEvmNetwork(chainId: number | bigint): EvmNetwork | undefined`

Known EVM networks (mainnets and main testnets), sorted by chain id, to
name a `chainId` and its currency in a UI. Informational only: signing is
never restricted to this list, and an unknown chain id gives `undefined`,
not an error. The list holds no RPC endpoint (the core never touches the
network).

```ts
interface EvmNetwork {
  chainId: number;
  name: string;                 // 'Polygon', 'Arbitrum One'…
  nativeCurrency: { symbol: string; decimals: number };
  testnet: boolean;
  checksum: 'eip55' | 'eip1191'; // eip1191: Rootstock (30, 31)
}

getEvmNetwork(137)?.nativeCurrency.symbol; // 'POL'
```

Adding a network to the list is a `feat`; changing or removing an entry
follows the versioning policy like any public value.

---

## Storage

### `WalletVault`

```ts
new WalletVault(store: SecureStore, options?: { namespace?: string })
```

`namespace` defaults to `'wallet-core'`, matches `[A-Za-z0-9._-]{1,64}`
and has no `wallet` segment (`a.wallet.b` would share keys with another
namespace).

An id holds either a recovery phrase or a single private key
(`VaultItemKind`: `'mnemonic'` | `'privateKey'`). Reading it as the other
kind throws `InvalidArgument`.

| Method | Returns | |
|---|---|---|
| `saveWallet(id, mnemonic, options?)` | `Promise<void>` | `options.requireAuthentication` (boolean, default `true`; any other value throws `InvalidArgument`), `options.passphrase`, `options.language` |
| `unlockWallet(id, options?)` | `Promise<Wallet>` | `options.prompt`, `options.passphrase`, `options.signal`, optional `options.language` override |
| `revealMnemonic(id, options?)` | `Promise<string>` | `options.prompt` |
| `saveSigner(id, signer, options?)` | `Promise<void>` | stores the signer's private key; `options.requireAuthentication` (boolean, default `true`; any other value throws `InvalidArgument`) |
| `unlockSigner(id, options?)` | `Promise<Signer>` | `options.prompt`; same chain, network and address type as the saved signer |
| `revealPrivateKey(id, options?)` | `Promise<string>` | `options.prompt`; the format `importPrivateKey` accepts |
| `kind(id)` | `Promise<VaultItemKind \| null>` | never prompts; `null` when absent |
| `has(id)` | `Promise<boolean>` | never prompts |
| `list()` | `Promise<string[]>` | never prompts |
| `remove(id)` | `Promise<void>` | no-op when absent |

`save` and `unlock` are deprecated aliases of `saveWallet` and
`unlockWallet`, removed in the next major release.

Ids match `[A-Za-z0-9._-]{1,64}`.

### `SecureStore`

```ts
interface SecureStore {
  set(key: string, value: string, options: { requireAuthentication: boolean }): Promise<void>;
  get(key: string, options?: { prompt?: AuthenticationPrompt }): Promise<string | null>;
  has(key: string): Promise<boolean>; // must not prompt
  remove(key: string): Promise<void>;
}

interface AuthenticationPrompt {
  title?: string;
  subtitle?: string;
  description?: string;
  cancel?: string; // Android
}
```

### Adapters

#### `createKeychainStore(keychain: KeychainModule, options?: KeychainStoreOptions): SecureStore`

For `react-native-keychain` v10+. Options: `accessControl`
(`'biometryOrPasscode'` default, `'biometryCurrentSetOrPasscode'`,
`'passcode'`), `requireSecureHardware` (Android, default `true`; pass
`false` on emulators). On Android, `'passcode'` and
`'biometryCurrentSetOrPasscode'` throw `InvalidArgument` (react-native-keychain
cannot enforce them per read): use `createHardwareStore`.

#### `createExpoSecureStore(store: ExpoSecureStoreModule, options?: CreateExpoSecureStoreOptions): SecureStore`

For `expo-secure-store` (Expo SDK 58+, as the rest of the package). Options: `service` (default
`'wallet-core'`), `savePrompt` (default `'Confirm to save your wallet'`).
Items written by 1.3.0 and earlier are still read and move to the current
internal layout on their next write: see
[Secure storage](../guides/secure-storage.md#createexposecurestore-expo).

#### `createHardwareStore(options?: HardwareStoreOptions): SecureStore`

Values encrypted by a per-item key in the Secure Enclave (iOS) or the
Android Keystore (StrongBox, else TEE). Options: `authentication`
(`'biometry'` default, invalidated by a biometric enrollment;
`'biometryOrPasscode'`), `requireStrongBox` (Android, default `false`:
reject `HardwareUnavailable` instead of falling back to the TEE),
`allowSoftwareKeystore` (Android, default `false`: accept a
software-backed Keystore; development and tests only). Throws
`InvalidArgument` when one of these options has an invalid value; other
keys are ignored. `set` rejects `InvalidArgument` unless
`requireAuthentication` is a boolean: a missing value is refused, never
read as `false`. Its operations (`set`, `get`, `has`, `remove`) reject
`HardwareUnavailable` when the native module or the Secure Enclave is
missing. See
[Secure storage](../guides/secure-storage.md#createhardwarestore-secure-enclave--android-keystore).

#### `isHardwareStoreAvailable(): Promise<{ available: boolean; level: HardwareSecurityLevel }>`

`level`: `'secure-enclave'`, `'strongbox'`, `'tee'` or `'none'`
(`available` is `false` only for `'none'`). Never rejects.

#### `createMemoryStore(): SecureStore`

Unencrypted, in-memory. Tests only.

---

## Verification

| Function | Returns | |
|---|---|---|
| `verifyMessage(chain, address, message, signature, options?)` | `boolean` | any chain (Stellar: SEP-53, base64, `G…` or `M…`); `false` for malformed signatures; throws `InvalidAddress` for a malformed UTXO or Cosmos address; Cosmos (ADR-036) needs `options.publicKey` (hex or base64; `InvalidKey` if it is not a compressed curve point) and takes `options.keyType`; `false` for Cosmos data over 1 MiB |
| `verifyUtxoMessage(chain, address, message, signature, options?)` | `UtxoVerification` | `{ status: 'valid', lockTime, sequence }`, `'invalid'` or `'inconclusive'`; throws `InvalidSignature` for an unprefixed signature that is not base64 (a `smp…`/`ful…` one with a bad body gives `'invalid'`) |
| `recoverMessageSigner('ethereum' \| 'tron', message, signature)` | `string` | address |
| `recoverTypedDataSigner(typedData, signature)` | `string` | address |
| `recoverTransactionSigner(rawTransaction)` | `{ from, hash }` | legacy, EIP-2930, EIP-1559, EIP-7702 (not CIP-64; EIP-4844 is refused by its type byte before decoding: `InvalidTransaction`, "unsupported transaction type") |
| `recoverAuthorizationSigner(authorization)` | `string` | EIP-7702 authority |

## Air-gapped QR signing

These exports are available from `/airgap`, which keeps the BC-UR
dependencies out of apps that do not use QR signing.

| Export | Purpose |
|---|---|
| `encodeCryptoPsbtUr(psbtBase64, options?)` | Animated `crypto-psbt` encoder |
| `new AirGapQrDecoder(type, options?)` | Incremental, bounded decoder for `crypto-psbt`, `crypto-account`, `crypto-hdkey` or `eth-signature`; `receivePart(frame)` returns state and progress; `result()` returns the completed `{ type, cbor }` |
| `decodeCryptoPsbtUrPayload(payload)` | Completed `crypto-psbt` CBOR payload to base64 PSBT |
| `decodeCryptoAccountUrPayload(payload)` | Public `crypto-account` to master fingerprint and output descriptors; rejects private keys |
| `decodeCryptoHdKeyUrPayload(payload)` | Public `crypto-hdkey` to extended key, origin path and fingerprint |
| `createEip4527SignRequest(options)` | Build a request encoder and UUID for EVM transaction, EIP-712 or message bytes |
| `decodeEip4527SignatureUrPayload(payload, requestId)` | Decode a 65-byte signature and require the original request UUID |

Types:

| Type | Shape |
|---|---|
| `AirGapUrType` | `'crypto-psbt' \| 'crypto-account' \| 'crypto-hdkey' \| 'eth-signature'` |
| `AirGapUrPayload` | `{ type: AirGapUrType; cbor: Uint8Array }`: the payload after fountain decoding |
| `AirGapQrScanState` | `'collecting' \| 'complete' \| 'error'` |
| `AirGapQrScanProgress` | `{ state, progress, receivedParts, expectedParts, type?, error? }`, returned by `receivePart` |
| `AirGapQrDecoderOptions` | `maxMessageBytes?` (2 MiB, at most 16 MiB), `maxParts?` (1,000, at most 50,000), `maxFrames?` (10,000, at most 100,000) |
| `AirGapQrEncoderOptions` | `maxFragmentLength?`: bytes per fountain fragment, an integer from 50 to 500 (200) |
| `ImportedCryptoAccount` | `{ masterFingerprint, outputDescriptors }`: fingerprint as 8 lowercase hex, watch-only descriptors |
| `ImportedCryptoHdKey` | `{ extendedPublicKey, derivationPath, masterFingerprint }` |
| `Eip4527DataType` | `'transaction' \| 'typed-data' \| 'personal-message' \| 'typed-transaction'` |
| `Eip4527SignRequestOptions` | `AirGapQrEncoderOptions` plus `signData: Uint8Array`, `dataType`, `chainId`, `derivationPath`, `masterFingerprint`, and optional `address`, `origin` (at most 256 characters), `requestId` (a UUID, checked when given, generated when omitted and platform crypto exists); `signData` is at most 1 MiB |
| `ImportedEip4527Signature` | `{ requestId, signature }`: `signature` is 65 bytes, `r \|\| s \|\| v` |

`AirGapQrEncoder.nextPart()` can run continuously for QR animation;
`encodeWhole()` returns the finite source sequence; `fragmentsLength` and
`messageLength` give its size. `AirGapQrDecoder` also has `isComplete` and
`isError`; `receivePart` refuses frames over 8,192 characters, and `result()`
throws `InvalidArgument` until the scan is complete. QR camera/rendering and
signature verification remain application responsibilities. See
[Air-gapped signing](../guides/air-gapped-signing.md).

## Descriptors

| Function | Returns | |
|---|---|---|
| `multisigDescriptor(threshold, keys, options?)` | `string` | P2WSH `wsh(sortedmulti(…))#checksum` by default; Taproot `tr(NUMS,multi_a(…))#checksum` with `scriptType: 'taproot'`; `sorted` defaults to `true` |
| `descriptorAddress(chain, descriptor, options?)` | `string` | `index`, `change`, `network` |
| `descriptorChecksum(descriptor)` | `string` | descriptor with its BIP-380 checksum |

## SLIP-39

`validateSlip39Share(share: string): boolean`: words, length and checksum
of one share. See also `Wallet.fromSlip39`, `splitSlip39`.

## Initialization

`initialize(wasm?: CoreModuleSource): Promise<void>`: no-op on React
Native; on web and Node, loads the WebAssembly core (a URL, a path, bytes
or a compiled `WebAssembly.Module`) and must resolve before any other call.
`uniffiInitAsync` is a deprecated alias.

## Subpath entry points

### `@ysnksy/react-native-wallet-core/react`

Optional React integration, not loaded by the package root:

- `WalletProvider(props: Readonly<WalletProviderProps>): React.JSX.Element`
- `useWallet(): WalletSession`; throws if called outside a `WalletProvider`.
- `WalletStatus = 'locked' | 'loading' | 'unlocked'`
- `WalletProviderProps`: `vault: WalletVault`, `walletId: string`,
  `children: ReactNode`.
- `WalletSession`:
  - `status: WalletStatus`
  - `accounts: readonly Account[]`
  - `createWallet(options?: CreateWalletOptions): Promise<string>`
  - `restoreWallet(mnemonic: string, options?: ImportWalletOptions): Promise<void>`
  - `unlockWallet(options?: UnlockWalletOptions): Promise<void>`
  - `saveWallet(options?: SaveWalletOptions): Promise<void>`
  - `lock(): void`
  - `withWallet<T>(callback: (wallet: Wallet) => T): T`
- Re-exports: `Account`, `CreateWalletOptions`, `ImportWalletOptions`,
  `SaveWalletOptions`, `UnlockWalletOptions`, `Wallet` and `WalletVault`.

Option keys:

| Options type | Keys and defaults |
|---|---|
| `CreateWalletOptions` | `words?: WordCount` (12); `language?: Bip39Language` (`'english'`); `passphrase?: string`; `signal?: AbortSignal` |
| `ImportWalletOptions` | `language?: Bip39Language` (`'english'`); `passphrase?: string`; `signal?: AbortSignal` |
| `UnlockWalletOptions` | All `ImportWalletOptions` keys, plus `prompt?: AuthenticationPrompt` (`title?`, `subtitle?`, `description?`, `cancel?`) |
| `SaveWalletOptions` | `requireAuthentication?: boolean` (`true`); `passphrase?: string`; `language?: Bip39Language` (`'english'`) |

The provider keeps its native wallet handle in a ref. `createWallet()`
returns the phrase for the app's backup flow; call `saveWallet()` only after
that flow confirms the backup. If a BIP-39 passphrase was used to create or
restore the wallet, pass the same passphrase to `saveWallet()`; it is checked
against the active wallet. The provider does not cache it. `lock()` destroys
the provider-owned wallet, but cannot
revoke a wallet or signer retained from `withWallet()`. Call `lock()` before
creating, restoring or unlocking another wallet. Changing the provider's
`vault` or `walletId`, unmounting it, or hiding it in an
`<Activity mode="hidden">` locks and destroys its active wallet, and
`status` becomes `'locked'`. Keep `vault` at a stable identity (module level
or memoized): a new object locks the wallet.

Session errors (besides those of `Wallet`, `WalletVault` and the store):

| Method | Code | When |
|---|---|---|
| `createWallet`, `restoreWallet`, `unlockWallet` | `InvalidArgument` | a wallet is active (call `lock()` first), or another of these operations is in progress |
| `createWallet`, `restoreWallet`, `unlockWallet` | `Aborted` | `lock()`, an unmount or a `vault`/`walletId` change superseded the operation; the wallet it produced is destroyed |
| `saveWallet` | `WalletDestroyed` | no wallet is active |
| `saveWallet` | `InvalidArgument` | the wallet was unlocked from the vault or is already saved; a save is in progress; the BIP-39 passphrase or `language` does not match the wallet |
| `saveWallet` | `Aborted` | the `vault`/`walletId` props changed before the provider locked, or `lock()` or an unmount happened while the BIP-39 passphrase was being verified; nothing is stored |
| `withWallet` | `WalletDestroyed` | no wallet is active |

`lock()` does not cancel a store write already in progress: the phrase is
then saved under the id the wallet was opened for.

| Import | Exports | Peer dependency |
|---|---|---|
| `@ysnksy/react-native-wallet-core/jest` | the whole API over a fake core | none (runs in your Jest) |
| `…/viem` | `toViemAccount(signer: EthereumAdapterSigner & { readonly publicKey: string })` (an `EthereumSigner` satisfies it); `type EthereumAdapterSigner` | `viem` ≥ 2.30 |
| `…/ethers` | `new WalletCoreEthersSigner(signer, provider?)`: an `EthereumSigner` or any `EthereumAdapterSigner` (`address`, `signMessage`, `signTypedData`, `signTransaction`, `signAuthorization`); `provider` default `null`; `readonly signer` keeps the type passed and `connect(provider)` returns `WalletCoreEthersSigner<S>`; `type EthereumAdapterSigner` | `ethers` ≥ 6.14 |
| `…/solana-kit` | `toKitSigner(signer): KitSigner`; `type KitSigner` | `@solana/kit` ≥ 3 |
| `…/bitcoinjs` | `signBitcoinjsPsbt(signer, psbt, options?)`; `assertPsbtResponseMatchesRequest(request, response)`; `combinePsbtResponse(request, response)`; `type SignBitcoinjsPsbtOptions`; a `Wallet` needs `chain` or `allowAnyCoinType` ([guide](../guides/adapters.md#bitcoinjs-lib), [air-gapped signing](../guides/air-gapped-signing.md)) | `bitcoinjs-lib` ≥ 7 |
| `…/airgap` | BC-UR and EIP-4527 QR signing exports listed above | optional peers `@keystonehq/bc-ur-registry` and `@ngraveio/bc-ur`, at the exact versions the package declares |
| `…/wallet_core.wasm` | the WebAssembly module (asset) | — |
| `…/native` | the generated bindings, **experimental** ([Low level](#low-level)) | — |

## Errors

### `class WalletCoreError extends Error`

| Member | Type |
|---|---|
| `name` | `string`, always `'WalletCoreError'` |
| `code` | `WalletErrorCode` |
| `details` | `Readonly<WalletErrorDetails>`: `count?`, `path?`, `chain?`, `reason?` |
| `message` | readable text, never secret |
| `cause` | the original error, non-enumerable |

`new WalletCoreError(code, details?, { cause }?)`: for code that must
reject with a library error, such as a custom `SecureStore`.

### `isWalletCoreError(e: unknown, code?: WalletErrorCode): e is WalletCoreError`

Type guard that works across bundles (does not rely on `instanceof`).

Every code is described in [Errors](errors.md).

---

## Low level

### `coreVersion(): string`

Version of the native Rust core (e.g. `'1.3.0'`, the npm version). Handy to check that the
native module is linked.

See [Initialization](#initialization) for `initialize(wasm?)`.

### `@ysnksy/react-native-wallet-core/native` (experimental)

```ts
import * as native from '@ysnksy/react-native-wallet-core/native';
```

The generated uniffi bindings (`HdWallet`, `EvmSigner`, `utxoDefaultPath`,
…). **Not covered by the versioning policy**: they follow the Rust core and
may change in any release. They throw raw `{ tag, inner }` errors, not
`WalletCoreError`, and expose the Rust API one to one. Prefer the public
API above; if you use them, call `destroy()` on every object.

A few bindings have no public wrapper and are reachable only there:
`evmChecksumAddress`, `evmDefaultPath`, `tronDefaultPath`,
`utxoAccountPath`, the synchronous constructors `HdWallet.fromMnemonic`,
`HdWallet.fromSlip39` and `HdWallet.generate`, `EvmSigner.fromKeystore`,
`EvmSigner.exportKeystore`, and `UtxoSigner.signPsbt` (without a policy:
`UtxoSigner#signPsbt` above always passes one). The synchronous ones run their KDF on the
JS thread: prefer `Wallet.fromMnemonic`, `Wallet.fromSlip39`,
`importKeystore` and `exportKeystore`, which do not block it.

---

## Types

### `Chain`, `UtxoChain`

```ts
type UtxoChain = 'bitcoin' | 'litecoin' | 'dogecoin' | 'dash' | 'digibyte' | 'ravencoin';
type Chain = UtxoChain | 'ethereum' | 'solana' | 'tron' | 'cosmos' | 'stellar';
```

### `AddressType`, `Network`, `WordCount`

```ts
type AddressType = 'legacy' | 'nested-segwit' | 'segwit' | 'taproot';
type Network = 'mainnet' | 'testnet';
type WordCount = 12 | 15 | 18 | 21 | 24;
```

### `DeriveOptions`

| Field | Type | Default | |
|---|---|---|---|
| `index` | `number` | `0` | `[0, 2³¹)` |
| `account` | `number` | `0` | `[0, 2³¹)`; ignored on Solana and Stellar |
| `path` | `string` | — | overrides `index` and `account` |

### `UtxoDeriveOptions`

`DeriveOptions` plus:

| Field | Type | Default |
|---|---|---|
| `addressType` | `AddressType` | `'segwit'` (BTC, LTC, DGB), `'legacy'` (DOGE, DASH, RVN) |
| `network` | `Network` | `'mainnet'` |
| `change` | `boolean` | `false` |

### `CosmosDeriveOptions`

`DeriveOptions` plus:

| Field | Type | Default |
|---|---|---|
| `chainId` | `string` | — (a `COSMOS_NETWORKS` preset; unknown ids need `prefix`) |
| `prefix` | `string` | preset's, else `'cosmos'` |
| `coinType` | `number` | preset's, else `60` for `eth_secp256k1` and `118` |
| `keyType` | `CosmosKeyType` | preset's, else `'secp256k1'` |

`DeriveOptionsFor<C>` is `UtxoDeriveOptions` for UTXO chains,
`CosmosDeriveOptions` for `cosmos` and `DeriveOptions` otherwise.

### `Account`

```ts
interface Account {
  chain: Chain;
  path?: string;            // absent for an imported key
  address: string;
  publicKey: string;        // hex
  addressType?: AddressType; // UTXO chains
  network?: Network;         // UTXO chains
  prefix?: string;           // cosmos
  keyType?: CosmosKeyType;   // cosmos
}
```

### `Quantity`, `MessageInput`, `AsyncOptions`

```ts
type Quantity = bigint | number | string; // number: safe integers only; string: decimal or 0x-hex
type MessageInput = string | Uint8Array;  // strings are signed as UTF-8
interface AsyncOptions { signal?: AbortSignal }
```

### EVM transaction types

```ts
interface Eip1559TransactionRequest {
  type?: 'eip1559';
  chainId: number | bigint;
  nonce: number | bigint;
  gasLimit: number | bigint;
  to?: string | null;
  value?: Quantity;
  data?: string;
  maxFeePerGas: Quantity;
  maxPriorityFeePerGas: Quantity;
  accessList?: EvmAccessListEntry[];
}

interface LegacyTransactionRequest {   // always EIP-155
  type: 'legacy';
  chainId: number | bigint;
  nonce: number | bigint;
  gasLimit: number | bigint;
  to?: string | null;
  value?: Quantity;
  data?: string;
  gasPrice: Quantity;
}

interface Eip2930TransactionRequest {
  type: 'eip2930';
  chainId: number | bigint;
  nonce: number | bigint;
  gasLimit: number | bigint;
  to?: string | null;
  value?: Quantity;
  data?: string;
  gasPrice: Quantity;
  accessList?: EvmAccessListEntry[];
}

interface Eip7702TransactionRequest {
  type: 'eip7702';
  chainId: number | bigint;
  nonce: number | bigint;
  gasLimit: number | bigint;
  to: string;                    // required: no deployment
  value?: Quantity;
  data?: string;
  maxFeePerGas: Quantity;
  maxPriorityFeePerGas: Quantity;
  accessList?: EvmAccessListEntry[];
  authorizationList: SignedAuthorization[]; // not empty
}

interface Cip64TransactionRequest { // Celo: fees paid in an ERC-20
  type: 'cip64';
  chainId: number | bigint;
  nonce: number | bigint;
  gasLimit: number | bigint;
  to?: string | null;
  value?: Quantity;
  data?: string;
  maxFeePerGas: Quantity;          // in fee currency units, not wei
  maxPriorityFeePerGas: Quantity;
  accessList?: EvmAccessListEntry[];
  feeCurrency: string;             // token or adapter address, not zero
}

type EvmTransactionRequest =
  | Eip1559TransactionRequest
  | LegacyTransactionRequest
  | Eip2930TransactionRequest
  | Eip7702TransactionRequest
  | Cip64TransactionRequest;

interface EvmAccessListEntry { address: string; storageKeys: string[] }

interface AuthorizationRequest {   // EIP-7702, for signAuthorization
  chainId: Quantity;               // 0 authorizes on every chain
  address: string;                 // delegate contract
  nonce: number | bigint;          // the account's nonce when the transaction executes
}

interface SignedAuthorization {    // for authorizationList
  chainId: bigint;
  address: string;
  nonce: bigint;
  yParity: number;
  r: string;                       // 0x-hex, 32 bytes
  s: string;
}

interface SignedEvmTransaction { rawTransaction: string; hash: string }
```

### Other results

```ts
interface SignedPsbt {
  psbt: string;            // base64
  signedInputs: number[];
  fee?: bigint;            // satoshis, only with verified previous txs or all-Taproot inputs
  rawTransaction?: string; // hex, when finalized
  txid?: string;
}

interface SignedSolanaTransaction { transaction: string; signature: string; fullySigned: boolean }
interface SignedTronTransaction { txid: string; signature: string }
interface SignedStellarTransaction { signedEnvelope: string; hash: string; signature: string }

type SigningPreviewStatus = 'decoded' | 'unknown' | 'high-risk';
type SigningPreviewPayloadType = 'transaction' | 'message' | 'typed-data' | 'authorization';
interface SigningPreviewField { label: string; value: string }
interface SigningPreviewAction {
  kind: string;
  status: SigningPreviewStatus;
  summary: string;
  fields: readonly SigningPreviewField[];
}
interface SigningPreview {
  chain: Chain;
  payloadType: SigningPreviewPayloadType;
  // Chain-specific payload hash or fingerprint; not always a signer digest.
  payloadHash?: string;
  actions: readonly SigningPreviewAction[];
  warnings: readonly string[];
}
```

For `SignedPsbt`, `fee` is present only when each input carries its matching
previous transaction (`nonWitnessUtxo`) or every input is Taproot, whose
signature commits to the amount. `previewPsbt` reports a fee only when every
input has a matching previous transaction: before signing, `witnessUtxo`
amounts are unverified even for Taproot. A non-Taproot `witnessUtxo` amount
alone can be forged by whoever built the PSBT (CVE-2020-14199); ask for
`nonWitnessUtxo` to get a fee you can verify.

For every preview, display all actions and warnings. An `unknown` action is
opaque and should be decoded by the app or block signing. `high-risk` marks
actions such as EIP-7702 delegation. See the
[signing preview guide](../guides/signing-previews.md) for decoded scope and
UI requirements.

### Option types

`Bip39Language`, `CreateWalletOptions`, `ImportWalletOptions`, `XpubOptions`,
`AccountsOptions<C>`, `ImportUtxoKeyOptions`, `SignPsbtOptions`, `WalletSignPsbtOptions`,
`ExportKeystoreOptions`, `KeystoreStrengthName`, `SaveWalletOptions`,
`UnlockWalletOptions`, `SaveSignerOptions`, `UnlockSignerOptions`,
`VaultItemKind`, `WalletVaultOptions`, `SecureStoreSetOptions`,
`SecureStoreGetOptions`, `KeychainModule`, `KeychainAccessControl`,
`KeychainStoreOptions`, `ExpoSecureStoreModule`, `ExpoSecureStoreOptions`,
`CreateExpoSecureStoreOptions`, `CreateSeedWalletOptions`,
`FromSlip39Options`, `Slip39Group`, `SplitSlip39Options`,
`DescriptorOptions`, `MultisigKeyOptions`, `MultisigDescriptorOptions`,
`DescriptorAddressOptions`, `VerifyMessageOptions`, `IsValidAddressOptions`, `MessageFormat`,
`SignUtxoMessageOptions`, `CoreErrorCode`, `LibraryErrorCode`,
`WalletErrorCode`, `WalletErrorDetails`, `EvmAccessListEntry`,
`HardwareStoreOptions`, `HardwareSecurityLevel`, `Descriptors`,
`UtxoVerification`, `AddressKind`, `AddressMatch`, `StellarNetwork`,
`StellarNetworkOptions`, `SignedStellarTransaction`: all exported, with the shapes described above. The adapter subpaths export
`KitSigner` and `SignBitcoinjsPsbtOptions`.
