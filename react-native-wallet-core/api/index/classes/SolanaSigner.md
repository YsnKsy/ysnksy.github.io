# Class: SolanaSigner

Defined in: signers/solana.ts:41

Signs Solana transactions (legacy and v0, base64 wire format) and
off-chain messages with one ed25519 key. Holds a copy of the key in Rust
memory: call `destroy()` when done.

## Example

```ts
const sol = wallet.getSigner('solana');
try {
  const { transaction, fullySigned } = sol.signTransaction(unsignedBase64);
  if (fullySigned) await sendTransaction(transaction);
} finally {
  sol.destroy();
}
```

## Extends

- `BaseSigner`\<[`SolanaSignerLike`](../../lowLevel/interfaces/SolanaSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`SolanaSignerLike`](../../lowLevel/interfaces/SolanaSignerLike.md)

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

### exportKeypairJson()

> **exportKeypairJson**(): `string`

Defined in: signers/solana.ts:53

64-byte keypair as a JSON array (solana-keygen file format).

#### Returns

`string`

***

### exportPrivateKey()

> **exportPrivateKey**(): `string`

Defined in: signers/solana.ts:48

64-byte keypair, base58 (Phantom export format).

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewMessage()

> **previewMessage**(`message`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/solana.ts:84

Read-only Solana message preview with control and bidi characters escaped.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewTransaction()

> **previewTransaction**(`transaction`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/solana.ts:68

Read-only view of a serialized legacy or v0 Solana transaction.

#### Parameters

##### transaction

`string`

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signMessage()

> **signMessage**(`message`): `string`

Defined in: signers/solana.ts:78

Off-chain message signature (base58). Refuses bytes that parse as a
transaction, so a dapp cannot disguise a transfer as a message.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

`string`

***

### signTransaction()

> **signTransaction**(`transaction`): [`SignedSolanaTransaction`](../interfaces/SignedSolanaTransaction.md)

Defined in: signers/solana.ts:58

Signs a serialized transaction (legacy or v0), base64.

#### Parameters

##### transaction

`string`

#### Returns

[`SignedSolanaTransaction`](../interfaces/SignedSolanaTransaction.md)

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/base.ts:56

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Inherited from

`BaseSigner.toAccount`
