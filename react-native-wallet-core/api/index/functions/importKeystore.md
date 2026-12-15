# Function: importKeystore()

> **importKeystore**(`json`, `password`, `options?`): `Promise`\<[`EthereumSigner`](../classes/EthereumSigner.md)\>

Defined in: importKey.ts:123

Imports an Ethereum Web3 Secret Storage v3 keystore (geth, MetaMask,
MEW). scrypt / PBKDF2 run off the JS thread. Throws `WrongPassword`.

## Parameters

### json

`string`

### password

`string`

### options?

[`AsyncOptions`](../interfaces/AsyncOptions.md) = `{}`

## Returns

`Promise`\<[`EthereumSigner`](../classes/EthereumSigner.md)\>
