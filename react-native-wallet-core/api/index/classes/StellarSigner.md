# Class: StellarSigner

Defined in: signers/stellar.ts:55

Signs Stellar transaction envelopes (base64 XDR) and SEP-53 messages with
one ed25519 key. The network passphrase is part of what is signed: pass
the network the transaction will be submitted to. Holds a copy of the key
in Rust memory: call `destroy()` when done.

## Example

```ts
const xlm = wallet.getSigner('stellar');
try {
  const { signedEnvelope } = xlm.signTransaction(envelope, { network: 'public' });
} finally {
  xlm.destroy();
}
```

## Extends

- `BaseSigner`\<[`StellarSignerLike`](../../lowLevel/interfaces/StellarSignerLike.md)\>

## Properties

### chain

> `readonly` **chain**: [`Chain`](../type-aliases/Chain.md)

Defined in: signers/base.ts:31

#### Inherited from

`BaseSigner.chain`

***

### native

> `protected` `readonly` **native**: [`StellarSignerLike`](../../lowLevel/interfaces/StellarSignerLike.md)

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

Defined in: signers/stellar.ts:62

Secret seed (`S…`), as Freighter, Lobstr and xBull import it.

#### Returns

`string`

#### Overrides

`BaseSigner.exportPrivateKey`

***

### previewMessage()

> **previewMessage**(`message`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/stellar.ts:107

Read-only SEP-53 message preview with invisible controls escaped.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### previewTransaction()

> **previewTransaction**(`envelope`, `options`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: signers/stellar.ts:89

Read-only view of a base64 envelope: network, source, fee, sequence,
time bounds, memo and every operation. The hash depends on the network.

#### Parameters

##### envelope

`string`

##### options

[`StellarNetworkOptions`](../type-aliases/StellarNetworkOptions.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signMessage()

> **signMessage**(`message`): `string`

Defined in: signers/stellar.ts:101

SEP-53 message signature (base64), as `stellar message sign` makes it.

#### Parameters

##### message

[`MessageInput`](../type-aliases/MessageInput.md)

#### Returns

`string`

***

### signTransaction()

> **signTransaction**(`envelope`, `options`): [`SignedStellarTransaction`](../interfaces/SignedStellarTransaction.md)

Defined in: signers/stellar.ts:71

Signs a base64 `TransactionEnvelope` (v1 or fee-bump; stellar-base
`tx.toXDR()`) for the given network, and adds the signature after
those already present. Soroban transactions are refused.

#### Parameters

##### envelope

`string`

##### options

[`StellarNetworkOptions`](../type-aliases/StellarNetworkOptions.md)

#### Returns

[`SignedStellarTransaction`](../interfaces/SignedStellarTransaction.md)

***

### toAccount()

> **toAccount**(): [`Account`](../interfaces/Account.md)

Defined in: signers/base.ts:56

Public data of this account: safe to display and persist.

#### Returns

[`Account`](../interfaces/Account.md)

#### Inherited from

`BaseSigner.toAccount`
