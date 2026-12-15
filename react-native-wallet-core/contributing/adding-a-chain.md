# Adding a chain

Chains are independent modules: a new one touches the Rust core, the HD
wallet, and the TypeScript facade, and nothing else.

## 1. Rust module: `rust/wallet-core/src/chains/<chain>/`

- `mod.rs`: address encoding/validation (`is_valid_<chain>_address`),
  default derivation path, message digest and free verification functions
  (`<chain>_verify_message` or `<chain>_recover_message_signer`).
- `signer.rs`: a `#[derive(uniffi::Object)]` signer holding its secret in
  `Zeroizing`, with `from_private_key`, `address`, `sign_message`,
  `sign_transaction`. Signing must never panic on input: return
  `WalletError` variants.
- Reuse `crate::ecdsa` (secp256k1 recovery, low-s check, `r‖s‖v` parsing)
  or `ed25519-dalek` (`verify_strict`) rather than new primitives.

Register it in `chains/mod.rs` and re-export the uniffi items in `lib.rs`.

## 2. HD wallet: `rust/wallet-core/src/hd.rs`

Add `derive_<chain>_signer(path)` and `derive_<chain>_address(path)`,
following `derive_tron_signer`: erase the extended private key after use.
Use SLIP-10 (`crate::slip10`) for ed25519 chains, BIP-32 otherwise.

## 3. Tests (required)

- Official or widely used vectors in `rust/wallet-core/tests/vectors/`,
  with their source and license recorded in its `README.md`.
- A cross-check against an independent implementation (a Rust crate as a
  dev-dependency, or the Node cross-implementation suite).
- Property tests in `src/proptests.rs` (sign → verify/recover roundtrip).
- A fuzz target in `rust/fuzz/fuzz_targets/` for every parser of untrusted
  input, added to the matrix of `.github/workflows/fuzz.yml`.

## 4. Bindings and TypeScript

```sh
yarn ubrn:ios   # regenerates src/generated and cpp/generated
```

Commit the generated files (CI fails if they differ). Then add the chain to
`Chain`/`CHAINS` in `src/chains.ts`, its signer wrapper in
`src/signers/<chain>.ts` (re-exported by `src/signers.ts` and listed in
`SignerFor`), the fake in `src/__tests__/fakeNative.ts` and the Jest mock,
and tests. `yarn typecheck` then lists every per-chain table that needs an
entry (`Record<AccountChain, …>` in `wallet.ts`, `importKey.ts`,
`chains.ts`; the chain tables of `addresses.ts` and `verify.ts`).

## 5. Documentation

A page in `docs/chains/` and the README's chain table, plus a Conventional
Commit with a `feat` or `fix` type for semantic-release.

## Design rules

- Secrets never cross the FFI boundary unless the user explicitly exports
  them (`exportMnemonic`, `exportPrivateKey`).
- Prefer pure, synchronous functions; expensive KDFs get an async variant
  that runs off the JS thread (`run_blocking`).
- Never accept malleable signatures silently: reject high-s where the chain
  does.
