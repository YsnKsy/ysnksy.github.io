# Function: WalletProvider()

> **WalletProvider**(`__namedParameters`): `Element`

Defined in: react.tsx:117

Holds one wallet of a `WalletVault` for the subtree, and locks it when
unmounted, hidden or pointed at another vault or id.

## Parameters

### \_\_namedParameters

`Readonly`\<[`WalletProviderProps`](../interfaces/WalletProviderProps.md)\>

## Returns

`Element`

## Example

```tsx
const vault = new WalletVault(createKeychainStore(Keychain)); // module level

export function App() {
  return (
    <WalletProvider vault={vault} walletId="main">
      <Home />
    </WalletProvider>
  );
}

function Home() {
  const { status, accounts, unlockWallet } = useWallet();
  if (status !== 'unlocked') return <Button title="Unlock" onPress={() => unlockWallet()} />;
  return <Text>{accounts[0]?.address}</Text>;
}
```
