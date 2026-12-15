# Sign a Solana transaction with @solana/kit

`toKitSigner` makes the core's signer a kit transaction and message
partial signer: build the
message with kit as usual, sign with `signTransactionMessageWithSigners`.

<!-- include: examples/expo/src/recipes/solana.ts -->
```ts
/** Recipe 6: sign a Solana transaction built with @solana/kit. */
import type { Wallet } from '@ysnksy/react-native-wallet-core';
import { toKitSigner } from '@ysnksy/react-native-wallet-core/solana-kit';
import {
  address,
  appendTransactionMessageInstruction,
  blockhash,
  createTransactionMessage,
  getBase64EncodedWireTransaction,
  getUtf8Encoder,
  pipe,
  setTransactionMessageFeePayerSigner,
  setTransactionMessageLifetimeUsingBlockhash,
  signTransactionMessageWithSigners,
} from '@solana/kit';

// In an app, from `rpc.getLatestBlockhash().send()`: signing is offline,
// the network is the app's job.
const RECENT = {
  blockhash: blockhash('EkSnNWid2cvwEVnVx9aBqawnmiCNiDgp3gUdkDPTKN1N'),
  lastValidBlockHeight: 100n,
};
const MEMO_PROGRAM = address('MemoSq4gqABAXKb96qnH8TysNcWxMyWCqXgDLGmfcHr');

export async function signSolanaTransaction(wallet: Wallet) {
  // The signer holds a copy of the private key: destroy it when done.
  const core = wallet.getSigner('solana');
  try {
    return await sign(toKitSigner(core));
  } finally {
    core.destroy();
  }
}

async function sign(signer: ReturnType<typeof toKitSigner>) {
  const message = pipe(
    createTransactionMessage({ version: 0 }),
    (m) => setTransactionMessageFeePayerSigner(signer, m),
    (m) => setTransactionMessageLifetimeUsingBlockhash(RECENT, m),
    (m) =>
      appendTransactionMessageInstruction(
        {
          programAddress: MEMO_PROGRAM,
          data: new Uint8Array(getUtf8Encoder().encode('Hello')),
        },
        m
      )
  );
  const signed = await signTransactionMessageWithSigners(message);
  // Ready for `rpc.sendTransaction(wire, { encoding: 'base64' })`.
  return {
    address: signer.address,
    wire: getBase64EncodedWireTransaction(signed),
  };
}
```

More: [Solana](../chains/solana.md), [adapters](../guides/adapters.md).
