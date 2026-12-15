# Function: isHardwareStoreAvailable()

> **isHardwareStoreAvailable**(): `Promise`\<\{ `available`: `boolean`; `level`: [`HardwareSecurityLevel`](../type-aliases/HardwareSecurityLevel.md); \}\>

Defined in: hardwareStore.ts:98

Whether this device has a hardware-backed key store, and which one.
Never rejects: any failure reports `{ available: false, level: 'none' }`.

## Returns

`Promise`\<\{ `available`: `boolean`; `level`: [`HardwareSecurityLevel`](../type-aliases/HardwareSecurityLevel.md); \}\>
