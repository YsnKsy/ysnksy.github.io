# Integrations

How the [recipes](README.md) fit into an app's navigation and state. The
first three are files of the [Expo example](../../examples/expo/README.md),
typechecked in CI; the React Navigation sketch is not part of it.

## Zustand: the session

One vault for the app, and the unlocked wallet in a store outside React
state: a `Wallet` is a handle to native memory, not data. Replacing the
wallet destroys the previous one, so no seed is left behind.

<!-- include: examples/expo/src/session.ts -->
```ts
/**
 * The app's session, in a Zustand store: one vault, and the unlocked wallet
 * kept outside React state (a handle to native memory, not data).
 * Components subscribe with `useSession`; code outside React uses
 * `useSession.getState()`.
 */
import * as SecureStore from 'expo-secure-store';
import { create } from 'zustand';
import {
  createExpoSecureStore,
  WalletVault,
  type Wallet,
} from '@ysnksy/react-native-wallet-core';

import { lockWallet } from './recipes/session';

export const WALLET_ID = 'main';

/** Phrases in the Keychain / Keystore, behind biometrics, never synced. */
export const vault = new WalletVault(createExpoSecureStore(SecureStore));

interface Session {
  vault: WalletVault;
  wallet: Wallet | null;
  /** Replaces the wallet, wiping the previous one from native memory. */
  setWallet: (wallet: Wallet | null) => void;
  lock: () => void;
  lockInBackground: boolean;
  setLockInBackground: (on: boolean) => void;
}

export const useSession = create<Session>()((set, get) => ({
  vault,
  wallet: null,
  setWallet: (wallet) => {
    const previous = get().wallet;
    if (previous !== wallet) lockWallet(previous);
    set({ wallet });
  },
  lock: () => get().setWallet(null),
  lockInBackground: true,
  setLockInBackground: (lockInBackground) => set({ lockInBackground }),
}));
```

## Expo Router: screens that need the wallet

`Stack.Protected` hides the screens that need an unlocked wallet: locked,
they redirect to the home screen, and locking removes them from the
history. The layout also locks the wallet when the app goes to the
background ([recipe](unlock-and-lock.md)).

<!-- include: examples/expo/app/_layout.tsx -->
```tsx
import { Stack } from 'expo-router';
import { StatusBar } from 'expo-status-bar';
import { useEffect } from 'react';

import { lockOnBackground } from '@/recipes/session';
import { useSession } from '@/session';

export default function RootLayout() {
  const unlocked = useSession((s) => s.wallet !== null);

  useEffect(
    () =>
      lockOnBackground(() => {
        const session = useSession.getState();
        if (session.lockInBackground) session.lock();
      }),
    []
  );

  return (
    <>
      <StatusBar style="auto" />
      <Stack>
        <Stack.Screen name="index" options={{ title: 'Wallet Core' }} />
        <Stack.Screen
          name="create"
          options={{ title: '1. Create & back up' }}
        />
        <Stack.Screen name="restore" options={{ title: '2. Restore' }} />
        <Stack.Screen name="unlock" options={{ title: '3. Unlock' }} />
        {/* Screens that need the wallet: locked, they redirect to the home
            screen, and locking removes them from the history. */}
        <Stack.Protected guard={unlocked}>
          <Stack.Screen name="accounts" options={{ title: '4. Addresses' }} />
          <Stack.Screen name="evm" options={{ title: '5. EVM with viem' }} />
          <Stack.Screen
            name="solana"
            options={{ title: '6. Solana with kit' }}
          />
          <Stack.Screen name="bitcoin" options={{ title: '7. Bitcoin PSBT' }} />
        </Stack.Protected>
        <Stack.Screen name="session" options={{ title: '8. Lock' }} />
      </Stack>
    </>
  );
}
```

## React Query: balances and sending

Balances are server state: a query, cached and refetched. Sending is a side
effect: a mutation, whose signer lives only for the call. The library stays
offline; viem's clients do the RPC. The RPC proposes the nonce, gas and
fees: the mutation caps the fee, shows the core's preview of the exact
transaction and its maximum fee, and signs only once the user confirms.

<!-- include: examples/expo/src/integrations/queries.ts -->
```ts
/**
 * React Query around the wallet: balances are server state (a query, cached
 * and refetched), sending is a side effect (a mutation). The library stays
 * offline: viem's client does the RPC, the wallet only signs.
 *
 * Wrap the app in `<QueryClientProvider client={queryClient}>`.
 */
import {
  QueryClient,
  useMutation,
  useQuery,
  useQueryClient,
} from '@tanstack/react-query';
import type { SigningPreview } from '@ysnksy/react-native-wallet-core';
import {
  createPublicClient,
  createWalletClient,
  http,
  parseEther,
  type Address,
  type Hex,
} from 'viem';
import { mainnet } from 'viem/chains';

import { useSession } from '@/session';

export const queryClient = new QueryClient();
const client = createPublicClient({ chain: mainnet, transport: http() });
const rpc = createWalletClient({ chain: mainnet, transport: http() });

/** Most a send may pay in fees, whatever the RPC proposes: set your own. */
const MAX_FEE_WEI = parseEther('0.005');

export function useEthBalance(address: Address | undefined) {
  return useQuery({
    queryKey: ['balance', 'ethereum', address],
    queryFn: () => client.getBalance({ address: address! }),
    enabled: address !== undefined,
  });
}

export interface SendEth {
  to: Address;
  value: bigint;
  /** Shows the decoded transaction and its maximum fee; true to sign. */
  confirm: (preview: SigningPreview, maxFeeWei: bigint) => Promise<boolean>;
}

export function useSendEth() {
  const queries = useQueryClient();
  return useMutation({
    mutationFn: async ({ to, value, confirm }: SendEth) => {
      const wallet = useSession.getState().wallet;
      if (!wallet) throw new Error('Wallet locked');
      // A signer holds a key copy: one per transaction, destroyed after.
      const signer = wallet.getSigner('ethereum');
      try {
        // The RPC proposes nonce, gas and fees: untrusted until shown.
        const request = await rpc.prepareTransactionRequest({
          account: signer.address as Address,
          to,
          value,
          type: 'eip1559',
        });
        const { gas, maxFeePerGas, maxPriorityFeePerGas } = request;
        if (
          gas === undefined ||
          maxFeePerGas === undefined ||
          maxPriorityFeePerGas === undefined
        ) {
          throw new Error('The RPC returned no EIP-1559 fees');
        }
        const tx = {
          chainId: mainnet.id, // The app's chain, not the RPC's.
          nonce: request.nonce,
          gasLimit: gas,
          to,
          value,
          maxFeePerGas,
          maxPriorityFeePerGas,
        };
        const maxFeeWei = gas * maxFeePerGas;
        if (maxFeeWei > MAX_FEE_WEI) throw new Error('Fee above the limit');
        // What the user approves is decoded from the transaction signed.
        if (!(await confirm(signer.previewTransaction(tx), maxFeeWei))) {
          throw new Error('Rejected by the user');
        }
        const { rawTransaction } = signer.signTransaction(tx);
        return await rpc.sendRawTransaction({
          serializedTransaction: rawTransaction as Hex,
        });
      } finally {
        signer.destroy();
      }
    },
    onSuccess: () => queries.invalidateQueries({ queryKey: ['balance'] }),
  });
}
```

## React Navigation

Expo Router is built on React Navigation; without it, render the protected
screens only while a wallet is unlocked: React Navigation then removes them
when the wallet locks.

```tsx
import { createNativeStackNavigator } from '@react-navigation/native-stack';

const Stack = createNativeStackNavigator();

export function RootStack() {
  const unlocked = useSession((s) => s.wallet !== null);
  return (
    <Stack.Navigator>
      {unlocked ? (
        <Stack.Screen name="Accounts" component={AccountsScreen} />
      ) : (
        <Stack.Screen name="Unlock" component={UnlockScreen} />
      )}
    </Stack.Navigator>
  );
}
```
