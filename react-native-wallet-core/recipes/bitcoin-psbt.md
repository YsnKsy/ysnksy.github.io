# Sign a Bitcoin PSBT with bitcoinjs-lib

`signBitcoinjsPsbt` signs the inputs that belong to the wallet (matched by
`bip32Derivation`) and returns the result, with a new `Psbt` in `signed`. The `fee` is reported only when
every input's amount is verified: give SegWit v0 inputs their full previous
transaction (`nonWitnessUtxo`), or the core refuses them by default.

<!-- include: examples/expo/src/recipes/bitcoin.ts -->
```ts
/** Recipe 7: sign a Bitcoin PSBT built with bitcoinjs-lib. */
import type { Wallet } from '@ysnksy/react-native-wallet-core';
import { signBitcoinjsPsbt } from '@ysnksy/react-native-wallet-core/bitcoinjs';
import { payments, Psbt, Transaction } from 'bitcoinjs-lib';

const fromHex = (hex: string) =>
  Uint8Array.from(hex.match(/../g) ?? [], (b) => parseInt(b, 16));

export function signBitcoinPsbt(wallet: Wallet) {
  const account = wallet.getAccount('bitcoin');
  const pubkey = fromHex(account.publicKey);
  const script = payments.p2wpkh({ pubkey }).output!;

  // A previous transaction paying 100 000 sats to this account. In an app
  // it comes from your indexer, with the PSBT's other inputs and outputs.
  const previous = new Transaction();
  previous.version = 2;
  previous.addInput(new Uint8Array(32), 0xffffffff);
  previous.addOutput(script, 100_000n);

  const psbt = new Psbt();
  psbt.addInput({
    hash: previous.getId(),
    index: 0,
    witnessUtxo: { script, value: 100_000n },
    // The whole previous transaction: the amount is then verified, not
    // trusted (SegWit v0 fee attack).
    nonWitnessUtxo: previous.toBuffer(),
    bip32Derivation: [
      {
        masterFingerprint: fromHex(wallet.fingerprint),
        path: account.path!,
        pubkey,
      },
    ],
  });
  psbt.addOutput({ address: account.address, value: 90_000n });

  const result = signBitcoinjsPsbt(wallet, psbt, {
    chain: 'bitcoin',
    finalize: true,
  });
  return {
    signedInputs: result.signedInputs,
    fee: result.fee,
    psbt: result.signed.toBase64(),
  };
}
```

More: [Bitcoin](../chains/bitcoin.md),
[multisig and descriptors](../guides/multisig-and-descriptors.md).
