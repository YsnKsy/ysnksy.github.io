# Class: WalletCoreError

Defined in: errors.ts:153

The only error type the library throws. Branch on `code` (stable), never on
`message` (wording may change). Messages and `details` never carry secrets,
so both are safe to log.

## Example

```ts
try {
  await vault.unlockWallet('main');
} catch (e) {
  if (isWalletCoreError(e, 'AuthenticationCanceled')) return; // user tapped Cancel
  throw e;
}
```

## Extends

- `Error`

## Constructors

### Constructor

> **new WalletCoreError**(`code`, `details?`, `options?`): `WalletCoreError`

Defined in: errors.ts:160

Internal: errors come from the library; apps only catch them.

#### Parameters

##### code

[`WalletErrorCode`](../type-aliases/WalletErrorCode.md)

##### details?

[`WalletErrorDetails`](../interfaces/WalletErrorDetails.md) = `{}`

##### options?

###### cause?

`unknown`

#### Returns

`WalletCoreError`

#### Overrides

`Error.constructor`

## Properties

### code

> `readonly` **code**: [`WalletErrorCode`](../type-aliases/WalletErrorCode.md)

Defined in: errors.ts:155

Stable error code (docs/reference/errors.md).

***

### details

> `readonly` **details**: `Readonly`\<[`WalletErrorDetails`](../interfaces/WalletErrorDetails.md)\>

Defined in: errors.ts:157

Non-secret context, depending on the code.
