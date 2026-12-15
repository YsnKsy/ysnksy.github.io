# Output descriptors and multisig

## Watch-only export

Output descriptors (BIP-380) describe an account completely: Bitcoin Core
(`importdescriptors`), Sparrow, BDK and Nunchuk import them.

```ts
wallet.exportDescriptors('bitcoin');
// {
//   receive:   "wpkh([73c5da0a/84'/0'/0']xpub…/0/*)#…",
//   change:    "wpkh([73c5da0a/84'/0'/0']xpub…/1/*)#…",
//   multipath: "wpkh([73c5da0a/84'/0'/0']xpub…/<0;1>/*)#…",  // BIP-389
// }
wallet.exportDescriptors('bitcoin', { addressType: 'taproot', account: 1 });
```

`descriptorAddress(chain, descriptor, { index, change })` derives addresses
from any supported descriptor, so a watch-only app needs no wallet at all.
`descriptorChecksum(descriptor)` adds or checks the BIP-380 checksum.
On Dogecoin, Dash and Ravencoin, which have no SegWit, SegWit descriptors (`wpkh`, `wsh`, and
nested `sh(wpkh)` / `sh(wsh)`) are refused with `UnsupportedAddressType`:
a nested SegWit P2SH output there could be spent by anyone who knows the
descriptor, without a signature. Taproot is refused off Bitcoin.

## P2WSH multisig

A k-of-n wallet: each cosigner shares a key, everyone builds the same
descriptor, and k of them sign each spend.

```ts
import { multisigDescriptor, descriptorAddress } from '@ysnksy/react-native-wallet-core';

// 1. Each cosigner exports their key (on their own device).
const myKey = wallet.exportMultisigKey('bitcoin'); // BIP-48 P2WSH key

// 2. Combine the three keys (order does not matter with sortedmulti).
const descriptor = multisigDescriptor(2, [myKey, aliceKey, bobKey]);
// "wsh(sortedmulti(2,[…]xpub…/<0;1>/*,…))#…"

// 3. Receive addresses.
descriptorAddress('bitcoin', descriptor, { index: 0 });

// 4. Spending: the coordinator (Sparrow, Nunchuk, your backend) builds the
//    PSBT; each cosigner signs it, the last one finalizes.
const partial = wallet.signPsbt(psbt, { chain: 'bitcoin', finalize: false });
const done = otherWallet.signPsbt(partial.psbt, { chain: 'bitcoin' }); // finalized once 2 signatures are in
done.rawTransaction; // ready to broadcast
```

`signPsbt` signs inputs whose `witness_script` is a P2WSH Miniscript policy
containing one of this wallet's keys, using the BIP-32 derivations in the
PSBT. It finalizes when the policy can be satisfied. Only `Wallet.signPsbt`
does this: `UtxoSigner.signPsbt` (one key) signs only the inputs that pay
to the key itself. The `multi` and
`sortedmulti` descriptors interoperate with Sparrow and Nunchuk; Bitcoin
Core imports them directly.

## Taproot script-path multisig

Use BIP-87 cosigner keys and a `multi_a` tapscript policy. The helper uses a
NUMS internal key whose discrete logarithm is not known, so the output has no
separate key-path spend that bypasses the multisig threshold.

```ts
const myTaprootKey = wallet.exportMultisigKey('bitcoin', {
  scriptType: 'taproot',
}); // [fingerprint/87'/0'/0']xpub…
const taprootDescriptor = multisigDescriptor(
  2,
  [myTaprootKey, aliceTaprootKey, bobTaprootKey],
  { scriptType: 'taproot' }
);
// tr(50929b74…803ac0,multi_a(2,…))#…
descriptorAddress('bitcoin', taprootDescriptor, { index: 0 });

// The PSBT coordinator includes BIP-371 tap leaves, control blocks and key
// origins. Each cosigner signs its own leaf signatures; the last finalizes.
const partial = wallet.signPsbt(psbt, { chain: 'bitcoin', finalize: false });
const done = otherWallet.signPsbt(partial.psbt, { chain: 'bitcoin' });
done.rawTransaction;
```

Taproot multisig is script-path signing with `multi_a`; it does not implement
MuSig2 key aggregation. The helper caps the cosigner count at 20 and orders
the descriptor keys lexicographically by their canonical key expressions by
default, so each cosigner builds the same tapscript.

## Custom Miniscript policies

`descriptorChecksum` and `descriptorAddress` accept Miniscript descriptors,
and `signPsbt` can satisfy PSBT inputs with supported P2WSH or Taproot
Miniscript leaves. For example, this policy allows one key immediately or a
second key after a 144-block relative timelock:

```ts
const recoveryPolicy = descriptorChecksum(
  `wsh(or_d(pk(${myKey}/<0;1>/*),and_v(v:pk(${aliceKey}/<0;1>/*),older(144))))`
);
descriptorAddress('bitcoin', recoveryPolicy, { index: 0 });
```

The coordinator must put the matching witness script, derivation origins and
policy satisfaction data into the PSBT. Taproot inputs also need valid BIP-371
leaf scripts and control blocks. Inputs are finalized only when their keys,
preimages and transaction lock conditions satisfy the selected policy.

`multisigDescriptor` parses the keys one by one: a duplicate key
(`InvalidDescriptor`, reason "duplicate key") or a string that is not a
single key (reason "invalid key") is refused. Duplicates are found on the
public keys each entry derives, so the same cosigner is caught under
another key origin, with other xpub metadata, as `tpub`, or as a parent
xpub with a path step next to its child xpub. Two keys from one xpub on
different branches (`xpub/0/*` and `xpub/1/*`) are not duplicates: check
that each cosigner is a different party.

Both `multisigDescriptor` ("invalid key") and `descriptorAddress` ("invalid
descriptor") refuse, before deriving, a key with a hardened step or wildcard
after the xpub (it needs a private key), an xpub whose depth plus the
derivation steps passes 255 (the BIP-32 maximum), or more than 8 derivation
steps after the xpub (multipath step included, wildcard not counted; a cost
bound). Keys with more than two multipath branches are refused too ("invalid
key", or "multipath descriptors must have exactly two paths").
`InvalidDescriptor` reasons are a fixed set ("bad checksum", "invalid key",
"duplicate key", "invalid descriptor", "descriptor too long", "multipath
descriptors must have exactly two paths") and never contain the input.
Descriptors above 8192 characters and key entries above 256 characters are
refused before parsing. `signPsbt` handles inputs with at most 20 key
origins; origin paths deeper than 16 levels are skipped.

Supported: P2WSH Miniscript (including `multi` / `sortedmulti`) and Taproot
script-path Miniscript (including `multi_a`). MuSig2 key aggregation and
legacy P2SH multisig are not supported.
