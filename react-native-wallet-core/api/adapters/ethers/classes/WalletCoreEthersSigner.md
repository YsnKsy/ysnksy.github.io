# Class: WalletCoreEthersSigner\<S\>

Defined in: adapters/ethers.ts:48

`signer`: an `EthereumSigner` by default, or any object with its
`address` and signing methods; `S` keeps its type on `.signer`.

## Extends

- `AbstractSigner`

## Type Parameters

### S

`S` *extends* [`EthereumAdapterSigner`](../../viem/type-aliases/EthereumAdapterSigner.md) = [`EthereumSigner`](../../../index/classes/EthereumSigner.md)

## Constructors

### Constructor

> **new WalletCoreEthersSigner**\<`S`\>(`signer`, `provider?`): `WalletCoreEthersSigner`\<`S`\>

Defined in: adapters/ethers.ts:53

#### Parameters

##### signer

`S`

##### provider?

`Provider` \| `null` = `null`

#### Returns

`WalletCoreEthersSigner`\<`S`\>

#### Overrides

`AbstractSigner.constructor`

## Properties

### signer

> `readonly` **signer**: `S`

Defined in: adapters/ethers.ts:51

## Methods

### authorize()

> **authorize**(`request`): `Promise`\<`Authorization`\>

Defined in: adapters/ethers.ts:154

Signs an EIP-7702 authorization. A missing `chainId` or `nonce` is
filled from the provider; without a provider both are required.

#### Parameters

##### request

`AuthorizationRequest`

#### Returns

`Promise`\<`Authorization`\>

#### Overrides

`AbstractSigner.authorize`

***

### connect()

> **connect**(`provider`): `WalletCoreEthersSigner`\<`S`\>

Defined in: adapters/ethers.ts:62

Returns the signer connected to %%provider%%.

 This may throw, for example, a Signer connected over a Socket or
 to a specific instance of a node may not be transferrable.

#### Parameters

##### provider

`Provider` \| `null`

#### Returns

`WalletCoreEthersSigner`\<`S`\>

#### Overrides

`AbstractSigner.connect`

***

### getAddress()

> **getAddress**(): `Promise`\<`string`\>

Defined in: adapters/ethers.ts:58

Resolves to the Signer address.

#### Returns

`Promise`\<`string`\>

#### Overrides

`AbstractSigner.getAddress`

***

### signMessage()

> **signMessage**(`message`): `Promise`\<`string`\>

Defined in: adapters/ethers.ts:122

EIP-191 `personal_sign` signature, `0x`-hex.

#### Parameters

##### message

`string` \| `Uint8Array`\<`ArrayBufferLike`\>

#### Returns

`Promise`\<`string`\>

#### Overrides

`AbstractSigner.signMessage`

***

### signTransaction()

> **signTransaction**(`request`): `Promise`\<`string`\>

Defined in: adapters/ethers.ts:70

Signs an ethers `TransactionRequest` and returns the serialized signed
transaction. Fields ethers would drop are refused (`InvalidArgument`).

#### Parameters

##### request

`TransactionRequest`

#### Returns

`Promise`\<`string`\>

#### Overrides

`AbstractSigner.signTransaction`

***

### signTypedData()

> **signTypedData**(`domain`, `types`, `value`): `Promise`\<`string`\>

Defined in: adapters/ethers.ts:127

EIP-712 signature, `0x`-hex; ENS names are resolved through the provider.

#### Parameters

##### domain

`TypedDataDomain`

##### types

`Record`\<`string`, `TypedDataField`[]\>

##### value

`Record`\<`string`, `unknown`\>

#### Returns

`Promise`\<`string`\>

#### Overrides

`AbstractSigner.signTypedData`
