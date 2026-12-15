# Troubleshooting and FAQ

## Installation

### `401 Unauthorized` / `404 Not Found` when installing

The packages are public on npmjs.com and need no token.

- Remove any `@ysnksy:registry=https://npm.pkg.github.com` line from
  `.npmrc`, or `npmScopes.ysnksy` from `.yarnrc.yml`, left from an older
  setup: it sends the install to GitHub Packages.
- Check the version exists (`npm view @ysnksy/react-native-wallet-core versions`)
  and that the core and asset packages use the same one.

### The native module cannot be found

Errors like *TurboModuleRegistry.getEnforcing(...): 'ReactNativeWalletCore'
could not be found*:

- Rebuild the native app after installing (`pod install`, then build);
  a Metro reload is not enough.
- Expo: you are in Expo Go. Use a development build.
- The app must use the New Architecture (the default since React Native
  0.76).
- On web (Expo Web, React Native Web) the core runs as WebAssembly: see
  [Web and Node](getting-started/web-and-node.md).

### iOS build fails with missing `WalletCoreFramework`

When working from a clone of this repository (not the published
package), the native libraries are not committed: run `yarn ubrn:ios`
first. The published package contains them.

### The app grows a lot

The core is a static library linked into the app; only the code used is
kept. Expect a few MB per architecture after linking. Ship App Bundles /
App Thinning so each device downloads only its architecture.

## Runtime

### Unlock is slow

`Wallet.fromMnemonic` / `vault.unlockWallet` run PBKDF2 (2 048 rounds of
HMAC-SHA512). It runs off the JS thread, so the UI stays responsive; show
a spinner. It is much slower in debug builds of the Rust core
(`yarn ubrn:ios` without `--release`) than in the published package.

### `exportKeystore` takes a second and lots of memory

The `standard` strength uses scrypt with ≈256 MiB, like geth and MetaMask.
Use `{ strength: 'light' }` only with a strong password.

### Different addresses than another wallet

Same phrase, different addresses usually means a different path or
passphrase:

- **Passphrase.** A missing or different BIP-39 passphrase gives another
  wallet.
- **Solana.** Phantom uses `m/44'/501'/i'/0'` (the default here);
  `solana-keygen` and Ledger use `m/44'/501'/i'`: pass `path`.
- **Ethereum.** Ledger Live uses `m/44'/60'/i'/0/0`: pass `path`.
- **Bitcoin.** Check the address type: `segwit` (`bc1q`, default),
  `taproot` (`bc1p`), `nested-segwit` (`3…`), `legacy` (`1…`).
- **Litecoin legacy P2SH.** Old `3…` Litecoin addresses are accepted when
  validating; new ones are `M…`.

### `WalletDestroyed`

You called a method after `destroy()`. Unlock again, or derive a new signer.
Note that signers are destroyed independently from their wallet.

### `SigningFailed: no input pays to this key`

The PSBT has no input this key or wallet can sign:

- For `wallet.signPsbt`, inputs need `bip32_derivation` (or
  `tap_key_origins`) with this wallet's `fingerprint`.
- The address type differs: a `segwit` signer cannot sign a Taproot input.
- Testnet PSBT with a mainnet signer, or the reverse.

### `InvalidPsbt` on a legacy input

Legacy (P2PKH) inputs need `non_witness_utxo`, the full previous
transaction: their signatures do not commit to the amount, so the library
verifies it.

### `personal_sign` signature does not verify

The dapp sent the message as `0x`-hex and you signed the hex text. Convert
it to bytes first:
[Ethereum](chains/ethereum.md#messages-personal_sign-eip-191).

### `InvalidArgument: … must be a non-negative safe integer`

A wei amount was passed as a `number` above 2⁵³. Use a `bigint` or a
string.

### `SigningFailed` on a Solana message

The bytes parse as a Solana transaction, so `signMessage` refuses them on
purpose. Use `signTransaction`.

### `wasm module not initialised` (web, Node)

A call reached the core before `initialize(wasm)` resolved. Await it
once at startup; see [Web and Node](getting-started/web-and-node.md).
`required export … not found` or `is a stub` means the `.wasm` file and the
JavaScript come from different versions: reinstall the package.

### `verifyMessage` returns `false` for a valid-looking signature

- Ethereum: the message was signed as hex text instead of bytes (see
  above), or the signature is high-s (rejected for messages and typed data, as clients do).
- Bitcoin: check the address type. Taproot only has BIP-322 signatures;
  `verifyUtxoMessage` returns `inconclusive` for scripts this library does
  not evaluate.
- Solana: the signature must be base58 and the message the exact bytes.

### `InvalidShare` when restoring SLIP-39 shares

`details.reason` tells which: a mistyped word (checksum), shares of
different backups (their first two words differ), or not enough shares
for a group or for the group threshold. Duplicates are refused too.

### A SLIP-39 restore gives an empty wallet

The passphrase differs from the one used to split: SLIP-39 then restores
another valid wallet, by design. Try the passphrase again.

### `InvalidDescriptor`

Wrong checksum (the part after `#`), keys for another network
(`tpub` vs `xpub`), or a construct not supported (see
[Descriptors and multisig](guides/multisig-and-descriptors.md)).

### Keychain writes fail on the iOS simulator in Release

An unsigned build has no entitlements. Sign ad hoc:
`CODE_SIGN_IDENTITY=-`.

### `VaultItemInvalidated` after adding a fingerprint

Expected with `createExpoSecureStore` (and the
`biometryCurrentSetOrPasscode` access control): the system deleted the key.
Restore from the recovery phrase. Use `createKeychainStore` with the
default access control if you need items to survive biometric changes.

### `AuthenticationUnavailable`

The device has no passcode (or no enrolled biometrics for a
biometrics-only item). Ask the user to set a passcode.

## FAQ

**Does the library talk to the network?** No. It never fetches or
broadcasts; you bring your own RPC, indexer or backend.

**Where is the phrase stored?** Nowhere, unless you use `WalletVault`,
which writes to the iOS Keychain / Android Keystore through the adapter
you pass.

**Can I use it with Expo Go?** No. Development builds only.

**Can I use it on the web?** Yes: browsers, Expo Web, React Native Web and
Node run the same core as WebAssembly, without secure storage. See
[Web and Node](getting-started/web-and-node.md).

**Does it support air-gapped hardware wallets?** Yes, through BC-UR QR
transport in the `/airgap` entry point. Bitcoin PSBTs use `crypto-psbt`,
Bitcoin accounts use `crypto-account`, and EVM requests use EIP-4527. The
camera and QR renderer belong to the app; see
[Air-gapped signing](guides/air-gapped-signing.md). USB and Bluetooth
hardware transports are not included.

**Which EVM chains?** All of them: set `chainId`.

**Is it audited?** Not yet; see [Security](security.md).

**How do I report a vulnerability?** Privately, via GitHub's *Report a
vulnerability*: [SECURITY.md](../SECURITY.md#reporting-a-vulnerability).
