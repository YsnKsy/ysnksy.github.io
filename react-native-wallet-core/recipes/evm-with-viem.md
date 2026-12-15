# Sign with viem: transaction, message, EIP-712

`toViemAccount` turns the core's signer into a viem `LocalAccount`: keep
viem for RPC and transaction building, the key stays in Rust. Each function
creates a signer for one operation and destroys it in `finally`. viem
recovers every signature, so the result proves itself.

<!-- include: examples/expo/src/recipes/evm.ts -->
```ts
/**
 * Recipe 5: sign an EVM transaction, a message and EIP-712 typed data
 * through viem.
 */
import type { Wallet } from '@ysnksy/react-native-wallet-core';
import { toViemAccount } from '@ysnksy/react-native-wallet-core/viem';
import {
  parseEther,
  parseGwei,
  recoverMessageAddress,
  recoverTransactionAddress,
  recoverTypedDataAddress,
  type TransactionSerializedEIP1559,
} from 'viem';

const typedData = {
  domain: { name: 'Example', version: '1', chainId: 1 },
  types: {
    Mail: [
      { name: 'to', type: 'address' },
      { name: 'contents', type: 'string' },
    ],
  },
  primaryType: 'Mail',
  message: {
    to: '0x0000000000000000000000000000000000000001',
    contents: 'Hello',
  },
} as const;

export async function signTransactionWithViem(wallet: Wallet) {
  // The signer holds a copy of the private key: destroy it when done.
  const signer = wallet.getSigner('ethereum');
  try {
    const account = toViemAccount(signer);
    // In an app, nonce and fees come from your RPC (viem's
    // `prepareTransactionRequest`): signing is offline.
    const serializedTransaction = (await account.signTransaction({
      type: 'eip1559',
      chainId: 1,
      nonce: 0,
      gas: 21_000n,
      maxFeePerGas: parseGwei('30'),
      maxPriorityFeePerGas: parseGwei('1'),
      to: '0x0000000000000000000000000000000000000001',
      value: parseEther('0.01'),
    })) as TransactionSerializedEIP1559;
    // Ready for `client.sendRawTransaction({ serializedTransaction })`.
    const from = await recoverTransactionAddress({ serializedTransaction });
    return {
      serializedTransaction,
      verified: from === account.address,
    };
  } finally {
    signer.destroy();
  }
}

export async function signWithViem(wallet: Wallet) {
  const signer = wallet.getSigner('ethereum');
  try {
    const account = toViemAccount(signer);
    const message = 'Hello from react-native-wallet-core';
    const signature = await account.signMessage({ message });
    const typedSignature = await account.signTypedData(typedData);
    // viem recovers the signer: both must be this account.
    const [fromMessage, fromTypedData] = await Promise.all([
      recoverMessageAddress({ message, signature }),
      recoverTypedDataAddress({ ...typedData, signature: typedSignature }),
    ]);
    return {
      address: account.address,
      signature,
      typedSignature,
      verified:
        fromMessage === account.address && fromTypedData === account.address,
    };
  } finally {
    signer.destroy();
  }
}
```

To send, let viem prepare the transaction (nonce, gas, fees from the RPC),
show its preview and maximum fee, then sign it with the signer and broadcast
the raw transaction: see `useSendEth` in [integrations](integrations.md).
Before signing, show the user what they sign, decoded from the transaction
itself: [confirm before signing](../guides/integration-patterns.md#confirm-before-signing).
More: [Ethereum and EVM chains](../chains/ethereum.md),
[adapters](../guides/adapters.md).
