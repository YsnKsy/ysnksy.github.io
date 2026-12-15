# Function: toKitSigner()

> **toKitSigner**(`signer`): [`KitSigner`](../type-aliases/KitSigner.md)

Defined in: adapters/solanaKit.ts:35

Wraps a `SolanaSigner` as a kit signer, for
`signTransactionMessageWithSigners` and friends. The key stays in the core.

## Parameters

### signer

[`SolanaSigner`](../../../index/classes/SolanaSigner.md)

## Returns

[`KitSigner`](../type-aliases/KitSigner.md)

## Example

```ts
const message = setTransactionMessageFeePayerSigner(toKitSigner(sol), m);
```
