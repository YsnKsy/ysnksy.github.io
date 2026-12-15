# Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin

The six UTXO chains share one API: `UtxoSigner` for a single address, and
`Wallet.signPsbt` for a whole wallet. Transactions are exchanged as
**PSBTs** (BIP-174, base64): your app or backend selects coins and builds
the unsigned PSBT, the library signs it, your app broadcasts the result.

```
your backend / BDK / bitcoinjs   ──PSBT──▶   signPsbt()   ──raw tx──▶   your node / API
 (UTXOs, fees, change)                       (this library)             (broadcast)
```

## Chains, networks and address types

| | Bitcoin | Litecoin | Dogecoin | Dash | DigiByte | Ravencoin |
|---|---|---|---|---|---|---|
| `legacy` (P2PKH, BIP-44) | `1…` | `L…` | `D…` (default) | `X…` (default) | `D…` | `R…` (default) |
| P2SH (validation, PSBT) | `3…` | `M…` (`3…` accepted) | `9…`/`A…` | `7…` | `S…` (`3…` accepted) | `r…` |
| `nested-segwit` (P2SH-P2WPKH, BIP-49) | `3…` | `M…` | — | — | `S…` | — |
| `segwit` (P2WPKH, BIP-84) | `bc1q…` (default) | `ltc1q…` (default) | — | — | `dgb1q…` (default) | — |
| `taproot` (P2TR, BIP-86, key path) | `bc1p…` | — | — | — | — | — |
| Testnet | `tb1…`, `m…`/`n…`, `2…` | `tltc1…` | `n…` | `y…` | `dgbt1…`, `s…` | `m…`/`n…` |
| SLIP-44 coin type | 0 | 2 | 3 | 5 | 20 | 175 (testnets: 1) |
| Legacy message magic | `Bitcoin` | `Litecoin` | `Dogecoin` | `DarkCoin` | `DigiByte` | `Raven` |

Unsupported combinations throw `UnsupportedAddressType`.

- **DigiByte and Dogecoin legacy addresses share a version byte**: the same
  `D…` string is valid on both, and `parseAddress` returns both chains. A
  message signature still verifies on one only (the magic differs), but a
  payment to such an address on the wrong chain reaches the same key, on
  the other chain: ask the user which chain they mean.
- Dash InstantSend and CoinJoin, and Ravencoin asset transfers, are
  transaction-level features: plain transfers sign like Bitcoin's, and a
  PSBT preview shows asset scripts as unknown outputs.

## Addresses

```ts
wallet.getAccount('bitcoin');                                  // bc1q…  m/84'/0'/0'/0/0
wallet.getAccount('bitcoin', { addressType: 'taproot' });      // bc1p…  m/86'/0'/0'/0/0
wallet.getAccount('bitcoin', { addressType: 'legacy' });       // 1…     m/44'/0'/0'/0/0
wallet.getAccount('bitcoin', { change: true, index: 4 });      //        m/84'/0'/0'/1/4
wallet.getAccount('bitcoin', { network: 'testnet' });          // tb1q…  m/84'/1'/0'/0/0
wallet.getAccount('litecoin');                                 // ltc1q… m/84'/2'/0'/0/0
wallet.getAccount('dogecoin');                                 // D…     m/44'/3'/0'/0/0
wallet.getAccount('dash');                                     // X…     m/44'/5'/0'/0/0
wallet.getAccount('digibyte');                                 // dgb1q… m/84'/20'/0'/0/0
wallet.getAccount('ravencoin');                                // R…     m/44'/175'/0'/0/0

isValidAddress('bitcoin', 'bc1q…');           // true
isValidAddress('bitcoin', 'tb1q…', { network: 'testnet' }); // true
```

Bitcoin wallets use a fresh address per payment. Show the next unused
receive address (`index` from your indexer), and send change to the change
chain (`change: true`).

## Watch-only: xpubs

To let a backend find the wallet's UTXOs and history without any secret,
give it the account xpub and the master fingerprint:

```ts
const zpub = wallet.exportXpub('bitcoin');                          // native SegWit, account 0
const tpub = wallet.exportXpub('bitcoin', { addressType: 'taproot' });
const fingerprint = wallet.fingerprint;
```

Prefixes (SLIP-132): `xpub` / `ypub` / `zpub` (Bitcoin legacy / nested /
native), plain `xpub` for Taproot, `tpub` / `upub` / `vpub` on testnet,
`Ltub` / `Mtub` / `zpub` (Litecoin), `dgub` (Dogecoin), `xpub` (Dash,
Ravencoin), `xpub` / `ypub` / `zpub` (DigiByte, as Bitcoin).

## Signing a PSBT with a single-address signer

```ts
const signer = wallet.getSigner('bitcoin');            // or importPrivateKey('bitcoin', wif)
try {
  const result = signer.signPsbt(psbtBase64);
  // {
  //   psbt: 'cHNidP8B…',     updated PSBT, base64
  //   signedInputs: [0, 2],  inputs this call signed
  //   fee: 1420n,            satoshis, when every input amount is verified
  //   rawTransaction: '02000000…', hex, when every input is now final
  //   txid: 'a1b2…',
  // }
  if (result.rawTransaction) await api.broadcast(result.rawTransaction);
} finally {
  signer.destroy();
}
```

A single-address signer signs the inputs whose script pays to **its** key,
whatever the PSBT's derivation info says.

## Signing with the whole wallet

Real wallets spend from many addresses (several receive indexes, change,
maybe several address types). `wallet.signPsbt` signs all of them at once,
for the chain you name:

```ts
const { psbt, signedInputs, fee, rawTransaction, txid } = wallet.signPsbt(psbtBase64, {
  chain: 'bitcoin',
});
```

It signs each input whose `bip32_derivation` (or, for Taproot,
`tap_key_origins`) names **this wallet's master fingerprint**, after checking
that the key derived at that path is the one the input pays to. Inputs of
other wallets (co-signers, coinjoin) are left alone.

So the PSBT creator must fill in, for every input you own:

| Field | Needed for |
|---|---|
| `bip32_derivation` (fingerprint + path), or `tap_key_origins` for Taproot | finding the key, `wallet.signPsbt` only |
| `witness_utxo` | SegWit and Taproot inputs |
| `non_witness_utxo` (the full previous transaction) | legacy (P2PKH) inputs, and SegWit v0 inputs unless `trustWitnessUtxo`: the amount must be verified, or a hostile PSBT can turn the difference into fee |
| `witness_utxo` of **every** input | Taproot: BIP-341 signatures commit to all spent amounts |

Sparrow, BDK, Bitcoin Core (`walletcreatefundedpsbt` with the xpub imported
as a descriptor) and bitcoinjs-lib (`updateInput` with `bip32Derivation`)
all produce such PSBTs.

## Options and behaviour

```ts
signer.signPsbt(psbt, { finalize: false }); // add signatures only
```

- **`finalize`** (default `true`): signed inputs are finalized (scriptSig /
  witness built, partial fields cleared). If every input is then final,
  `rawTransaction` and `txid` are returned. Pass `false` when another
  party still has to sign, or when your backend finalizes.
- **`trustWitnessUtxo`** (default `false`): sign SegWit v0 inputs that only
  have a `witness_utxo`. Off by default because that amount is unverified
  (CVE-2020-14199). Turn it on only for a PSBT creator you trust, then check
  the fee yourself: none is returned for unverified amounts.
- **`chain` / `network`** (required by `wallet.signPsbt`; `network`
  defaults to `'mainnet'`): sign only with keys derived at
  `m/{44,49,84,86,48,87}'/{coin type}'/…` for that chain. A PSBT carries no
  chain marker: without a scope, a PSBT your app shows as a Litecoin
  payment could spend the same seed's Bitcoin. Missing, `wallet.signPsbt`
  throws `InvalidArgument`. A single-key signer derives nothing and needs
  no scope.
- **`allowAnyCoinType`** (default `false`): `wallet.signPsbt` without
  `chain`, signing with any key under the wallet's fingerprint whatever its
  coin type. Only for a PSBT whose creator you trust (your own code,
  multi-coin tooling). Not allowed with `chain`.
- **BIP-322:** the virtual transactions of a message proof are refused
  (`InvalidPsbt`); use `signMessage`. A transaction with one zero-value
  `OP_RETURN` output is refused unless input 0 carries its full previous
  transaction with a value above 0 (so a burn-to-fees transaction needs that
  `non_witness_utxo`; `witness_utxo` alone is refused). This is a
  best-effort shape check: show the user what they sign.
- **Bounds** (`InvalidPsbt`): more than 100 000 entries, key-value pairs
  and map separators, over all the maps ("PSBT has too many entries",
  counted before parsing), an unsigned transaction above 400 000 weight
  units or with more inputs and outputs than fit in them ("transaction too
  large"), a duplicate input outpoint, or more than
  20 key origins on one input ("too many key origins on one input"), or
  more than 1024 origins under the wallet's fingerprint in the whole PSBT
  ("too many key origins") are refused. Origin paths deeper than 16 levels
  are skipped, not signed.
- **`fee`** is inputs minus outputs, in satoshis (litoshis, koinus), only
  when every input amount is verified: a full `non_witness_utxo` on each
  input, or all inputs Taproot. A `witness_utxo` amount alone can be forged.
  **Show it to the user** before broadcasting: a malicious PSBT can hide a
  huge fee.
- **Sighash:** only `SIGHASH_ALL` (and `SIGHASH_DEFAULT` for Taproot) is
  signed. Other sighash types are refused (`InvalidPsbt`).
- **Consistency checks:** `witness_utxo` and `non_witness_utxo` must agree,
  and `non_witness_utxo` must match the outpoint, else `InvalidPsbt`.
- **Taproot:** key-path spends of BIP-86 single-key outputs. A single-key
  signer (`UtxoSigner`) never signs P2WSH or Taproot script-path spends; a
  multisig or Miniscript policy is signed by `Wallet.signPsbt`. The signer
  checks each witness script and Taproot leaf once per input, whatever the
  number of its keys the input names; it signs every leaf of its own, then
  finalizes the input once, which parses its TapScript leaves again. One call
  parses at most 2 MiB of scripts, its Taproot finalizer passes included, and
  checks at most 8192 Taproot leaf commitments; past either it throws
  `InvalidPsbt` ("PSBT scripts exceed the work one signing call does").
  Finalizing a P2WSH or Taproot script-path input parses its witness script
  or leaves again, and makes each signature check of its script with a
  fresh sighash over the whole transaction (for Taproot, the scripts of
  every spent output too). The checks are counted from the scripts, not
  the signatures supplied: one per `OP_CHECKSIG`, `OP_CHECKSIGVERIFY` or
  `OP_CHECKSIGADD` (a key repeated in a script counts each time), one per
  key of a multisig, and for Taproot the costliest leaf. One call counts at
  most 8192 checks and 128 MiB hashed for them (about 1000 P2WSH inputs
  finalized in a 2400-input transaction), else it throws `InvalidPsbt`
  ("PSBT signatures exceed the work one signing call does"). A larger
  consolidation can exceed it, Taproot multisig ones sooner (each check
  hashes every spent script: a 2-of-3 `multi_a` consolidation from about
  730 inputs), even when this call only adds one cosigner's signature:
  sign with `{ finalize: false }` and finalize it elsewhere. Finalizing a P2WSH or Taproot script-path input also refuses
  the PSBT if any of its inputs spends an output whose script exceeds
  10,000 bytes (unspendable by consensus).
- A PSBT with no input for this key (or this wallet) throws
  `SigningFailed` ("no input pays to this key"): usually a missing
  `bip32_derivation`, a wrong fingerprint, or the wrong address type.

## What to show the user

Before calling `signPsbt`, decode the PSBT (in your app, with
bitcoinjs-lib or your backend) and display:

- every output that does not go back to the wallet: address and amount;
- the fee (also returned by `signPsbt`) and the fee rate;
- change outputs, identified by checking them against
  `wallet.getAccount(chain, { change: true, index })`.

## Messages: BIP-322 and legacy

```ts
const btc = wallet.getSigner('bitcoin');                 // native SegWit
const signature = btc.signMessage('proof of ownership'); // BIP-322 "smp…" (Bitcoin default)
wallet.getSigner('litecoin').signMessage('hi');          // legacy signmessage (LTC/DOGE default)
btc.signMessage('hi', { format: 'legacy' });             // Electrum / Bitcoin Core format

verifyMessage('bitcoin', btc.address, 'proof of ownership', signature); // true
verifyUtxoMessage('bitcoin', address, message, signature);  // { status: 'valid' | 'invalid' | 'inconclusive' }
```

BIP-322 is Bitcoin-only; Taproot has no legacy format. Details in
[Message signatures](../guides/signatures.md).

## Descriptors and multisig

```ts
wallet.exportDescriptors('bitcoin');       // { receive, change, multipath }
wallet.exportMultisigKey('bitcoin');       // [fp/48'/0'/0'/2']xpub…
const d = multisigDescriptor(2, [mine, alice, bob]);
descriptorAddress('bitcoin', d, { index: 0 });
wallet.signPsbt(psbt, { chain: 'bitcoin' }); // P2WSH, Miniscript and Taproot script paths

const tapKey = wallet.exportMultisigKey('bitcoin', { scriptType: 'taproot' });
const tap = multisigDescriptor(2, [tapKey, aliceTapKey, bobTapKey], {
  scriptType: 'taproot',
});
```

See [Descriptors and multisig](../guides/multisig-and-descriptors.md).

## With bitcoinjs-lib

`signBitcoinjsPsbt(wallet, psbt, { chain: 'bitcoin' })` from `@ysnksy/react-native-wallet-core/bitcoinjs`
signs a bitcoinjs `Psbt` and returns a new one; see
[Library adapters](../guides/adapters.md#bitcoinjs-lib).

## WIF import and export

```ts
const signer = importPrivateKey('bitcoin', wif, { addressType: 'segwit', network: 'mainnet' });
signer.exportPrivateKey(); // WIF
signer.addressType;        // 'segwit'
signer.network;            // 'mainnet'
```

A WIF carries a network version byte, not a coin: DigiByte and Ravencoin
mainnet use Bitcoin's `0x80`, and every testnet but Dogecoin's and
DigiByte's uses `0xef`. Such a WIF imports on each of those coins, to the
same key; keep track of which coin a key belongs to.

See [Importing and exporting](../guides/import-export.md#private-keys).

## Errors

| Code | When |
|---|---|
| `InvalidPsbt` | not base64, malformed, inconsistent UTXO data, unsupported sighash |
| `UnsupportedAddressType` | e.g. `taproot` on Litecoin or DigiByte, `segwit` on Dogecoin, Dash or Ravencoin |
| `InvalidKey` | WIF unparseable or with another network's version byte |
| `SigningFailed` | no input belongs to this key / wallet, or an input could not be signed; BIP-322 outside Bitcoin, legacy format on Taproot |
| `InvalidSignature` | `verifyUtxoMessage`: unparseable signature |
| `InvalidDescriptor` | malformed descriptor, wrong checksum or network |
