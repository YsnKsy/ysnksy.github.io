# Function: recoverMessageSigner()

> **recoverMessageSigner**(`chain`, `message`, `signature`): `string`

Defined in: verify.ts:80

Address that produced an EIP-191 (`personal_sign`) or TIP-191 (Tron)
message signature. Throws `InvalidSignature` for a malformed or
high-s signature.

## Parameters

### chain

`"ethereum"` \| `"tron"`

### message

[`MessageInput`](../type-aliases/MessageInput.md)

### signature

`string`

## Returns

`string`
