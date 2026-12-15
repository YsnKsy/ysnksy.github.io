# Function: importPrivateKey()

> **importPrivateKey**\<`C`\>(`chain`, `privateKey`, `options?`): [`SignerFor`](../type-aliases/SignerFor.md)\<`C`\>

Defined in: importKey.ts:62

Imports a single private key:
- `ethereum`, `tron`: 64 hex characters, `0x` optional
- `solana`: base58 64-byte keypair (Phantom) or JSON array (solana-keygen)
- `bitcoin`, `litecoin`, `dogecoin`, `dash`, `digibyte`, `ravencoin`: WIF
- `cosmos`: 64 hex characters, under the options' prefix and key type
- `stellar`: secret seed `S…`

## Type Parameters

### C

`C` *extends* [`Chain`](../type-aliases/Chain.md)

## Parameters

### chain

`C`

### privateKey

`string`

### options?

`C` *extends* [`UtxoChain`](../type-aliases/UtxoChain.md) ? [`ImportUtxoKeyOptions`](../interfaces/ImportUtxoKeyOptions.md) : `C` *extends* `"cosmos"` ? [`ImportCosmosKeyOptions`](../type-aliases/ImportCosmosKeyOptions.md) : `never`

## Returns

[`SignerFor`](../type-aliases/SignerFor.md)\<`C`\>
