# Function: multisigDescriptor()

> **multisigDescriptor**(`threshold`, `keys`, `options?`): `string`

Defined in: descriptors.ts:53

`wsh(sortedmulti(k, …))` P2WSH or `tr(NUMS,multi_a(k, …))` Taproot
script-path descriptor (with checksum), from the cosigners'
`Wallet.exportMultisigKey` keys: BIP-48 for P2WSH and BIP-87 for Taproot.
The wallet signs policy inputs with `Wallet.signPsbt`.

Taproot descriptors use a NUMS internal key, so the helper does not give
any cosigner a separate key-path spend. With Taproot, `sorted` orders the
canonical descriptor keys for stable output; `multi_a` retains that order
in its tapscript.

## Parameters

### threshold

`number`

### keys

`string`[]

### options?

[`MultisigDescriptorOptions`](../interfaces/MultisigDescriptorOptions.md) = `{}`

## Returns

`string`
