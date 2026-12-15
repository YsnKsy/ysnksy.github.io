# Testing apps that use the library

## Unit tests: the bundled Jest mock

```js
// jest.setup.js (listed in `setupFiles`)
jest.mock('@ysnksy/react-native-wallet-core', () =>
  require('@ysnksy/react-native-wallet-core/jest')
);
// Loads the fake core now, for the subpaths (`/react`, `/native`) that
// import the core without going through the package root.
require('@ysnksy/react-native-wallet-core/jest');
```

and let Jest transform the package (it ships ES modules):

```js
// jest.config.js
transformIgnorePatterns: [
  'node_modules/(?!((jest-)?react-native|@react-native(-community)?|@ysnksy/react-native-wallet-core)/)',
],
```

The mock is the real public API (argument checks, error codes, vault)
running on an in-memory fake of the native core:

- as the core, a phrase is valid when its words are in the BIP-39 English
  list and its checksum matches (`generateMnemonic` gives `abandon …
  about` and its longer equivalents; use any real test phrase); the
  passphrase is NFKD-normalized;
- as the core, derivation paths are parsed (`InvalidDerivationPath`), and
  Solana and Stellar paths must be fully hardened;
- addresses are stable for a phrase and path, different per index:
  EVM ones are `0x` + 40 lowercase hex, Tron and Solana ones are real
  Base58Check / Base58 encodings, Stellar ones real `G…` StrKeys, UTXO ones carry the prefix of their
  address type (`1…`, `3…`, `bc1q…`, `bc1p…`), and `parseAddress` reports
  the matching kind (`p2wsh` for a multisig descriptor's address); as the
  core, Taproot is Bitcoin only and Dogecoin has legacy addresses only:
  any other address type throws `UnsupportedAddressType`;
- address validation applies the real checksums: EIP-55 for mixed-case
  EVM addresses, Base58Check for Tron and legacy UTXO addresses, bech32 /
  bech32m for SegWit ones, StrKey (CRC16, `G…` and `M…`) for Stellar, so a real address (`bc1qw508…`) is accepted
  and a typo refused;
- a private key exported by a fake signer imports back to the same address
  in the same test process, on the same chain, network and address type, so `WalletVault.saveSigner` / `unlockSigner`
  round-trip; exported keys have the real formats (hex, Base58 keypair or
  JSON array for Solana, `S…` seed for Stellar, WIF with the version byte of the coin and
  network), and imports refuse what the core refuses (`InvalidKey`: a
  zero key, a WIF of another coin or network, garbage); a keystore
  exported by the mock opens with its password only (`WrongPassword`), and
  anything but a version 3 keystore throws `InvalidKeystore`;
- signing parses its input before using the key, as the core: invalid EVM
  transactions (recipient, chain id 0, gas limit 0, fees, data), typed
  data that is not EIP-712 JSON, non-base64 Solana or non-hex Tron
  transactions, Stellar envelopes that are not base64, oversized,
  misaligned, of type v0 or unknown, or without a signature list, and
  Stellar network passphrases that are empty or over 256 bytes, Solana transaction bytes passed to `signMessage`, and
  non-PSBT input to `signPsbt` throw the core's error codes, even on a
  destroyed signer;
- signatures look like `fake-sig:<chain family>:<address>:<payload>`
  (on Bitcoin, BIP-322 by default, prefixed with `smp`/`ful`) and
  the fake `verifyMessage` / `recoverMessageSigner` accept exactly those,
  on the chain that made them only (as the core: EIP-191, TIP-191,
  ed25519 and BIP-322 differ). As the core, `recoverMessageSigner` on an
  Ethereum or Tron signature made under the other prefix, or over another
  message, returns another address rather than throwing, and so does a
  real-format 65-byte signature with a low `s`; it throws
  `InvalidSignature` for a high-`s` one and for a signature that is not an
  ECDSA one. Whitespace around a signature is
  ignored. As the
  core, a UTXO signature in the BIP-322 format starts with `smp` (SegWit v0,
  Taproot) or `ful` (legacy, nested SegWit), BIP-322 is Bitcoin only and the
  legacy format cannot sign for Taproot (`UnsupportedAddressType`);
- as the core, `verifyMessage` and `verifyUtxoMessage` throw
  `InvalidAddress` for an address that is not of the given Bitcoin-like
  coin and network;
- as the core, the fake `verifyUtxoMessage` gives `invalid` for a fake
  signature of another address or message and for any other `smp…`/`ful…`
  one, `inconclusive` for a `pof…` one, and throws `InvalidSignature` for
  anything else that is not padded base64 or longer than 64 KiB;
  `verifyMessage` returns `false` in all these cases, the malformed one
  included;
- `recoverTransactionSigner` and `recoverAuthorizationSigner` return the
  fake signer of a transaction or authorization signed in the same test
  process (`0x` optional, as the core); an authorization with a changed
  field recovers another address, a malformed one throws the core's code
  (`InvalidAddress`, `InvalidTransaction`), and an `r` it did not sign
  recovers another address;
- `signPsbt` ignores `trustWitnessUtxo`, `chain` and `network`: the mock does
  not enforce the PSBT signing policy, so test refusals against the real core.
  `signPsbt` throws `SigningFailed`, as the core, when the PSBT has no
  inputs, or every input is final or has no spent output (neither
  `witness_utxo` nor `non_witness_utxo`), even on a destroyed single-key
  signer (a destroyed wallet throws `WalletDestroyed` first). A single-key
  signer's `signPsbt` also throws it when every remaining input spends a
  P2WSH or other script output (`witness_utxo`) that one key never signs.
  Otherwise it signs input 0, since a fake key
  cannot be matched against a real script (the core throws `SigningFailed`
  when no input pays to its key).
  It does enforce the scope rule: `Wallet.signPsbt` without `chain` or
  `allowAnyCoinType: true` throws `InvalidArgument`, as with the real core;
- transaction previews from the fake core are deterministic placeholders,
  not chain decoders. Use the native or WebAssembly core to check preview
  contents and unknown-action handling;
- SLIP-39, descriptors and BIP-85 return recognizable fakes that round-trip;
  as the core, `splitSlip39` refuses invalid group parameters and
  non-ASCII passphrases, and restoring needs exactly the threshold of
  distinct shares of one split (two splits do not combine); a share with a
  mistyped word is refused (`validateSlip39Share` false, `InvalidShare`), as
  by the core's checksum (fake shares end with a checksum word since the
  release after 1.3.0: a share saved as a fixture from an older mock is
  refused, so make shares with `splitSlip39` in the test); a backup split
  with a passphrase restores this wallet with that passphrase only (another
  one gives another wallet);
  exported descriptors carry the script of their address type around a fake
  key, with a real BIP-380 checksum; `descriptorChecksum` and
  `descriptorAddress` refuse a malformed descriptor or a wrong checksum
  (`InvalidDescriptor`), and `multisigDescriptor` duplicate or malformed
  keys and more than 20 keys; `descriptorAddress` gives an address of the
  descriptor's type; a BIP-85 phrase is a valid phrase that differs per
  wallet and index, and a BIP-85 WIF imports;
- an already aborted `signal` rejects `Aborted`, as the core.

It is **not cryptography**: never assert real vectors against it.

The mock does not reproduce every refusal of the real parsers. It accepts
some input the core refuses, so test these refusals against the real core
([Real cryptography in Node](#real-cryptography-in-node)):

- Solana transactions whose message is malformed or that this key does not
  sign;
- a Solana keypair whose second half is not its public key;
- Stellar envelopes whose transaction body the core refuses (malformed
  operations, preconditions or memo, a Soroban operation, bytes after the
  signature list): the mock does not decode the body (its preview has one
  `unknown` action), but it reads the signature list, computes the real
  transaction hash and appends one signature per key;
- multisig keys other than `xpub`/`tpub` (a `zpub`), a bad xpub checksum,
  and the same xpub under two origins;
- typed data whose values do not fit their types (`uint8` = 300), and
  keystores made elsewhere with missing or unsupported fields;
- the access list and authorization count limits of EVM transactions;
- PSBTs the core cannot parse: the mock refuses, in signing and previews
  alike, Base64 over 32 MiB of PSBT, more than 100,000 entries (pairs and
  separators), input and output counts over the weight cap, a global map
  cut short or without a transaction of at least 10 bytes, and fewer input
  and output maps than the transaction has. It does not check the other
  global entries (duplicate keys, version, xpubs, non-minimal sizes), the
  transaction itself, or the entries of the input and output maps, so it
  never refuses a PSBT whose scripts exceed the core's 2 MiB Miniscript
  work or 8192 Taproot leaf commitments per signing call, nor one whose
  finalizing exceeds the core's 8192 signature checks or 128 MiB of
  sighash bytes, or spends an output whose script exceeds 10,000 bytes.

Tron `raw_data` is refused as the core refuses it (reference block,
expiration, known fields and their wire types, one contract with a type
and a parameter), in signing and previews alike; `previewTransaction` also
refuses a repeated or mistyped contract `Permission_id`, as the core's
preview does.

Cosmos `signDirect` and `previewDirect` refuse an `AuthInfo` signer info
that is not a message, has a field other than its public key, mode and
sequence, or a repeated or mistyped sequence, as the core does.

`descriptorChecksum` returns the descriptor as written (`84h`) where the
core normalizes it (`84'`).

## Real cryptography in Node

The [WebAssembly build](../getting-started/web-and-node.md) runs the actual
core in Node: use it for tests that need real addresses or signatures.

## End to end

`example/e2e/wallet.yaml` (Maestro) drives the example app through create,
import, export and signing, with known vectors; CI runs it on the iOS
simulator and an Android emulator.
