# Library adapters: viem, ethers, @solana/kit, bitcoinjs-lib

Each adapter is a subpath of the package; it needs the library as a peer
dependency, and only the apps that import it pay for it. The key stays in
native memory: the adapters only pass data to sign and signatures back.

## viem

```ts
import { createWalletClient, http } from 'viem';
import { mainnet } from 'viem/chains';
import { toViemAccount } from '@ysnksy/react-native-wallet-core/viem';

const account = toViemAccount(wallet.getSigner('ethereum'));
const client = createWalletClient({ account, chain: mainnet, transport: http() });
await client.sendTransaction({ to, value: 1n });
await client.signTypedData({ domain, types, primaryType, message });
await client.signAuthorization({ contractAddress: DELEGATE }); // EIP-7702
```

Transaction types: legacy, EIP-2930, EIP-1559, EIP-7702 and Celo CIP-64
(a `feeCurrency` makes it one, as viem's `celo` chain sends it). zkSync
EIP-712 transactions (paymasters, factory deps) work through viem's
zkSync actions, which sign them with `signTypedData`. Fields this core
cannot encode (EIP-4844 `blobs`/`blobVersionedHashes`/`maxFeePerBlobGas`,
zkSync `paymaster`/`factoryDeps`/`customSignature`/`gasPerPubdata` or
ethers' `customData` sent to `signTransaction`, Celo CIP-42 `gatewayFee`)
are refused rather than left out of what is signed. ethers cannot build
CIP-64 transactions: `WalletCoreEthersSigner` refuses a `feeCurrency` (use
the viem adapter or `signTransaction({ type: 'cip64', … })`).
`sign({ hash })` (raw hash signing) is deliberately absent.

Both EVM adapters take an `EthereumSigner`, or any object with its
`address`, `signMessage`, `signTypedData`, `signTransaction` and
`signAuthorization` (`type EthereumAdapterSigner`, exported by `/viem`
and `/ethers`), as synchronous methods: a wrapper that logs or applies a
policy, or another key store. A confirmation the user answers later does
not fit, as the adapters use what the method returns. `toViemAccount` also reads `publicKey`. Whatever such an object
signs is its own responsibility: the checks of the core signer (previews,
chain separation) only apply when the core signer does the signing.

## ethers v6

```ts
import { JsonRpcProvider } from 'ethers';
import { WalletCoreEthersSigner } from '@ysnksy/react-native-wallet-core/ethers';

const signer = new WalletCoreEthersSigner(wallet.getSigner('ethereum'), new JsonRpcProvider(url));
await signer.sendTransaction({ to, value: 1n });
await contract.connect(signer).transfer(to, amount);
await signer.authorize({ address: DELEGATE }); // EIP-7702
```

`signer.signer` keeps the type passed to the constructor
(`WalletCoreEthersSigner<S>`, `EthereumSigner` by default), and
`connect(provider)` returns a `WalletCoreEthersSigner<S>` over the same
signer.

## @solana/kit

```ts
import { toKitSigner } from '@ysnksy/react-native-wallet-core/solana-kit';

const signer = toKitSigner(wallet.getSigner('solana'));
const message = pipe(
  createTransactionMessage({ version: 0 }),
  (m) => setTransactionMessageFeePayerSigner(signer, m),
  /* lifetime, instructions… */
);
const signed = await signTransactionMessageWithSigners(message);
```

The signer implements kit's transaction and message partial-signer
interfaces.

## bitcoinjs-lib

```ts
import { signBitcoinjsPsbt } from '@ysnksy/react-native-wallet-core/bitcoinjs';

const { signed, signedInputs, fee } = signBitcoinjsPsbt(wallet, psbt, {
  chain: 'bitcoin', // required with a Wallet
});
signed.finalizeAllInputs();
const tx = signed.extractTransaction();
```

Works with a `Wallet` (any account, from the PSBT's BIP-32 derivations) or a
single `UtxoSigner`. There is no `Signer` with `sign(hash)`: bitcoinjs never
sees a key or signs blindly.

Options (`signBitcoinjsPsbt(signer, psbt, options)`):

- `network`: bitcoinjs' `Network` of the returned `Psbt` (default bitcoin
  mainnet). It does not restrict signing.
- `finalize` (default `false`): finalize and extract when every input is
  signed; left off, bitcoinjs can still combine or finalize.
- `trustWitnessUtxo`, `chain`, `signingNetwork`, `allowAnyCoinType`:
  passed to
  [`signPsbt`](../reference/api.md#signpsbtpsbt-string-options-walletsignpsbtoptions-signedpsbt)
  as `trustWitnessUtxo`, `chain`, `network` and `allowAnyCoinType`.
  `signingNetwork` is the wallet's network name (`'mainnet'`, `'testnet'`)
  for `chain`, not a bitcoinjs `Network`. With a `Wallet`, `chain` (or
  `allowAnyCoinType: true` for a trusted PSBT) is required.

A PSBT built with `addInput({ witnessUtxo })` only is refused with
`InvalidPsbt`: its amounts are unverified (CVE-2020-14199). Add
`nonWitnessUtxo` (the full previous transaction) to each SegWit v0 input, or
pass `trustWitnessUtxo: true` for a PSBT you built yourself and check the
fee: no `fee` is returned for unverified amounts.

## Compatibility

These adapters are tested against the real core (WebAssembly build) in CI:
signatures and transactions must be byte-identical to viem's, ethers' and
kit's for the same key, and bitcoinjs must validate and finalize the PSBTs
(`src/__cross__`).
