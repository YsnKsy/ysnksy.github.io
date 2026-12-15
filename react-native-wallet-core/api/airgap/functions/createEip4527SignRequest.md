# Function: createEip4527SignRequest()

> **createEip4527SignRequest**(`options`): `object`

Defined in: airgap/eip4527.ts:119

Build an EIP-4527 `eth-sign-request`. `signData` must already be encoded
(RLP for transactions, UTF-8 JSON bytes for typed data, raw bytes for messages).

## Parameters

### options

[`Eip4527SignRequestOptions`](../interfaces/Eip4527SignRequestOptions.md)

## Returns

`object`

### encoder

> **encoder**: [`AirGapQrEncoder`](../classes/AirGapQrEncoder.md)

### requestId

> **requestId**: `string`
