# react-native-wallet-core documentation

![react-native-wallet-core](assets/banner-light.svg#gh-light-mode-only)
![react-native-wallet-core](assets/banner-dark.svg#gh-dark-mode-only)

Non-custodial, multi-chain wallet core for React Native. Keys are created,
derived and used for signing in Rust, exposed to JavaScript over JSI. The
core never touches the network or storage: your app fetches balances,
builds transactions and broadcasts them; this library holds the secrets and
signs.

> **Status: not externally audited.** Read the
> [security guide](security.md) before holding real funds with it.

## Start here

| Page | What it covers |
|---|---|
| [Installation](getting-started/installation.md) | Install from npm, React Native CLI apps, requirements |
| [Expo](getting-started/expo.md) | Development builds, `expo-secure-store` |
| [Quick start](getting-started/quick-start.md) | Create → back up → store → unlock → derive → sign → lock, end to end |
| [Web and Node](getting-started/web-and-node.md) | The same core in WebAssembly: Expo Web, browsers, backends |
| [Recipes](recipes/README.md) | Complete, tested code per task: backups, biometrics, viem, kit, bitcoinjs, Jest; Expo Router, Zustand, React Query |

## Guides

| Page | What it covers |
|---|---|
| [Core concepts](guides/concepts.md) | Recovery phrases, HD derivation, paths, address types, the memory model |
| [Wallets and accounts](guides/wallets-and-accounts.md) | `Wallet`, accounts, scanning, xpubs, fingerprints |
| [Secure storage](guides/secure-storage.md) | `WalletVault`, Keychain / Keystore, Expo, custom stores |
| [Importing and exporting](guides/import-export.md) | Private keys, keystores, WIF, phrases, xpubs |
| [Integration patterns](guides/integration-patterns.md) | React state, locking on background, abort, testing |
| [Message signatures](guides/signatures.md) | Sign, verify and recover on every chain; BIP-322 |
| [Signing previews](guides/signing-previews.md) | Inspect transactions, typed data and messages before signing |
| [Air-gapped signing](guides/air-gapped-signing.md) | BC-UR animated QR, PSBTs, account import and EIP-4527 |
| [Backups](guides/backups.md) | SLIP-39 Shamir shares, BIP-85 child wallets |
| [Descriptors and multisig](guides/multisig-and-descriptors.md) | Watch-only export, P2WSH and Taproot multisig, Miniscript policies |
| [Library adapters](guides/adapters.md) | viem, ethers, @solana/kit, bitcoinjs-lib |
| [Testing](guides/testing.md) | The bundled Jest mock, real crypto in Node, end to end |

## Chains

| Page | What it covers |
|---|---|
| [Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin](chains/bitcoin.md) | Address types, PSBT signing, xpubs, WIF |
| [Ethereum and EVM chains](chains/ethereum.md) | EIP-1559 / legacy transactions, `personal_sign`, EIP-712, keystores |
| [Solana](chains/solana.md) | Legacy and v0 transactions, messages, Phantom / solana-keygen keys |
| [Tron](chains/tron.md) | `raw_data_hex` signing, TIP-191 messages |
| [Cosmos SDK](chains/cosmos.md) | presets, `SIGN_MODE_DIRECT` and amino signing, ADR-036 messages |
| [Stellar](chains/stellar.md) | Transaction envelopes, fee-bumps, SEP-53 messages, `S…` seeds |

## Reference

| Page | What it covers |
|---|---|
| [API reference](reference/api.md) | Every export of the package, with signatures |
| [Errors](reference/errors.md) | Every error code, when it is thrown and what to do |
| [Glossary](reference/glossary.md) | BIP-32, PSBT, SLIP-0010, WIF… |
| [Migrating from 0.3 to 1.0](migration.md) | Removed internals, renamed vault methods, async `splitSlip39` |

## Going further

| Page | What it covers |
|---|---|
| [Security](security.md) | Threat model in practice, integration checklist |
| [Architecture](internals/architecture.md) | How the Rust core, uniffi bindings and the TypeScript layer fit together |
| [Development](contributing/development.md) | Building from source, tests, fuzzing, end-to-end tests |
| [Releasing](contributing/releasing.md) | Release pipeline and package verification |
| [Versioning](contributing/versioning.md) | Semver policy, public API, supported platforms |
| [Reproducible builds](contributing/reproducible-builds.md) | Rebuilding and verifying release binaries |
| [Adding a chain](contributing/adding-a-chain.md) | Extending the core with a new chain |
| [Comparison](comparison.md) | How this library differs from the alternatives |
| [Roadmap](../ROADMAP.md), [Governance](../GOVERNANCE.md) | Direction and decision making |
| [Troubleshooting and FAQ](troubleshooting.md) | Common errors and questions |

## Supported chains at a glance

| Chain | Accounts | Import | Export | Sign |
|---|---|---|---|---|
| Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin | legacy, nested SegWit, SegWit, Taproot (BTC only) | WIF | WIF, xpub / ypub / zpub, descriptors | PSBT (P2WSH and Taproot script-path Miniscript), BIP-322 / legacy messages |
| Ethereum / every EVM chain | EIP-55 | hex key, keystore v3 | hex key, keystore v3 | EIP-1559, EIP-2930, EIP-7702, legacy EIP-155, `personal_sign`, EIP-712 |
| Solana | ed25519 (SLIP-0010) | base58, JSON array | base58, JSON array | transactions (legacy, v0), messages |
| Tron | `T…` | hex key | hex key | `raw_data_hex`, TIP-191 messages |
| Cosmos SDK | bech32 per chain (19 presets), `secp256k1` and `eth_secp256k1` | hex key | hex key | `SIGN_MODE_DIRECT`, amino JSON, ADR-036 messages |
| Stellar | ed25519 (SEP-0005), `G…` / `M…` | `S…` seed | `S…` seed | envelopes (classic operations, fee-bump), SEP-53 messages |
