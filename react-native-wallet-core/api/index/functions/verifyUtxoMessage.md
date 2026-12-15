# Function: verifyUtxoMessage()

> **verifyUtxoMessage**(`chain`, `address`, `message`, `signature`, `options?`): [`UtxoVerification`](../type-aliases/UtxoVerification.md)

Defined in: verify.ts:129

Detailed BIP-322 / legacy verification on Bitcoin-like chains. Accepts
`smp…`, `ful…` and `pof…` BIP-322 signatures and legacy base64 ones.

## Parameters

### chain

[`UtxoChain`](../type-aliases/UtxoChain.md)

### address

`string`

### message

[`MessageInput`](../type-aliases/MessageInput.md)

### signature

`string`

### options?

[`VerifyMessageOptions`](../interfaces/VerifyMessageOptions.md) = `{}`

## Returns

[`UtxoVerification`](../type-aliases/UtxoVerification.md)
