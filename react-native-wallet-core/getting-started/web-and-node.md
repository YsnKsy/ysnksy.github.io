# Web and Node (WebAssembly)

The Rust core also builds to WebAssembly, with the same API: Expo Web and
React Native Web apps, browser extensions, and Node backends (signature
verification, test suites) use the exact code that runs on the phone.

## Loading

Instantiating WebAssembly is asynchronous: await `initialize` once,
before any other call. Install the matching
`@ysnksy/react-native-wallet-core-assets-wasm` package and the exact
`@ubjs/wasm` version declared in the core package's optional peer
dependencies.

```ts
import { initialize, Wallet } from '@ysnksy/react-native-wallet-core';

// Vite
import wasmUrl from '@ysnksy/react-native-wallet-core-assets-wasm/wallet_core.wasm?url';
await initialize(wasmUrl);

// Node
import { readFileSync } from 'node:fs';
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
await initialize(
  readFileSync(require.resolve('@ysnksy/react-native-wallet-core-assets-wasm/wallet_core.wasm'))
);
```

The source can be a URL, a path (Node), a `Response`, bytes or a compiled
`WebAssembly.Module`.

On React Native the call is a no-op, so shared code can always make it.

**Metro (Expo Web, React Native Web)** picks `native.web.ts` automatically.
Register the `wasm` asset extension in `metro.config.js`
(`config.resolver.assetExts.push('wasm')`) and pass
`Asset.fromModule(require('@ysnksy/react-native-wallet-core-assets-wasm/wallet_core.wasm')).uri`
to `initialize`.

**Bundlers other than Metro (webpack, Vite…)**: the keychain store
(`stores/keychain.ts`, behind `createKeychainStore`) has a guarded
`require('react-native')` to detect the platform. Without `react-native`
installed, webpack may warn or fail to resolve it: alias it to `false` (or an
empty module) or mark it as external.

## Differences from React Native

- **No threads**: the "async" operations (`Wallet.fromMnemonic`, keystore
  import/export, SLIP-39 restore) run on the calling thread. In a browser,
  run the wallet in a Web Worker to keep the page responsive.
- **Storage**: `WalletVault` needs a `SecureStore`. Browsers have no
  equivalent of the Keychain; do not persist phrases in `localStorage`.
- **Randomness** comes from `crypto.getRandomValues`.

## Building it

```sh
rustup component add llvm-tools        # pinned in rust-toolchain.toml
cargo install wasm-bindgen-cli --version <rust/Cargo.lock version> --locked
yarn wasm:build                        # src/generated/wasm
yarn test:cross                        # the cross-implementation suite
```
