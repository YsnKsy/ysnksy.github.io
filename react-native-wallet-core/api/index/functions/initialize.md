# Function: initialize()

> **initialize**(`wasm?`): `Promise`\<`void`\>

Defined in: api.ts:178

Loads the Rust core. A no-op on React Native (JSI loads it at startup).
On web and Node (WebAssembly), await it once before any other call,
passing the `.wasm` module.

```ts
import wasmUrl from '@ysnksy/react-native-wallet-core/wallet_core.wasm?url';
await initialize(wasmUrl);
```

## Parameters

### wasm?

[`CoreModuleSource`](../type-aliases/CoreModuleSource.md)

## Returns

`Promise`\<`void`\>
