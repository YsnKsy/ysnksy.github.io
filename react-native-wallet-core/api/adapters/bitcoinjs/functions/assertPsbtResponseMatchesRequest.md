# Function: assertPsbtResponseMatchesRequest()

> **assertPsbtResponseMatchesRequest**(`request`, `response`): `void`

Defined in: adapters/bitcoinjs.ts:90

Refuse a hardware-wallet PSBT response if its unsigned transaction differs
from the request. This does not verify the returned signatures.

## Parameters

### request

`Psbt`

### response

`Psbt`

## Returns

`void`
