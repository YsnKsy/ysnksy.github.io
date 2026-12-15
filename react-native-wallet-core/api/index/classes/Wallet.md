# Class: Wallet

Defined in: wallet.ts:171

Hierarchical deterministic wallet (BIP-32 / SLIP-0010) built from a
BIP-39 recovery phrase. The seed lives in Rust memory only: JavaScript
holds an opaque handle. Call `destroy()` when done to wipe it.

## Accessors

### fingerprint

#### Get Signature

> **get** **fingerprint**(): `string`

Defined in: wallet.ts:331

Hex fingerprint of the master key (BIP-32), as PSBTs and xpubs reference it.

##### Returns

`string`

***

### isDestroyed

#### Get Signature

> **get** **isDestroyed**(): `boolean`

Defined in: wallet.ts:335

##### Returns

`boolean`

***

### mnemonicLanguage

#### Get Signature

> **get** **mnemonicLanguage**(): [`Bip39Language`](../type-aliases/Bip39Language.md) \| `undefined`

Defined in: wallet.ts:340

Wordlist used by this wallet's recovery phrase; undefined for SLIP-39 wallets.

##### Returns

[`Bip39Language`](../type-aliases/Bip39Language.md) \| `undefined`

## Methods

### \[dispose\]()

> **\[dispose\]**(): `void`

Defined in: wallet.ts:177

Same as `destroy()`, for explicit resource management: `using x = …`
destroys it at the end of the block. Defined only where the runtime has
`Symbol.dispose` (Hermes may not: call `destroy()` there).

#### Returns

`void`

***

### deriveBip85Hex()

> **deriveBip85Hex**(`index`, `bytes?`): `string`

Defined in: wallet.ts:602

BIP-85 hex entropy (16 to 64 bytes), e.g. for passwords or keys.

#### Parameters

##### index

`number`

##### bytes?

`number` = `32`

#### Returns

`string`

***

### deriveBip85Mnemonic()

> **deriveBip85Mnemonic**(`index`, `words?`, `language?`): `string`

Defined in: wallet.ts:586

BIP-85 child recovery phrase number `index`: an independent wallet
(another app, a hardware wallet) that this wallet's backup restores.
Gate behind user authentication.

#### Parameters

##### index

`number`

##### words?

[`WordCount`](../type-aliases/WordCount.md) = `12`

##### language?

[`Bip39Language`](../type-aliases/Bip39Language.md) = `'english'`

#### Returns

`string`

***

### deriveBip85Wif()

> **deriveBip85Wif**(`index`): `string`

Defined in: wallet.ts:612

BIP-85 WIF (Bitcoin Core `sethdseed`).

#### Parameters

##### index

`number`

#### Returns

`string`

***

### deriveBip85Xprv()

> **deriveBip85Xprv**(`index`): `string`

Defined in: wallet.ts:617

BIP-85 child master `xprv`.

#### Parameters

##### index

`number`

#### Returns

`string`

***

### destroy()

> **destroy**(): `void`

Defined in: wallet.ts:680

Wipes the seed and phrase from native memory. Signers already derived
keep working until they are destroyed themselves.

#### Returns

`void`

***

### exportDescriptors()

> **exportDescriptors**(`chain`, `options?`): [`Descriptors`](../interfaces/Descriptors.md)

Defined in: wallet.ts:484

Watch-only output descriptors of an account (BIP-380, key origin and
checksum), for Bitcoin Core `importdescriptors`, Sparrow, BDK.

#### Parameters

##### chain

[`UtxoChain`](../type-aliases/UtxoChain.md)

##### options?

[`DescriptorOptions`](../interfaces/DescriptorOptions.md) = `{}`

#### Returns

[`Descriptors`](../interfaces/Descriptors.md)

***

### exportMnemonic()

> **exportMnemonic**(): `string`

Defined in: wallet.ts:455

The recovery phrase. Gate behind user authentication, never log it,
and drop the string as soon as it has been displayed.

#### Returns

`string`

***

### exportMultisigKey()

> **exportMultisigKey**(`chain`, `options?`): `string`

Defined in: wallet.ts:508

This wallet's cosigner key for multisig: BIP-48's P2WSH path by default,
or BIP-87's script-agnostic path when `scriptType: 'taproot'` is used.
Pass the cosigners' keys to `multisigDescriptor` with the same script
type. Taproot is Bitcoin-only.

#### Parameters

##### chain

[`UtxoChain`](../type-aliases/UtxoChain.md)

##### options?

[`MultisigKeyOptions`](../interfaces/MultisigKeyOptions.md) = `{}`

#### Returns

`string`

***

### exportXpub()

> **exportXpub**(`chain`, `options?`): `string`

Defined in: wallet.ts:465

Account-level extended public key for watch-only use: `xpub` (legacy,
taproot), `ypub` (nested SegWit) or `zpub` (native SegWit), or the
Litecoin (`Ltub`…) / Dogecoin (`dgub`) / testnet equivalents; Dash,
DigiByte and Ravencoin use Bitcoin's.

#### Parameters

##### chain

[`UtxoChain`](../type-aliases/UtxoChain.md)

##### options?

[`XpubOptions`](../interfaces/XpubOptions.md) = `{}`

#### Returns

`string`

***

### exportXpubAtPath()

> **exportXpubAtPath**(`path`): `string`

Defined in: wallet.ts:622

Extended public key (`xpub`/`tpub`) at an arbitrary secp256k1 path.

#### Parameters

##### path

`string`

#### Returns

`string`

***

### getAccount()

> **getAccount**\<`C`\>(`chain`, `options?`): [`Account`](../interfaces/Account.md)

Defined in: wallet.ts:345

Public data of an account: address, public key and path.

#### Type Parameters

##### C

`C` *extends* [`Chain`](../type-aliases/Chain.md)

#### Parameters

##### chain

`C`

##### options?

[`DeriveOptionsFor`](../type-aliases/DeriveOptionsFor.md)\<`C`\>

#### Returns

[`Account`](../interfaces/Account.md)

***

### getAccounts()

> **getAccounts**\<`C`\>(`chain`, `count`, `options?`): [`Account`](../interfaces/Account.md)[]

Defined in: wallet.ts:397

Several consecutive accounts, e.g. to scan for used addresses.

#### Type Parameters

##### C

`C` *extends* [`Chain`](../type-aliases/Chain.md)

#### Parameters

##### chain

`C`

##### count

`number`

##### options?

[`AccountsOptions`](../type-aliases/AccountsOptions.md)\<`C`\> = `...`

#### Returns

[`Account`](../interfaces/Account.md)[]

***

### getSigner()

> **getSigner**\<`C`\>(`chain`, `options?`): [`SignerFor`](../type-aliases/SignerFor.md)\<`C`\>

Defined in: wallet.ts:418

Signer holding the private key of one account. Destroy it after use:
each signer keeps its own copy of the key in native memory.

#### Type Parameters

##### C

`C` *extends* [`Chain`](../type-aliases/Chain.md)

#### Parameters

##### chain

`C`

##### options?

[`DeriveOptionsFor`](../type-aliases/DeriveOptionsFor.md)\<`C`\>

#### Returns

[`SignerFor`](../type-aliases/SignerFor.md)\<`C`\>

***

### previewPsbt()

> **previewPsbt**(`psbt`, `options`): [`SigningPreview`](../interfaces/SigningPreview.md)

Defined in: wallet.ts:655

Read-only PSBT view using the same chain and network parameters as
`signPsbt`. Before signing, the fee appears only when every input has a
matching full previous transaction; `witness_utxo` amounts remain
unverified, including for Taproot.

#### Parameters

##### psbt

`string`

##### options

###### chain

[`UtxoChain`](../type-aliases/UtxoChain.md)

###### network?

[`Network`](../type-aliases/Network.md)

#### Returns

[`SigningPreview`](../interfaces/SigningPreview.md)

***

### signPsbt()

> **signPsbt**(`psbt`, `options`): [`SignedPsbt`](../interfaces/SignedPsbt.md)

Defined in: wallet.ts:640

Signs every input of a PSBT that this wallet owns, across accounts and
address types, using the BIP-32 derivations embedded in the PSBT.

`chain` (and `network`) is required: only that chain's keys sign, so
a PSBT presented as one chain cannot spend the same seed's coins on
another. `allowAnyCoinType: true` instead signs with any key under the
wallet, whatever its coin type: only for a PSBT whose creator you
trust. Throws `InvalidArgument` with neither.

Refuses SegWit inputs without a full previous transaction unless
`trustWitnessUtxo`, and BIP-322 message transactions (use
`signMessage`).

#### Parameters

##### psbt

`string`

##### options

[`WalletSignPsbtOptions`](../type-aliases/WalletSignPsbtOptions.md)

#### Returns

[`SignedPsbt`](../interfaces/SignedPsbt.md)

***

### splitSlip39()

> **splitSlip39**(`options?`): `Promise`\<`string`[][]\>

Defined in: wallet.ts:548

Splits the wallet's seed into SLIP-39 shares: one list of phrases per
group. Gate behind user authentication: shares are secrets. A BIP-39
wallet gives 59-word shares; `createForShamirBackup` gives 20 or 33.
The key stretching (PBKDF2, up to millions of rounds with a high
`iterationExponent`) runs off the JS thread.

#### Parameters

##### options?

[`SplitSlip39Options`](../interfaces/SplitSlip39Options.md) = `{}`

#### Returns

`Promise`\<`string`[][]\>

***

### create()

> `static` **create**(`options?`): `Promise`\<`Wallet`\>

Defined in: wallet.ts:254

Creates a brand-new wallet. Show `exportMnemonic()` to the user for
backup, then store it with a `WalletVault`.

#### Parameters

##### options?

[`CreateWalletOptions`](../interfaces/CreateWalletOptions.md) = `{}`

#### Returns

`Promise`\<`Wallet`\>

***

### createForShamirBackup()

> `static` **createForShamirBackup**(`options?`): `Wallet`

Defined in: wallet.ts:322

New wallet from a random BIP-32 seed and no BIP-39 phrase, meant to be
backed up with `splitSlip39` (as Trezor does for Shamir backups).

#### Parameters

##### options?

[`CreateSeedWalletOptions`](../interfaces/CreateSeedWalletOptions.md) = `{}`

#### Returns

`Wallet`

***

### fromMnemonic()

> `static` **fromMnemonic**(`mnemonic`, `options?`): `Promise`\<`Wallet`\>

Defined in: wallet.ts:279

Restores a wallet from its recovery phrase. Whitespace, Unicode
normalization and case are normalized. The seed stretching (PBKDF2)
runs off the JS thread.

#### Parameters

##### mnemonic

`string`

##### options?

[`ImportWalletOptions`](../interfaces/ImportWalletOptions.md) = `{}`

#### Returns

`Promise`\<`Wallet`\>

***

### fromSlip39()

> `static` **fromSlip39**(`shares`, `options?`): `Promise`\<`Wallet`\>

Defined in: wallet.ts:305

Restores a wallet from SLIP-39 shares (Trezor "Shamir backup",
Keystone, Sparrow): enough shares for each threshold, in any order.
The wallet has no BIP-39 phrase: `exportMnemonic` throws
`MnemonicUnavailable`; back it up again with `splitSlip39`.

#### Parameters

##### shares

`string`[]

##### options?

[`FromSlip39Options`](../interfaces/FromSlip39Options.md) = `{}`

#### Returns

`Promise`\<`Wallet`\>
