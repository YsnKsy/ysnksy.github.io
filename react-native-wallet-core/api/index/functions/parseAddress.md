# Function: parseAddress()

> **parseAddress**(`address`): [`AddressMatch`](../interfaces/AddressMatch.md)[]

Defined in: addresses.ts:73

Every chain, network and output kind `address` is valid on, for a pasted
or scanned address. Surrounding whitespace is ignored; anything else that
is not a bare address gives `[]`, never an exception.

Results follow the order of [CHAINS](../variables/CHAINS.md), mainnet before testnet. More
than one result is possible (a `3…` address is valid on Bitcoin and
Litecoin): ask the user which chain they mean.

Payment URIs (BIP-21 `bitcoin:…?amount=`, EIP-681 `ethereum:…`) are not
parsed and give `[]`.

## Parameters

### address

`string`

## Returns

[`AddressMatch`](../interfaces/AddressMatch.md)[]
