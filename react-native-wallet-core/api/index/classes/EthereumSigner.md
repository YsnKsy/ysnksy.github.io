# Class: EthereumSigner

Defined in: signers/evm.ts:342

Signs for Ethereum and every EVM chain (the network is the transaction's
`chainId`): transactions of every type, EIP-191 messages, EIP-712 typed
data and EIP-7702 authorizations. Holds a copy of one private key in Rust
memory: call `destroy()` when done.

## Example

```ts
const eth = wallet.getSigner('ethereum');
try {
  const { rawTransaction } = eth.signTransaction({
    chainId: 1,
    nonce: 7,
    gasLimit: 21_000,
    maxFeePerGas: 30_000_000_000n,
    maxPriorityFeePerGas: 1_500_000_000n,
    to: '0x…',
    value: 10n ** 17n,
  });
} finally {
  eth.destroy();
}
```

## Extends

- `BaseSigner`\<[`EvmSignerLike`](../../lowLevel/interfaces/EvmSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`EvmSignerLike`](../../lowLevel/interfaces/EvmSignerLike.md)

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

### exportKeystore()

> **exportKeystore**(`password`, `options?`): `Promise`\<`string`\>

Defined in: signers/evm.ts:357

Encrypted Web3 Secret Storage v3 JSON (geth, MetaMask, MEW). Computed
on a background thread: the JS thread stays responsive.

#### Parameters

##### password

`string`

##### options?

[`ExportKeystoreOptions`](../interfaces/ExportKeystoreOptions.md) = `{}`

#### Returns

`Promise`\<`string`\>

***

### exportPrivateKey()

> **exportPrivateKey**(): `string`

Defined in: signers/evm.ts:349

`0x`-hex private key, as MetaMask imports it.

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewAuthorization()

> **previewAuthorization**(`authorization`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/evm.ts:384

Read-only view of an EIP-7702 delegation before it is signed.

#### Parameters

##### authorization

[`AuthorizationRequest`](../interfaces/AuthorizationRequest.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewMessage()

> **previewMessage**(`message`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/evm.ts:418

Read-only EIP-191 message preview, with invisible controls escaped.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewTransaction()

> **previewTransaction**(`tx`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/evm.ts:405

Read-only view of a transaction using the core's signing parser.

#### Parameters

##### tx

[`EvmTransactionRequest`](../type-aliases/EvmTransactionRequest.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewTypedData()

> **previewTypedData**(`typedData`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/evm.ts:429

Read-only EIP-712 view; the schema stays unknown until the app decodes it.

#### Parameters

##### typedData

`string` \| `object`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signAuthorization()

> **signAuthorization**(`authorization`): [`SignedAuthorization`](../interfaces/SignedAuthorization.md)

Defined in: signers/evm.ts:376

Signs an EIP-7702 authorization (Pectra), to put in the
`authorizationList` of a type-4 transaction: this account then runs the
delegate contract's code. Show the user which contract they delegate
to: a malicious delegate can drain the account.

#### Parameters

##### authorization

[`AuthorizationRequest`](../interfaces/AuthorizationRequest.md)

#### Returns

[`SignedAuthorization`](../interfaces/SignedAuthorization.md)

***

### signMessage()

> **signMessage**(`message`): `string`

Defined in: signers/evm.ts:412

EIP-191 `personal_sign`. Returns the 65-byte `0x`-hex signature.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

`string`

***

### signTransaction()

> **signTransaction**(`tx`): [`SignedEvmTransaction`](../interfaces/SignedEvmTransaction.md)

Defined in: signers/evm.ts:398

Signs an EIP-1559 (default), legacy EIP-155, EIP-2930 or EIP-7702
transaction.

#### Parameters

##### tx

[`EvmTransactionRequest`](../type-aliases/EvmTransactionRequest.md)

#### Returns

[`SignedEvmTransaction`](../interfaces/SignedEvmTransaction.md)

***

### signTypedData()

> **signTypedData**(`typedData`): `string`

Defined in: signers/evm.ts:423

EIP-712 `eth_signTypedData_v4`: JSON string or object.

#### Parameters

##### typedData

`string` \| `object`

#### Returns

`string`

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/base.ts:56

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Inherited from

`BaseSigner.toAccount`
