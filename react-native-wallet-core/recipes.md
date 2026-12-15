# Recipes

Complete code for the common tasks, one page each. Every block is a file of
the [Expo example](../../examples/expo/README.md), copied here by
`yarn docs:includes --write`: CI typechecks them, runs the storage and
session recipes under Jest, and fails when a page and its file differ. The
signing recipes run on a device in the example's Maestro tour. Run them all on a device with
`yarn example:expo ios` (or `android`).

| Recipe | Example screen |
|---|---|
| [Create a wallet and back it up](create-and-back-up.md) | 1 |
| [Restore from a recovery phrase](restore.md) | 2 |
| [Unlock with biometrics, lock in the background](unlock-and-lock.md) | 3, 8 |
| [Addresses on every chain](addresses.md) | 4 |
| [Sign with viem: transaction, message, EIP-712](evm-with-viem.md) | 5 |
| [Sign a Solana transaction with @solana/kit](solana-with-kit.md) | 6 |
| [Sign a Bitcoin PSBT with bitcoinjs-lib](bitcoin-psbt.md) | 7 |
| [Test your screens with the Jest mock](testing.md) | — |

Wiring them into an app: [integrations](integrations.md) (Expo Router,
React Navigation, Zustand, React Query). The ideas behind them:
[integration patterns](../guides/integration-patterns.md).
