# Class: CosmosSigner

Defined in: signers/cosmos.ts:85

Signs for one Cosmos SDK account: `SIGN_MODE_DIRECT` transactions,
legacy Amino JSON sign docs and ADR-036 messages. The address prefix and
key type come from the derivation options. Holds a copy of the key in
Rust memory: call `destroy()` when done.

## Example

```ts
const atom = wallet.getSigner('cosmos', { chainId: 'cosmoshub-4' });
try {
  const { txRaw } = atom.signDirect({
    bodyBytes,
    authInfoBytes,
    chainId: 'cosmoshub-4',
    accountNumber,
  });
} finally {
  atom.destroy();
}
```

## Extends

- `BaseSigner`\<[`CosmosSignerLike`](../../lowLevel/interfaces/CosmosSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`CosmosSignerLike`](../../lowLevel/interfaces/CosmosSignerLike.md)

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

***

### prefix

> `readonly` **prefix**: `string`

Defined in: signers/cosmos.ts:87

Bech32 prefix of [address](#address).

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

### keyType

#### Get Signature

> **get** **keyType**(): [`CosmosKeyType`](../type-aliases/CosmosKeyType.md)

Defined in: signers/cosmos.ts:95

##### Returns

[`CosmosKeyType`](../type-aliases/CosmosKeyType.md)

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

Defined in: signers/cosmos.ts:104

64-hex private key (Keplr's private key import).

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewAmino()

> **previewAmino**(`signDoc`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/cosmos.ts:135

Read-only view of the amino sign doc [signAmino](#signamino) would sign.

#### Parameters

##### signDoc

`string` \| `object`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewDirect()

> **previewDirect**(`request`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/cosmos.ts:119

Read-only view of the transaction [signDirect](#signdirect) would sign.

#### Parameters

##### request

[`CosmosDirectRequest`](../interfaces/CosmosDirectRequest.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewMessage()

> **previewMessage**(`message`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/cosmos.ts:150

Read-only ADR-036 message preview with invisible controls escaped.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signAmino()

> **signAmino**(`signDoc`): `string`

Defined in: signers/cosmos.ts:129

Signs a legacy amino JSON sign doc (`StdSignDoc`, cosmjs `signAmino`),
a string or an object. The signature covers its canonical form (sorted
keys). Returns the 64-byte `r ‖ s`, base64.

#### Parameters

##### signDoc

`string` \| `object`

#### Returns

`string`

***

### signDirect()

> **signDirect**(`request`): [`SignedCosmosDirect`](../interfaces/SignedCosmosDirect.md)

Defined in: signers/cosmos.ts:112

Signs a `SIGN_MODE_DIRECT` transaction (cosmjs `signDirect`). Both
parts are checked to be well-formed protobuf before signing.

#### Parameters

##### request

[`CosmosDirectRequest`](../interfaces/CosmosDirectRequest.md)

#### Returns

[`SignedCosmosDirect`](../interfaces/SignedCosmosDirect.md)

***

### signMessage()

> **signMessage**(`message`): `string`

Defined in: signers/cosmos.ts:144

ADR-036 signature of a message (Keplr `signArbitrary`): 64-byte
`r ‖ s`, base64. Verify with `verifyMessage('cosmos', …, { publicKey })`.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

`string`

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/cosmos.ts:99

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Overrides

`BaseSigner.toAccount`
