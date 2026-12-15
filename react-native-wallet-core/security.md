# Security

This page turns the library's security model into concrete decisions for
your app. The authoritative policy, threat model and vulnerability
reporting process are in [SECURITY.md](../SECURITY.md): read it before
shipping.

> **Status: not externally audited.** Do not hold significant
> funds with it until an independent security audit has been published.

## What the library guarantees

- **Secrets stay in Rust.** Seeds and keys live in native memory, in
  buffers wiped on `destroy()` and on drop. JavaScript only holds handles.
- **Explicit exports only.** Secrets reach JavaScript only through
  `exportMnemonic`, `exportPrivateKey`, `exportKeypairJson` and
  `exportKeystore`.
- **OS randomness only** (`SecRandomCopyBytes` on iOS, `getrandom(2)` on
  Android). JavaScript randomness is never used.
- **Audited primitives**: libsecp256k1 (via rust-bitcoin), `ed25519-dalek`,
  RustCrypto hashes, KDFs and AES. No cryptography in JavaScript.
- **No network, no storage, no logging** in the core. Errors never carry
  key material.
- **Hostile input is bounded and parsed strictly**: keystore KDF costs are
  capped, PSBT UTXO data is cross-checked, Tron `txID`s are recomputed,
  Solana messages that are transactions are refused. Every parser is fuzzed
  continuously.
- **Device-only storage** through `WalletVault`: items never synced, never
  in backups, behind biometrics or the passcode.

## What your app must do

These are out of the library's reach. Most wallet losses come from here.

### 1. Show what is being signed

The core signs exactly the bytes it receives. A malicious dapp, a
compromised backend or a bug can hand it a transaction that drains the
wallet. The signers expose a common preview shape before signature:
`EthereumSigner.previewTransaction`, `previewAuthorization`,
`previewTypedData` and `previewMessage`; `UtxoSigner.previewPsbt` and
`previewMessage`; `SolanaSigner.previewTransaction` and `previewMessage`;
`TronSigner.previewTransaction` and `previewMessage`;
`CosmosSigner.previewDirect`, `previewAmino` and `previewMessage`;
`StellarSigner.previewTransaction` and `previewMessage`. For an HD wallet
PSBT,
use `Wallet.previewPsbt(psbt, { chain, network })` with the same chain and
network you pass to `Wallet.signPsbt`.

Render **every** action in the preview. `decoded` means the listed fields
were parsed; it does not mean they are safe. `unknown` means some action
could not be interpreted and must not be described as a known transfer.
Require app-specific decoding or block signing when an action is unknown.
Give `high-risk` actions a prominent warning and require explicit approval.
The preview and signing call must use the same unchanged input object or
string.

The core currently decodes native-value EVM transfers, Solana System
Program transfers, Tron TRX transfers, and PSBT outputs. Contract calls,
contract deployments, most Solana instructions, and non-transfer Tron
contracts remain unknown. EIP-712 previews show the domain, primary type,
message and digest but classify the action as unknown: Permit-style typed
signatures can move tokens without a transaction. EIP-7702 authorizations
are marked high risk because the delegate gets **full control of the
account**. Only sign delegations to contracts your app vetted, never one
supplied by a dapp, and avoid `chainId: 0` (valid on every chain).

For PSBTs, show every input and output. Before signing, show the fee only
when input amounts come from matching previous transactions. `witness_utxo`
amounts are unverified at preview time, including for Taproot: the Taproot
signature has not yet been produced. Check change outputs against the
wallet's own descriptor.
Read [the signing preview guide](guides/signing-previews.md) for the API
shape and supported decoding.

### 2. Verify air-gapped responses

BC-UR checks fragment checksums and `AirGapQrDecoder` bounds QR payload
sizes. Those checks only protect transport and resource use. For Bitcoin,
compare the returned PSBT's unsigned transaction to the request, verify each
signature, preview the transaction, and only then finalize or broadcast. For
EIP-4527, match the request UUID and recover the signature's signer address
against the expected account. A QR response is not proof that the device
signed the intended request.

### 3. Gate exports behind fresh authentication

Ask for biometrics or the passcode immediately before `exportMnemonic`,
`exportPrivateKey` and `revealMnemonic`, even when the app is already
unlocked.

### 4. Keep `requireAuthentication: true`

That is the `WalletVault.saveWallet` default. Use the stricter
`biometryCurrentSetOrPasscode` (or Expo's store) only once the user has a
verified backup: a biometric change makes the item unreadable.

### 5. Destroy wallets and signers

Call `destroy()` on signers right after use, and on the wallet when the
user locks the app or it goes to the background
([pattern](guides/integration-patterns.md#lock-when-the-app-goes-to-the-background)).

### 6. Treat exported strings as radioactive

JavaScript strings cannot be wiped. Never put a phrase or key in:
a state store (Redux, Zustand…), AsyncStorage / MMKV, logs, analytics,
crash reports, navigation params, or the clipboard without a timeout.

### 7. Protect sensitive screens

Block screenshots and recording (`FLAG_SECURE` on Android) and cover the
app switcher snapshot on iOS for screens that show a phrase or key.

### Treat backups like the phrase

SLIP-39 shares (`splitSlip39`) and BIP-85 children (`deriveBip85*`) are
secrets: gate them behind fresh authentication and protect the screens
that show them, exactly like `exportMnemonic`. A SLIP-39 passphrase cannot
be checked: a wrong one restores another, empty wallet.

### Web and Node

The WebAssembly build has no secure storage and runs in the page's
process: anything with script access to the page (an extension, an XSS)
reaches the API. Run it in a Web Worker with a strict CSP, and never keep
phrases in `localStorage`.

### 8. Validate addresses and chain ids

Use `isValidAddress` on any address the user types or pastes. For EVM,
take `chainId` from your own configuration and check any dapp-supplied
value against it.

### 9. Pin and review upgrades

Pin the exact version, read the changelog and release notes before
upgrading, and only install from the official registry (see
[Releasing](contributing/releasing.md#reproducibility-and-verification)).

## Known limitation: native copies of strings on JSI

Upstream issue pending. <!-- TODO: link the uniffi-bindgen-react-native issue once it is opened. -->

On iOS and Android, the bridge generated by uniffi-bindgen-react-native
0.31.0-8 copies each string argument into a native buffer that is never
freed or wiped. A phrase or passphrase passed to the core stays readable in
native memory until the bridge is fixed upstream. `WalletVault.saveWallet` and
`unlock` also pass the phrase through the core, so they add copies too. This
does not apply to the WebAssembly build. Reduce the exposure by:

- creating the `Wallet` once and reusing it, since every
  `Wallet.fromMnemonic`, `Wallet.create` or `WalletVault.unlockWallet` sends the
  phrase across the bridge again;
- unlocking once per session rather than for each operation.

The store backend does not reduce these copies; it only protects the phrase
at rest. The hardware store's TurboModule carries its value as a JS string,
and copies on that path were not assessed and may exist.

Details in [SECURITY.md](../SECURITY.md#known-limitations).

## Out of scope

The library does not protect against: a jailbroken or rooted device,
malware with accessibility or debugging access, a malicious keyboard, a
compromised JavaScript bundle or dependency (it can call the same API as
you), RPC trust and broadcast concerns, and physical side channels. See
the threat model in [SECURITY.md](../SECURITY.md#threat-model).

## Reporting a vulnerability

Do not open a public issue. Use GitHub's private vulnerability reporting
(*Security → Report a vulnerability* on the repository). Details in
[SECURITY.md](../SECURITY.md#reporting-a-vulnerability).
