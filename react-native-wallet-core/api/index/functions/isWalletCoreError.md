# Function: isWalletCoreError()

> **isWalletCoreError**(`e`, `code?`): `e is WalletCoreError`

Defined in: errors.ts:193

Type guard usable across bundles and realms (does not rely on
`instanceof`). Pass `code` to also check the error code.

## Parameters

### e

`unknown`

### code?

[`WalletErrorCode`](../type-aliases/WalletErrorCode.md)

## Returns

`e is WalletCoreError`

## Example

```ts
if (isWalletCoreError(e, 'InvalidMnemonic')) showError('Check the words');
```
