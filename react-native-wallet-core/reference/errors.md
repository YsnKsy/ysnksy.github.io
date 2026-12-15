# Errors

Every failure thrown by the library is a `WalletCoreError` with a stable
`code`. Messages never contain secret material, and errors from unknown
sources are reported as `Internal` without forwarding their text.

```ts
import { isWalletCoreError } from '@ysnksy/react-native-wallet-core';

try {
  await vault.unlockWallet('main');
} catch (e) {
  if (isWalletCoreError(e, 'AuthenticationCanceled')) {
    // the user tapped Cancel: nothing to report
  } else {
    if (isWalletCoreError(e)) {
      console.warn(e.code, e.message, e.details); // safe to log
    }
    throw e;
  }
}
```

`isWalletCoreError` checks `name` and `code` rather than `instanceof`, so
it works even when two copies of the library are bundled.

`e.details` may carry `count` (word count received), `path` (derivation
path received), `chain`, or `reason` (a non-secret precision, also appended
to `message`).

## From the Rust core

| Code | Thrown by | Meaning | What to do |
|---|---|---|---|
| `InvalidMnemonic` | `Wallet.fromMnemonic`, `WalletVault.saveWallet` | unknown word, bad checksum, or a word count other than 12, 15, 18, 21 or 24 (never `InvalidWordCount`, which only `generateMnemonic`, `Wallet.create` and BIP-85 throw), or a phrase above 4096 bytes | ask the user to check the words |
| `InvalidWordCount` | `generateMnemonic`, `Wallet.create`, `deriveBip85Mnemonic` | not 12, 15, 18, 21 or 24 words (`details.count`) | |
| `RandomnessUnavailable` | `generateMnemonic`, `Wallet.create`, `Wallet.createForShamirBackup`, `splitSlip39`, keystore export, Taproot `signPsbt` / BIP-322 `signMessage` | the OS refused secure randomness | retry; report if persistent |
| `MnemonicUnavailable` | `exportMnemonic` | this wallet has no phrase to export | |
| `WalletDestroyed` | any call on a destroyed wallet or signer; `withWallet` / `saveWallet` of a `WalletProvider` (`/react`) | `destroy()` was called; the provider has no active wallet (locked, unmounted or hidden) | unlock again |
| `KeyDerivationFailed` | derivation | derivation produced an invalid key (astronomically rare) | use the next index |
| `InvalidDerivationPath` | `path` options, `exportXpubAtPath` | malformed path, index ≥ 2³¹, depth > 255, a path above 4096 characters, non-hardened segment on Solana or Stellar (`details.path`; for a malformed path, its first 64 characters followed by `…` when longer) | fix the path |
| `InvalidKey` | `importPrivateKey`, `verifyMessage` (Cosmos) | unparseable key, WIF for another network, inconsistent Solana keypair, Stellar seed that is not a canonical `S…` StrKey, Base58 input over its length bound (WIF 52, Solana keypair 88 characters); a Cosmos public key that is not a compressed curve point | |
| `UnsupportedChain` | — | reserved: not raised by the current core (unknown chain names are caught in TypeScript as `InvalidArgument`) | |
| `SigningFailed` | `sign*` | key not a signer of this transaction, no PSBT input for this key (a single-key `signPsbt` never signs P2WSH or Taproot script-path inputs: use `Wallet.signPsbt`), Solana message that is a transaction, Stellar envelope already holding 20 signatures (`details.reason`) | |
| `InvalidAddress` | `signTransaction`, address-taking functions | a malformed address, including one over its length bound (Solana 44, Tron 35, UTXO Base58 50, bech32 90 characters: "too long" for UTXO) (`details.reason`). `isValidAddress` returns `false` instead; `verifyMessage` returns `false` for a malformed Ethereum, Tron, Solana or Stellar address and throws it for a UTXO or Cosmos one; a Cosmos prefix that is not lowercase bech32 (1 to 83 characters) | check the recipient |
| `InvalidTransaction` | `signTransaction` and `previewTransaction` (EVM, Solana, Stellar, Tron), Cosmos `signDirect` / `signAmino` / `signMessage` and their previews | malformed transaction, or one over its size bound (`details.reason`): Cosmos "transaction too large" (body and auth info above 1 MiB), "sign doc too large" (amino text above 1 MiB of UTF-8), "sign doc has a member that is not signed as shown" (an amino member other than the six required ones and `timeout_height`, such as an SDK v0.46 `tip`), "sign doc nested too deeply" (above 32 levels), "sign doc numbers must be integers; use strings", "chain_id must be 1 to 50 characters", "data too large" (`signMessage` above 1 MiB), `signDirect` / `previewDirect`: "AuthInfo tip is not supported" (an SDK v0.46 tip), "unknown AuthInfo field N" (any field but the signer infos and the fee), "malformed SignerInfo", "unknown SignerInfo field N", "ambiguous SignerInfo sequence", "unknown TxBody field N" (a critical field, bit 10 clear, the preview does not know), "ambiguous TxBody field 4" or "5" (a repeated or mistyped `unordered` or `timeout_timestamp`), "malformed timeout_timestamp"; EVM "data too long" (calldata above 128 KiB, geth's transaction size limit), "access list too long" (above 6241 addresses plus storage keys), "authorization list too long" (above 4854), "<field> too long" (a quantity above 80 characters); Solana "transaction too large" (above 1232 bytes); Tron "raw_data too large" (above 500 KiB), "ambiguous required transaction field" from `previewTransaction` only (a repeated expiration, memo, contract or fee limit, which `signTransaction` signs as given), "ambiguous contract field" from `previewTransaction` only (also a repeated or mistyped `Permission_id`); Stellar "envelope too long" (base64 above 87 384 characters, checked before decoding), "envelope too large" (above 64 KiB), a malformed or Soroban envelope, a v0 envelope, a network passphrase empty or above 256 bytes. `recoverTransactionSigner`: "raw transaction too long" above 32 MiB, "unsupported transaction type" for EIP-4844 (type 3), refused by its type byte before decoding | |
| `InvalidTypedData` | `signTypedData`, `recoverTypedDataSigner` | malformed EIP-712 data, or one over the limits (`details.reason`: "typed data is too large" above 128 KiB, "declares too many struct types" above 256, "types are nested too deeply" above 64 struct levels plus array dimensions, "types expand too large" above 10 000 expanded fields, "type or field names are too long" above 256 bytes, "repeats a field name" for a struct type declaring a field name twice, "types encode too large" for an `encodeType` above 16 KiB, "message is too costly to hash" when the struct values of the message and domain add up to more than 8 MiB of `encodeType`, "types form a cycle", "uses tuple types" for a tuple field type, which EIP-712 does not define; "is not a JSON object", "types are malformed" or "fields are malformed" when the root, `types` or a field is not in the object form `{"name": …, "type": …}`; the same limits apply to typed data stringified in a JSON string) | |
| `InvalidKeystore` | `importKeystore` | not a v3 keystore, unsupported cipher/KDF, KDF parameters above the safety caps (scrypt r above 32, p above 16, 128·r·n above 256 MiB or n·r·p above 2²²: "scrypt parameters exceed device limits"; PBKDF2 iterations 0 or above 10 000 000: "pbkdf2 rounds exceed device limits"), an empty salt ("bad salt length") or one above 1024 bytes ("salt too long"), a MAC that is not 32 bytes, "keystore too large" (JSON above 16 KiB) | |
| `WrongPassword` | `importKeystore` | MAC mismatch: wrong password or corrupted file | ask again |
| `UnsupportedAddressType` | UTXO derivation, `importPrivateKey`, UTXO `signMessage`, `exportMultisigKey`, `descriptorAddress` | e.g. Taproot outside Bitcoin, SegWit on Dogecoin, Dash or Ravencoin (multisig keys and SegWit descriptors included), a `tr(` descriptor outside Bitcoin, `format: 'bip322'` outside Bitcoin, `format: 'legacy'` on Taproot | |
| `InvalidPsbt` | `signPsbt`, `previewPsbt` | not base64, "PSBT too large" (above 32 MiB decoded, i.e. Base64 text above 44 739 244 characters), "PSBT has too many entries" (above 100 000 key-value pairs and map separators over all its maps, counted before parsing), malformed, inconsistent UTXO data, unsupported sighash, a SegWit v0 input without `non_witness_utxo` (unless `trustWitnessUtxo`), a BIP-322 `to_sign` transaction, a duplicate input outpoint, "transaction too large" (above 400 000 weight units, or input and output counts that cannot fit in them, checked before parsing), "too many key origins on one input" (above 20), "too many key origins" (above 1024 under our fingerprint in the whole PSBT), "PSBT scripts exceed the work one signing call does" (`signPsbt` only: above 2 MiB of witness scripts and Taproot leaves parsed as Miniscript, Taproot finalizer passes included, or above 8192 Taproot leaf commitments checked), "PSBT signatures exceed the work one signing call does" (`signPsbt` with `finalize` only: above 8192 signature checks the finalized scripts may make, counted from the scripts, or 128 MiB hashed for their sighashes), "input N: the spent output's script exceeds 10,000 bytes" (when finalizing a P2WSH or Taproot script-path input) (`details.reason`) | fix the PSBT; see [Bitcoin](../chains/bitcoin.md) |
| `InvalidSignature` | `recover*Signer` (messages, EIP-712, TIP-191, transactions), `verifyUtxoMessage` | malformed signature, bad recovery id, high-s (malleable) signature, "not base64" (UTXO, unprefixed signature), "signature too long" (UTXO, above 65 536 characters) (`details.reason`). `verifyMessage` returns `false` instead | treat as not signed |
| `InvalidDescriptor` | `descriptorAddress`, `descriptorChecksum`, `multisigDescriptor` | `details.reason` is one of a fixed set that never echoes the input: "bad checksum", "invalid key", "duplicate key" (multisig), "descriptor too long" (above 8192 characters), "multipath descriptors must have exactly two paths", "invalid descriptor" (everything else, including a key with a hardened step after the xpub, past BIP-32 depth 255 or with more than 8 steps after the xpub) | check the descriptor |
| `InvalidShare` | `Wallet.fromSlip39`, `splitSlip39` | SLIP-39: unknown word, bad checksum or padding, shares of different backups, not enough shares, bad group parameters, non-ASCII passphrase (`details.reason`). Checked first, before the passphrase: `no shares`, `more than 256 shares`, `a share has at most 59 words` (a share over 4096 bytes) | ask for the missing or mistyped share |

## From the TypeScript layer

| Code | Thrown by | Meaning | What to do |
|---|---|---|---|
| `InvalidArgument` | most functions | a wrong argument caught before reaching the core: unknown chain, bad index, unsafe `number`, bad id, Stellar network options other than exactly one of `network` and `networkPassphrase`, `createKeychainStore` with `passcode` / `biometryCurrentSetOrPasscode` on Android, or a `requireAuthentication` that is not a boolean (`saveWallet`, `saveSigner`, `createHardwareStore().set`, where a missing value is refused too) (`details.reason`) | fix the call |
| `VaultItemNotFound` | `unlockWallet`, `revealMnemonic`, `unlockSigner`, `revealPrivateKey` | nothing stored under this id | onboarding / restore |
| `VaultItemCorrupted` | `unlockWallet`, `revealMnemonic`, `unlockSigner`, `revealPrivateKey` | the item is not a wallet this library wrote | restore from backup |
| `VaultItemInvalidated` | `createExpoSecureStore`, `createHardwareStore` reads | the biometric set changed, or (Android 12+) the screen lock was removed; the system deleted the key | restore from backup |
| `AuthenticationCanceled` | storage reads (and Android writes) | user dismissed the prompt | do nothing |
| `AuthenticationFailed` | storage reads | authentication failed, locked out, or biometrics changed | let them retry later |
| `AuthenticationUnavailable` | storage | no passcode or biometrics enrolled | ask them to set a passcode |
| `HardwareUnavailable` | the operations of `createHardwareStore` (`set`, `get`, `has`, `remove`) | no Secure Enclave, a software-only Android Keystore, no StrongBox with `requireStrongBox`, or no native module (web, Node, Expo Go) | fall back to `createKeychainStore` |
| `StorageFailed` | storage | the platform keychain / keystore refused or did not answer (`details.reason` may carry the native code); a failed read deleted nothing (a failed `remove` may have deleted the keys: see [Secure storage](../guides/secure-storage.md)) | retry; report |
| `Aborted` | async operations; `WalletProvider` (`/react`) operations | the `AbortSignal` fired; a provider operation was superseded by `lock()`, an unmount or a `vault` / `walletId` change (the wallet it produced is destroyed, nothing is saved) | |
| `Internal` | anywhere | unexpected failure (a bug) | please report it |

## Types

```ts
type WalletErrorCode = CoreErrorCode | LibraryErrorCode;

class WalletCoreError extends Error {
  name: string; // always 'WalletCoreError'
  readonly code: WalletErrorCode;
  readonly details: Readonly<{ count?: number; path?: string; chain?: string; reason?: string }>;
}
```

`cause` holds the original error (non-enumerable) for debugging. It can be
a raw native error: do not send it to analytics.
