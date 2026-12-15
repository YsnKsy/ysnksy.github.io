# Function: createKeychainStore()

> **createKeychainStore**(`keychain`, `options?`): [`SecureStore`](../interfaces/SecureStore.md)

Defined in: stores/keychain.ts:127

`SecureStore` backed by react-native-keychain. One keychain item per key.

On Android, react-native-keychain 11 cannot enforce `passcode` or
`biometryCurrentSetOrPasscode` per read (`KeystoreAESGCM` keeps the key
usable for a 5 s window after one authentication): both are refused with
`InvalidArgument`. Use `createHardwareStore` there.

## Parameters

### keychain

[`KeychainModule`](../interfaces/KeychainModule.md)

### options?

[`KeychainStoreOptions`](../interfaces/KeychainStoreOptions.md) = `{}`

## Returns

[`SecureStore`](../interfaces/SecureStore.md)
