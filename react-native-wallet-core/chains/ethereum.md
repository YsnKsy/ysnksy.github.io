# Ethereum and EVM chains

`'ethereum'` covers Ethereum and every EVM-compatible chain: Polygon,
Arbitrum, Optimism, Base, BNB Chain, Avalanche C-Chain, and testnets. The
address is the same on all of them; the transaction's `chainId` selects the
network.

## Addresses

```ts
wallet.getAccount('ethereum');              // m/44'/60'/0'/0/0, MetaMask's first account
wallet.getAccount('ethereum', { index: 1 }); // MetaMask's second account
wallet.getAccounts('ethereum', 5);
wallet.getAccount('ethereum', { path: "m/44'/60'/2'/0/0" }); // Ledger Live layout

isValidAddress('ethereum', '0x…');
```

Addresses are returned with their EIP-55 checksum (mixed case).
`isValidAddress` accepts all-lowercase and all-uppercase addresses, and
requires a correct checksum on mixed-case ones: a wrong case is a typo.

## Networks

`EVM_NETWORKS` lists the networks the library knows by name (Ethereum,
OP Mainnet, BNB Smart Chain, Polygon, Base, Arbitrum, Avalanche, ZKsync
Era, Linea, Scroll, Celo, Rootstock… and their main testnets), and
`getEvmNetwork(chainId)` finds one:

```ts
import { getEvmNetwork } from '@ysnksy/react-native-wallet-core';

const network = getEvmNetwork(tx.chainId);
const label = network ? `${network.name} (${network.nativeCurrency.symbol})` : `chain ${tx.chainId}`;
```

The list is informational: any `chainId` can be signed for, listed or not.
Rootstock (`checksum: 'eip1191'`) wallets display addresses with an
EIP-1191 checksum, whose case depends on the chain id. Pass the chain id
to display and validate them:

```ts
import { isValidAddress, toChecksumAddress } from '@ysnksy/react-native-wallet-core';

const address = wallet.getAccount('ethereum').address; // EIP-55
toChecksumAddress(address, { chainId: 30 });            // Rootstock form
isValidAddress('ethereum', rskAddress, { chainId: 30 }); // EIP-1191 or EIP-55
```

A transaction for chain 30 or 31 accepts the same two checksums in `to`,
the access list and `feeCurrency`; on other chains only EIP-55 (or a
single-case address) is accepted.

## Transactions

```ts
const eth = wallet.getSigner('ethereum');
try {
  const { rawTransaction, hash } = eth.signTransaction({
    chainId: 1,
    nonce: 7,
    gasLimit: 21_000,
    maxFeePerGas: 30_000_000_000n,        // wei
    maxPriorityFeePerGas: 1_500_000_000n, // wei
    to: '0xRecipient…',
    value: 10n ** 17n,                    // 0.1 ETH in wei
  });
  await rpc.send('eth_sendRawTransaction', [rawTransaction]);
} finally {
  eth.destroy();
}
```

### Fields

| Field | Type | Default | |
|---|---|---|---|
| `type` | `'eip1559'` \| `'legacy'` | `'eip1559'` | |
| `chainId` | `number` \| `bigint` | required | EIP-155 replay protection, always applied |
| `nonce` | `number` \| `bigint` | required | `eth_getTransactionCount(address, 'pending')` |
| `gasLimit` | `number` \| `bigint` | required | `eth_estimateGas` |
| `to` | `string` \| `null` | — | omit or `null` to deploy a contract |
| `value` | `Quantity` | `0` | wei |
| `data` | `string` | `''` | `0x`-hex calldata |
| `maxFeePerGas` | `Quantity` | required (EIP-1559) | wei |
| `maxPriorityFeePerGas` | `Quantity` | required (EIP-1559) | wei |
| `accessList` | `{ address, storageKeys[] }[]` | `[]` | EIP-2930 access list (EIP-1559 only) |
| `gasPrice` | `Quantity` | required (legacy) | wei |

`Quantity` is a `bigint`, a safe-integer `number`, or a decimal or
`0x`-hex string. Wei amounts overflow `number` quickly: **use `bigint`**
(`10n ** 18n`) or strings. A `number` above `Number.MAX_SAFE_INTEGER` throws
`InvalidArgument` instead of silently losing precision.

`chainId`, `nonce` and `gasLimit` must fit in 64 bits.

### Legacy transactions

For chains or tools that do not support EIP-1559:

```ts
eth.signTransaction({
  type: 'legacy',
  chainId: 56,
  nonce: 3,
  gasLimit: 21_000,
  gasPrice: 3_000_000_000n,
  to: '0x…',
  value: 1n,
});
```

Legacy transactions are always signed with EIP-155 (the `chainId` is in the
signature), so they cannot be replayed on another chain.

### Access lists: EIP-2930

```ts
eth.signTransaction({
  type: 'eip2930',
  chainId: 1, nonce, gasLimit, gasPrice,
  to,
  accessList: [{ address: to, storageKeys: ['0x…'] }],
});
```

EIP-1559 transactions accept `accessList` too.

### Code delegation: EIP-7702

An EIP-7702 authorization lets an account run a contract's code (smart
account features, batching, sponsorship). The account signs an
authorization; a transaction of type 4 carries it:

```ts
const authorization = eth.signAuthorization({
  chainId: 1,            // 0 = valid on every chain: avoid
  address: DELEGATE,     // the contract whose code the account will run
  nonce: accountNonce + 1, // +1 when the same account also sends the transaction
});

eth.signTransaction({
  type: 'eip7702',
  chainId: 1, nonce: accountNonce, gasLimit,
  maxFeePerGas, maxPriorityFeePerGas,
  to: eth.address,
  data, // e.g. an initialization call
  authorizationList: [authorization],
});
```

> **Show the user which contract they delegate to.** A delegate has full
> control of the account: a malicious one drains it. Only offer
> delegations to contracts your app vetted.

`recoverAuthorizationSigner(authorization)` returns the authorizing
account (for a relayer checking what it is about to submit).

### Celo: fees in a token (CIP-64)

On Celo, a CIP-64 transaction (type `0x7b`) pays its fees in an ERC-20
instead of CELO. `feeCurrency` is an allowed fee currency, or its adapter
for 6-decimal tokens such as USDC and USDT; the fees are in that
currency's units:

```ts
eth.signTransaction({
  type: 'cip64',
  chainId: 42220, nonce, gasLimit,
  maxFeePerGas, maxPriorityFeePerGas, // in fee currency units
  to, value,
  feeCurrency: CUSD,
});
```

A `feeCurrency` on any other type is refused: it would not be signed. The
preview lists the fee currency and labels the fees in its units.

### zkSync EIP-712 transactions

ZKsync Era accepts the standard types above. Its EIP-712 transactions
(type `0x71`: paymasters, contract deployment with factory deps) are
signed as typed data: use viem's zkSync actions with the
[viem adapter](../guides/adapters.md#viem), which sign them through
`signTypedData`. Show the user the paymaster before signing: it sees the
whole transaction.

### Result

```text
{
  rawTransaction: '0x02f8…', // EIP-2718 encoding, for eth_sendRawTransaction
  hash: '0x…',               // transaction hash, to track it before it is mined
}
```

### Token transfers and contract calls

The library does not encode ABI calls; use viem, ethers or any ABI encoder
to build `data`, then sign:

```ts
import { encodeFunctionData, erc20Abi } from 'viem';

const data = encodeFunctionData({
  abi: erc20Abi,
  functionName: 'transfer',
  args: [recipient, 1_000_000n], // 1 USDC (6 decimals)
});
eth.signTransaction({ chainId: 1, nonce, gasLimit, maxFeePerGas, maxPriorityFeePerGas, to: USDC, data });
```

## Messages: `personal_sign` (EIP-191)

```ts
const signature = eth.signMessage('Sign in to Example: nonce 8f3a…');
// '0x…' 65 bytes: r ‖ s ‖ v
```

A `string` is signed as its **UTF-8 bytes**. A dapp's `personal_sign`
request usually carries the message as `0x`-hex; decode it to bytes first,
or you will sign the hex text instead:

```ts
import { hexToBytes } from 'viem';
eth.signMessage(hexToBytes(params[0]));
```

The signature covers `keccak256("\x19Ethereum Signed Message:\n" + length + message)`.

## Typed data: EIP-712 (`eth_signTypedData_v4`)

```ts
const signature = eth.signTypedData({
  types: {
    EIP712Domain: [
      { name: 'name', type: 'string' },
      { name: 'version', type: 'string' },
      { name: 'chainId', type: 'uint256' },
      { name: 'verifyingContract', type: 'address' },
    ],
    Mail: [
      { name: 'from', type: 'address' },
      { name: 'to', type: 'address' },
      { name: 'contents', type: 'string' },
    ],
  },
  primaryType: 'Mail',
  domain: { name: 'Ether Mail', version: '1', chainId: 1, verifyingContract: '0x…' },
  message: { from: '0x…', to: '0x…', contents: 'Hello, Bob!' },
});
```

Pass an object or its JSON string. Malformed data throws
`InvalidTypedData`, and so does data over the limits, for signing and for
`recoverTypedDataSigner` alike: 128 KiB of JSON, 256 struct types, type
nesting of 64 (struct levels plus array dimensions), 10 000 fields once
types are expanded (every field counts), 256 bytes per type name, field
name and field type, unique field names within a struct type, 16 KiB per `encodeType` string, about 8 MiB of
`encodeType` to hash over the struct values of the message, and no cycles
between types.

EIP-712 signatures can authorize token spending without a transaction
(Permit, Permit2, order books). Show the decoded domain and message to the
user, check the `chainId` and `verifyingContract`, and refuse to sign
unknown structures blindly.

## Verifying signatures and recovering signers

No wallet needed: these work on any device or in a backend using the
WebAssembly build.

```ts
import {
  verifyMessage,
  recoverMessageSigner,
  recoverTypedDataSigner,
  recoverTransactionSigner,
} from '@ysnksy/react-native-wallet-core';

verifyMessage('ethereum', address, 'Sign in to example.com', signature); // boolean
recoverMessageSigner('ethereum', message, signature);    // '0x…' (EIP-55)
recoverTypedDataSigner(typedData, signature);              // '0x…'
recoverTransactionSigner(rawTransaction);                  // { from, hash }
```

High-s (malleable) signatures are rejected (`InvalidSignature`), as Ethereum clients do; this includes EIP-712 and `personal_sign`.

## viem and ethers

`toViemAccount(signer)` (`/viem`) and `new WalletCoreEthersSigner(signer,
provider)` (`/ethers`) plug a signer into those libraries; see
[Library adapters](../guides/adapters.md).

## Private keys and keystores

```ts
const imported = importPrivateKey('ethereum', '0x…');      // MetaMask "Export private key"
imported.exportPrivateKey();                                // '0x…'

const fromFile = await importKeystore(json, password);      // geth / MetaMask / MEW JSON
const json2 = await eth.exportKeystore(password);           // Web3 Secret Storage v3
```

Details and KDF limits in
[Importing and exporting](../guides/import-export.md#ethereum-keystores-web3-secret-storage-v3).

## Public key

```ts
eth.publicKey; // 33-byte compressed secp256k1, hex without 0x
```

## Errors

| Code | When |
|---|---|
| `InvalidArgument` | a field has the wrong type, a `number` is unsafe, EIP-1559 fees missing |
| `InvalidAddress` | `to` or an access-list address is not a valid address |
| `InvalidTransaction` | the core refused the transaction (bad hex data…) |
| `InvalidTypedData` | EIP-712 JSON malformed, inconsistent or over the size limits |
| `InvalidKey` | private key is not 32 bytes of hex |
| `InvalidKeystore`, `WrongPassword` | keystore import |
