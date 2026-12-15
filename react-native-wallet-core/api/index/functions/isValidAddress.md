# Function: isValidAddress()

## Call Signature

> **isValidAddress**(`chain`, `address`, `options?`): `boolean`

Defined in: chains.ts:397

True when `address` is valid on `chain` (checksum included; EVM accepts
all-lowercase or all-uppercase, otherwise requires a correct EIP-55 case).

### Parameters

#### chain

[`Chain`](../type-aliases/Chain.md)

#### address

`string`

#### options?

[`IsValidAddressOptions`](../interfaces/IsValidAddressOptions.md)

### Returns

`boolean`

## Call Signature

> **isValidAddress**(`chain`, `address`, `network`): `boolean`

Defined in: chains.ts:403

### Parameters

#### chain

[`Chain`](../type-aliases/Chain.md)

#### address

`string`

#### network

[`Network`](../type-aliases/Network.md)

### Returns

`boolean`

### Deprecated

Pass `{ network }`; the positional form is removed in the next major release.
