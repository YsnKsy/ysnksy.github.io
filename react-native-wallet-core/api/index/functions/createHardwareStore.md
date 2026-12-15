# Function: createHardwareStore()

> **createHardwareStore**(`options?`): [`SecureStore`](../interfaces/SecureStore.md)

Defined in: hardwareStore.ts:127

A `SecureStore` backed by the device's secure hardware. `set`, `get` and
`remove` on one store run one at a time: a double tap shows two prompts
in a row, never two at once; `has` never waits.

## Parameters

### options?

[`HardwareStoreOptions`](../interfaces/HardwareStoreOptions.md) = `{}`

## Returns

[`SecureStore`](../interfaces/SecureStore.md)
