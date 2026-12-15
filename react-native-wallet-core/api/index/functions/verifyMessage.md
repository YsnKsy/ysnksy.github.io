# Function: verifyMessage()

> **verifyMessage**(`chain`, `address`, `message`, `signature`, `options?`): `boolean`

Defined in: verify.ts:171

True when `signature` is a valid signature of `message` by `address` on
`chain`. Malformed signatures give `false`; so does a malformed address,
except on UTXO chains, where it throws `InvalidAddress`.
Formats: EIP-191 (Ethereum), TIP-191 (Tron), ed25519 base58 (Solana),
SEP-53 base64 (Stellar; a `G…` or `M…` address), BIP-322 or legacy
(Bitcoin-like; `inconclusive` counts as false).

## Parameters

### chain

[`Chain`](../type-aliases/Chain.md)

### address

`string`

### message

[`MessageInput`](../type-aliases/MessageInput.md)

### signature

`string`

### options?

[`VerifyMessageOptions`](../interfaces/VerifyMessageOptions.md) = `{}`

## Returns

`boolean`
