# Class: UtxoSigner

Defined in: signers/utxo.ts:86

Signs for one key of a Bitcoin-like chain (Bitcoin, Litecoin, Dogecoin,
Dash, DigiByte, Ravencoin): PSBTs and messages (BIP-322 or legacy
`signmessage`). Holds a copy of the key in Rust memory: call `destroy()`
when done.

## Example

```ts
const btc = wallet.getSigner('bitcoin');
try {
  const { rawTransaction } = btc.signPsbt(psbtBase64);
  if (rawTransaction) await broadcast(rawTransaction);
} finally {
  btc.destroy();
}
```

## Extends

- `BaseSigner`\<[`UtxoSignerLike`](../../lowLevel/interfaces/UtxoSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`UtxoSignerLike`](../../lowLevel/interfaces/UtxoSignerLike.md)

Defined in: signers/base.ts:34

#### Inherited from

`BaseSigner.native`

***

### network

> `readonly` **network**: [`Network`](../type-aliases/Network.md)

Defined in: signers/utxo.ts:87

***

### path?

> `readonly` `optional` **path?**: `string`

Defined in: signers/base.ts:33

Derivation path, when derived from an HD wallet.

#### Inherited from

`BaseSigner.path`

## Accessors

### address

#### Get Signature

> **get** **address**(): `string`

Defined in: signers/base.ts:43

Still readable after `destroy()`.

##### Returns

`string`

#### Inherited from

`BaseSigner.address`

***

### addressType

#### Get Signature

> **get** **addressType**(): [`AddressType`](../type-aliases/AddressType.md)

Defined in: signers/utxo.ts:100

##### Returns

[`AddressType`](../type-aliases/AddressType.md)

***

### isDestroyed

#### Get Signature

> **get** **isDestroyed**(): `boolean`

Defined in: signers/base.ts:51

##### Returns

`boolean`

#### Inherited from

`BaseSigner.isDestroyed`

***

### publicKey

#### Get Signature

> **get** **publicKey**(): `string`

Defined in: signers/base.ts:47

##### Returns

`string`

#### Inherited from

`BaseSigner.publicKey`

## Methods

### \[dispose\]()

> **\[dispose\]**(): `void`

Defined in: signers/base.ts:27

Same as `destroy()`, for explicit resource management: `using x = …`
destroys it at the end of the block. Defined only where the runtime has
`Symbol.dispose` (Hermes may not: call `destroy()` there).

#### Returns

`void`

#### Inherited from

`BaseSigner.[dispose]`

***

### destroy()

> **destroy**(): `void`

Defined in: signers/base.ts:69

Wipes the private key from native memory. Further signing or export
throws `WalletDestroyed`. Call it as soon as the signer is not needed.

#### Returns

`void`

#### Inherited from

`BaseSigner.destroy`

***

### exportPrivateKey()

> **exportPrivateKey**(): `string`

Defined in: signers/utxo.ts:113

Private key in Wallet Import Format.

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewMessage()

> **previewMessage**(`message`, `options?`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/utxo.ts:130

Read-only BIP-322 or legacy message preview.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

##### options?

[`SignUtxoMessageOptions`](../interfaces/SignUtxoMessageOptions.md) = `{}`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewPsbt()

> **previewPsbt**(`psbt`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/utxo.ts:152

Lists PSBT inputs and outputs; a fee needs verified previous transactions.

#### Parameters

##### psbt

`string`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signMessage()

> **signMessage**(`message`, `options?`): `string`

Defined in: signers/utxo.ts:118

Signs a message; returns the base64 signature (BIP-322 or legacy).

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

##### options?

[`SignUtxoMessageOptions`](../interfaces/SignUtxoMessageOptions.md) = `{}`

#### Returns

`string`

***

### signPsbt()

> **signPsbt**(`psbt`, `options?`): [`SignedPsbt`](../interfaces/SignedPsbt.md)

Defined in: signers/utxo.ts:165

Signs the inputs of a BIP-174 PSBT (base64) that belong to this key.

#### Parameters

##### psbt

`string`

##### options?

[`SignPsbtOptions`](../interfaces/SignPsbtOptions.md) = `{}`

#### Returns

[`SignedPsbt`](../interfaces/SignedPsbt.md)

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/utxo.ts:104

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Overrides

`BaseSigner.toAccount`
