# Comparison

How this library relates to the usual ways of handling keys in a React
Native wallet. Facts as of December 2026; corrections welcome.

| | This library | JS crypto (viem / ethers / bitcoinjs / @solana/web3.js in RN) | Trust Wallet Core | Platform-specific native SDKs |
|---|---|---|---|---|
| Where keys live | Rust memory, zeroized; never in JS unless exported | JS heap (strings, `Uint8Array`), not wipeable | C++ memory | native memory |
| Chains | BTC, LTC, DOGE, DASH, DGB, RVN, EVM, Solana, Tron, Cosmos SDK, Stellar | one library per chain family | 60+ | usually one |
| RN integration | JSI (Hermes), New Architecture, Expo dev builds | pure JS, polyfills (`crypto`, `Buffer`) | community wrappers | per-SDK bridges |
| Performance of KDFs (scrypt, PBKDF2) | native, off the JS thread | JS, blocks or needs workers | native | native |
| Secure storage | `WalletVault` (Keychain / Keystore, Expo SecureStore, Secure Enclave / StrongBox-wrapped store) | bring your own | bring your own | varies |
| Web / Node | same core in WebAssembly | native | WebAssembly build | no |
| Bitcoin | PSBT, BIP-322, descriptors, P2WSH/Taproot Miniscript | bitcoinjs: full scripting | yes | varies |
| Backups | BIP-39, SLIP-39, BIP-85 | BIP-39 (libraries) | BIP-39 | varies |
| Use with viem / ethers / kit | adapters | native | no | no |
| Bundle impact | ~prebuilt native libs, small JS | large JS | large native | varies |
| Audit | **not yet** | viem, ethers, noble: audited | audited | varies |

## When to choose something else

- You need a chain this library does not support yet (TON, Sui, Aptos…):
  Trust Wallet Core or a chain-specific SDK.
- You need arbitrary Bitcoin scripts or miniscript policies beyond
  multisig: bitcoinjs-lib or BDK.
- You need an audited library today, for significant funds: wait for the
  independent audit on the [roadmap](../ROADMAP.md).

## When this library fits

- A React Native or Expo wallet that must keep keys out of the JS heap,
  across Bitcoin-like chains, EVM, Solana, Tron, Cosmos SDK chains and Stellar, with one API.
- Apps that already use viem, ethers or kit for RPC and transaction
  building, and want the keys and signing in native code (adapters).
