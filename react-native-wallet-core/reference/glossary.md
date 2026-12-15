# Glossary

**Account (BIP-44 sense).** A branch of the HD tree (`m/purpose'/coin'/account'`)
grouping addresses. In this library, `Account` is also the object
returned by `getAccount`: address, public key and path.

**Address type.** The script an address pays to on Bitcoin-like chains:
`legacy` (P2PKH), `nested-segwit` (P2SH-P2WPKH), `segwit` (P2WPKH),
`taproot` (P2TR).

**BIP-32.** Hierarchical deterministic wallets: deriving a tree of
secp256k1 keys from one seed.

**BIP-39.** Recovery phrases: encoding entropy as 12–24 words, and
stretching them (with an optional passphrase) into a seed.

**BIP-44 / 49 / 84 / 86.** Standard path layouts for legacy, nested
SegWit, native SegWit and Taproot accounts (the *purpose* segment).

**BIP-48.** Path layout for multisig cosigner keys: `m/48'/coin'/account'/2'` for P2WSH.

**BIP-87.** Script-independent path for descriptor multisig keys: `m/87'/coin'/account'/change/index`.

**BIP-85.** Deterministic child secrets (phrases, hex, WIF, xprv) derived from one wallet, all restored by its backup.

**BIP-174 (PSBT).** Partially Signed Bitcoin Transaction: a format that
carries an unsigned transaction plus everything a signer needs (previous
outputs, derivation paths).

**BIP-322.** Generic message signing for any Bitcoin address, by proving a virtual transaction spend; `smp…` (simple), `ful…` (full), `pof…` (proof of funds). Replaces the legacy `signmessage` (BIP-137), which has no Taproot support.

**BIP-380 (descriptor).** Output descriptor: text such as `wpkh([fp/84'/0'/0']xpub…/0/*)#checksum` describing exactly which scripts a wallet uses. BIP-389 adds multipath `<0;1>` for receive and change.

**Change address.** An address of the wallet's internal chain
(`…/1/index`) that receives the leftover of a Bitcoin-like payment.

**Derivation path.** The route from the master key to a key, e.g.
`m/44'/60'/0'/0/0`. `'` marks a hardened step.

**EIP-55.** Mixed-case checksum of Ethereum addresses.

**EIP-155.** Includes the chain id in a transaction signature to prevent
replay on other chains.

**EIP-191 (`personal_sign`).** Signing a message with a prefix that makes it
impossible to be a transaction.

**EIP-712.** Signing structured, typed data (`eth_signTypedData_v4`).

**EIP-1559.** Ethereum transaction type with a base fee and a priority
fee (`maxFeePerGas`, `maxPriorityFeePerGas`).

**EIP-2930.** Transaction type 1: legacy gas price plus an access list of pre-declared addresses and storage slots.

**EIP-7702.** Transaction type 4 (Pectra): an account signs an *authorization* delegating its code to a contract, turning it into a smart account.

**Fingerprint.** First 4 bytes of the hash of the master public key,
written as 8 hex characters; identifies a wallet in PSBTs and descriptors.

**Gap limit.** Number of consecutive unused addresses after which a wallet
stops scanning for activity (commonly 20).

**Hardened derivation.** A derivation step that needs the parent private
key; marked `'`. Exposing a child private key and the parent xpub does not
compromise siblings.

**Keystore (Web3 Secret Storage v3).** JSON file holding an Ethereum
private key encrypted with a password (scrypt or PBKDF2, AES-128-CTR).

**Mnemonic.** See recovery phrase.

**Passphrase ("25th word").** Optional BIP-39 secret combined with the
phrase; a different passphrase gives a different wallet.

**PDA.** Solana program-derived address: a valid address with no private
key, off the ed25519 curve.

**Recovery phrase.** The 12–24 words that restore a wallet. Whoever has
them has the funds.

**Seed.** The 64-byte value derived from the phrase and passphrase, root of
the HD tree.

**Signer.** In this library, an object holding one private key in native
memory (`EthereumSigner`, `UtxoSigner`, `SolanaSigner`, `TronSigner`,
`CosmosSigner`, `StellarSigner`).

**SEP-0005, SEP-23, SEP-53.** Stellar ecosystem proposals: the HD path
(`m/44'/148'/{index}'`), the StrKey encoding of keys and addresses (`G…`,
`M…`, `S…`), and signed messages.

**SLIP-0010.** HD derivation for curves other than secp256k1, used here
for Solana's and Stellar's ed25519 (hardened only).

**SLIP-39.** Shamir's secret sharing for wallet backups: the seed is split into shares (20–59 words) of which a threshold restores it, optionally in two levels (groups of shares). Used by Trezor, Keystone, Sparrow.

**SLIP-44.** Registry of coin types used in paths: 0 Bitcoin, 2 Litecoin,
3 Dogecoin, 5 Dash, 20 DigiByte, 60 Ethereum (and eth_secp256k1 Cosmos
chains: Injective, Evmos), 118 Cosmos Hub and most Cosmos SDK chains,
148 Stellar, 175 Ravencoin, 195 Tron, 501 Solana, 1 all testnets. A Cosmos
chain's coin type comes from its preset or the `coinType` option.

**SLIP-132.** Version bytes giving extended keys their prefix (`xpub`,
`ypub`, `zpub`, `Ltub`, `dgub`…), telling importers which address type to
use.

**TIP-191.** Tron's message signing scheme, the counterpart of EIP-191.

**UTXO.** Unspent transaction output: the "coins" a Bitcoin-like
transaction spends.

**WebAssembly (wasm).** Portable bytecode run by browsers and Node: the Rust core compiled for web and Node, with the same API as on React Native.

**WIF.** Wallet Import Format: a Base58Check encoding of a Bitcoin-like
private key with its network.

**xpub / extended public key.** A public key plus chain code, from which
all non-hardened child public keys (and addresses) can be derived.
Watch-only, but reveals the whole account's history.

**Zeroization.** Overwriting secret bytes in memory before freeing them, as
`destroy()` does.
