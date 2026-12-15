# Class: TronSigner

Defined in: signers/tron.ts:38

Signs Tron transactions (`raw_data_hex`, as TronWeb builds them) and
TIP-191 messages with one secp256k1 key. Holds a copy of the key in Rust
memory: call `destroy()` when done.

## Example

```ts
const trx = wallet.getSigner('tron');
try {
  const { txid, signature } = trx.signTransaction(tx.raw_data_hex);
} finally {
  trx.destroy();
}
```

## Extends

- `BaseSigner`\<[`TronSignerLike`](../../lowLevel/interfaces/TronSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`TronSignerLike`](../../lowLevel/interfaces/TronSignerLike.md)

Defined in: signers/base.ts:34

#### Inherited from

`BaseSigner.native`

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

Defined in: signers/tron.ts:45

64-hex private key, as TronLink imports it.

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewMessage()

> **previewMessage**(`message`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/tron.ts:69

Read-only TIP-191 message preview with invisible controls escaped.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewTransaction()

> **previewTransaction**(`rawDataHex`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/tron.ts:56

Read-only view of Tron raw_data_hex, the exact bytes whose hash is signed.

#### Parameters

##### rawDataHex

`string`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signMessage()

> **signMessage**(`message`): `string`

Defined in: signers/tron.ts:63

TIP-191 message signature (TronWeb `signMessageV2`).

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

`string`

***

### signTransaction()

> **signTransaction**(`rawDataHex`): [`SignedTronTransaction`](../interfaces/SignedTronTransaction.md)

Defined in: signers/tron.ts:50

Signs `raw_data_hex` (TronWeb). The txid is recomputed, never trusted.

#### Parameters

##### rawDataHex

`string`

#### Returns

[`SignedTronTransaction`](../interfaces/SignedTronTransaction.md)

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/base.ts:56

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Inherited from

`BaseSigner.toAccount`
