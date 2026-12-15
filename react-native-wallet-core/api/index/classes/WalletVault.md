# Class: WalletVault

Defined in: vault.ts:153

Stores recovery phrases and imported private keys in a `SecureStore`, one
item per wallet id.

## Example

```ts
import * as Keychain from 'react-native-keychain';

const vault = new WalletVault(createKeychainStore(Keychain));
await vault.saveWallet('main', wallet.exportMnemonic()); // behind biometrics by default
const unlocked = await vault.unlockWallet('main', {
  prompt: { title: 'Unlock your wallet' },
});
```

## Constructors

### Constructor

> **new WalletVault**(`store`, `options?`): `WalletVault`

Defined in: vault.ts:157

#### Parameters

##### store

[`SecureStore`](../interfaces/SecureStore.md)

##### options?

[`WalletVaultOptions`](../interfaces/WalletVaultOptions.md) = `{}`

#### Returns

`WalletVault`

## Methods

### has()

> **has**(`id`): `Promise`\<`boolean`\>

Defined in: vault.ts:242

True when a wallet is stored under `id`. Never prompts.

#### Parameters

##### id

`string`

#### Returns

`Promise`\<`boolean`\>

***

### kind()

> **kind**(`id`): `Promise`\<[`VaultItemKind`](../type-aliases/VaultItemKind.md) \| `null`\>

Defined in: vault.ts:261

What is stored under `id`: `'mnemonic'` (use `unlockWallet`), `'privateKey'`
(use `unlockSigner`), or `null` when there is nothing. Never prompts.

Read from an unauthenticated list kept next to the items: a hint, which
an interrupted or concurrent save can leave wrong. The item itself
decides: reading it as the wrong kind throws `InvalidArgument` and
corrects the list.

#### Parameters

##### id

`string`

#### Returns

`Promise`\<[`VaultItemKind`](../type-aliases/VaultItemKind.md) \| `null`\>

***

### list()

> **list**(): `Promise`\<`string`[]\>

Defined in: vault.ts:248

Ids of the stored wallets, in creation order. Never prompts.

#### Returns

`Promise`\<`string`[]\>

***

### remove()

> **remove**(`id`): `Promise`\<`void`\>

Defined in: vault.ts:356

Deletes the wallet stored under `id`. No-op when absent.

#### Parameters

##### id

`string`

#### Returns

`Promise`\<`void`\>

***

### revealMnemonic()

> **revealMnemonic**(`id`, `options?`): `Promise`\<`string`\>

Defined in: vault.ts:336

The stored recovery phrase, e.g. for a backup screen. Prefer `unlockWallet()`
for everything else: it keeps the phrase out of your code.

#### Parameters

##### id

`string`

##### options?

###### prompt?

[`AuthenticationPrompt`](../interfaces/AuthenticationPrompt.md)

#### Returns

`Promise`\<`string`\>

***

### revealPrivateKey()

> **revealPrivateKey**(`id`, `options?`): `Promise`\<`string`\>

Defined in: vault.ts:348

The stored private key, in the format `importPrivateKey` accepts for
its chain, e.g. for a backup screen. Prefer `unlockSigner()` for
everything else.

#### Parameters

##### id

`string`

##### options?

###### prompt?

[`AuthenticationPrompt`](../interfaces/AuthenticationPrompt.md)

#### Returns

`Promise`\<`string`\>

***

### ~~save()~~

> **save**(`id`, `mnemonic`, `options?`): `Promise`\<`void`\>

Defined in: vault.ts:284

#### Parameters

##### id

`string`

##### mnemonic

`string`

##### options?

[`SaveWalletOptions`](../interfaces/SaveWalletOptions.md) = `{}`

#### Returns

`Promise`\<`void`\>

#### Deprecated

Renamed [WalletVault.saveWallet](#savewallet); removed in the next major release.

***

### saveSigner()

> **saveSigner**(`id`, `signer`, `options?`): `Promise`\<`void`\>

Defined in: vault.ts:209

Stores the private key of a signer under `id`, replacing any previous
wallet: the way to keep a wallet imported with `importPrivateKey` or
`importKeystore`, which has no recovery phrase. The signer stays usable.

The key crosses JavaScript on its way to the store (as with
`exportPrivateKey()`); the vault keeps no reference to it.

#### Parameters

##### id

`string`

##### signer

[`Signer`](../type-aliases/Signer.md)

##### options?

[`SaveSignerOptions`](../interfaces/SaveSignerOptions.md) = `{}`

#### Returns

`Promise`\<`void`\>

***

### saveWallet()

> **saveWallet**(`id`, `mnemonic`, `options?`): `Promise`\<`void`\>

Defined in: vault.ts:176

Stores a recovery phrase under `id`, replacing any previous one. The
phrase is validated first: a typo is never persisted.

#### Parameters

##### id

`string`

##### mnemonic

`string`

##### options?

[`SaveWalletOptions`](../interfaces/SaveWalletOptions.md) = `{}`

#### Returns

`Promise`\<`void`\>

***

### ~~unlock()~~

> **unlock**(`id`, `options?`): `Promise`\<[`Wallet`](Wallet.md)\>

Defined in: vault.ts:293

#### Parameters

##### id

`string`

##### options?

[`UnlockWalletOptions`](../interfaces/UnlockWalletOptions.md) = `{}`

#### Returns

`Promise`\<[`Wallet`](Wallet.md)\>

#### Deprecated

Renamed [WalletVault.unlockWallet](#unlockwallet); removed in the next major release.

***

### unlockSigner()

> **unlockSigner**(`id`, `options?`): `Promise`\<[`Signer`](../type-aliases/Signer.md)\>

Defined in: vault.ts:303

Authenticates the user, then rebuilds the signer saved with
`saveSigner` in Rust memory: same chain, address and, for Bitcoin-like
chains, network and address type. Destroy it after use. Throws
`InvalidArgument` when `id` holds a recovery phrase (see `kind`).

#### Parameters

##### id

`string`

##### options?

[`UnlockSignerOptions`](../interfaces/UnlockSignerOptions.md) = `{}`

#### Returns

`Promise`\<[`Signer`](../type-aliases/Signer.md)\>

***

### unlockWallet()

> **unlockWallet**(`id`, `options?`): `Promise`\<[`Wallet`](Wallet.md)\>

Defined in: vault.ts:271

Authenticates the user, then rebuilds the wallet in Rust memory.
Throws `VaultItemNotFound`, `AuthenticationCanceled`, … and
`InvalidArgument` when `id` holds a private key (see `kind`).

#### Parameters

##### id

`string`

##### options?

[`UnlockWalletOptions`](../interfaces/UnlockWalletOptions.md) = `{}`

#### Returns

`Promise`\<[`Wallet`](Wallet.md)\>
