# Function: signBitcoinjsPsbt()

> **signBitcoinjsPsbt**(`signer`, `psbt`, `options?`): [`SignedPsbt`](../../../index/interfaces/SignedPsbt.md) & `object`

Defined in: adapters/bitcoinjs.ts:59

Signs the inputs of a bitcoinjs `Psbt` that belong to `signer` (a `Wallet`,
matched by `bip32Derivation`, or a `UtxoSigner`). Returns the core's result,
with the PSBT as base64 (`psbt`) and as a new bitcoinjs `Psbt` (`signed`).

## Parameters

### signer

`PsbtSigner`

### psbt

`Psbt`

### options?

[`SignBitcoinjsPsbtOptions`](../interfaces/SignBitcoinjsPsbtOptions.md) = `{}`

## Returns

[`SignedPsbt`](../../../index/interfaces/SignedPsbt.md) & `object`

## Example

```ts
const { signed } = signBitcoinjsPsbt(wallet, psbt, {
  network: networks.bitcoin,
  chain: 'bitcoin', // required with a Wallet
});
```
