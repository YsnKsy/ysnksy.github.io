# Function: decodeEip4527SignatureUrPayload()

> **decodeEip4527SignatureUrPayload**(`payload`, `expectedRequestId`): [`ImportedEip4527Signature`](../interfaces/ImportedEip4527Signature.md)

Defined in: airgap/eip4527.ts:190

Decode an EIP-4527 response and require it to match this signing request UUID.

## Parameters

### payload

[`AirGapUrPayload`](../interfaces/AirGapUrPayload.md)

### expectedRequestId

`string`

## Returns

[`ImportedEip4527Signature`](../interfaces/ImportedEip4527Signature.md)
