# Function: toChecksumAddress()

> **toChecksumAddress**(`address`, `options?`): `string`

Defined in: chains.ts:377

The checksummed (mixed-case) form of an EVM address, to display it.
Throws `InvalidAddress` for a malformed address or a mixed-case one whose
checksum is wrong.

## Parameters

### address

`string`

### options?

[`ToChecksumAddressOptions`](../interfaces/ToChecksumAddressOptions.md) = `{}`

## Returns

`string`
