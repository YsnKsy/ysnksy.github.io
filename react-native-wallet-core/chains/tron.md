# Tron

Tron uses secp256k1 keys, like Ethereum, with Base58Check `T…` addresses.
The library signs transactions given as `raw_data_hex` and TIP-191
messages.

## Addresses

```ts
wallet.getAccount('tron');               // m/44'/195'/0'/0/0, TronLink's first account
wallet.getAccount('tron', { index: 1 });
isValidAddress('tron', 'T…');
```

## Transactions

Build the transaction with TronWeb or the node's HTTP API
(`/wallet/createtransaction`, `/wallet/triggersmartcontract`…). Both return
a JSON transaction with a `raw_data_hex` field: that is what you sign.

```ts
import { TronWeb } from 'tronweb';

const tronWeb = new TronWeb({ fullHost: 'https://api.trongrid.io' });
const trx = wallet.getSigner('tron');
try {
  const tx = await tronWeb.transactionBuilder.sendTrx(to, 1_000_000, trx.address); // 1 TRX in sun
  const { txid, signature } = trx.signTransaction(tx.raw_data_hex);

  const signed = { ...tx, txID: txid, signature: [signature] };
  await tronWeb.trx.sendRawTransaction(signed);
} finally {
  trx.destroy();
}
```

`signTransaction(rawDataHex)` returns:

| Field | |
|---|---|
| `txid` | SHA-256 of `raw_data`, hex: the transaction id shown by explorers |
| `signature` | 65-byte `r ‖ s ‖ v` signature, hex without `0x`, `v` = 27 + recovery id, as TronWeb produces it |

Append `signature` to the transaction's `signature` array before
broadcasting.

Behaviour:

- **The `txID` is recomputed, never trusted.** A server can send a
  `txID` that does not match `raw_data`; the library ignores it and signs
  the hash of the bytes it actually checked. Use the returned `txid`.
- `raw_data` is parsed strictly: reference block, expiration, and exactly
  one contract with a type and a parameter. Anything else throws
  `InvalidTransaction`. Unknown but well-formed fields are allowed, for
  forward compatibility.
- Show the contract before signing. The library decodes TRX transfers and
  `TriggerSmartContract` calls (the function selector, not its ABI
  arguments); decode the other contract types, and a call's arguments
  (TRC-20 recipient and amount), yourself.
- `previewTransaction` shows the contract's type number and type URL. The
  URL is escaped and cut at 128 characters, and a URL that is not a plain
  `type.googleapis.com/protocol.<Name>` adds a warning: the node does not
  check it, so it can name another contract than the type it carries.
  A `TriggerSmartContract` is shown with its sender (`From`), contract,
  call value and function selector; any field it does not read (a TRC-10
  token value) leaves it undecoded, with a warning.
- `raw_data.data`, the memo TronWeb sets with `addUpdateData`, is signed:
  `previewTransaction` shows it (escaped, cut at 512 characters, or as hex
  when it is not UTF-8) with its size and a warning. On a repeated memo
  (or expiration, contract or fee limit), `previewTransaction` throws `InvalidTransaction`; `signTransaction` signs
  it as given. Other signed fields the preview does not show (`auths`,
  `scripts`, unknown fields) add a warning naming their field numbers (the
  first 16, then how many more). Fields of the contract are named under
  `11.` (`provider` is `11.3`, `ContractName` `11.4`) and extra fields of
  its `Any` parameter under `11.2.`. The size of `raw_data` (`Raw data
  bytes`), on which the network bills bandwidth, is always shown.
- The contract's `Permission_id` is shown when present (`Permission ID`,
  read as the `int32` the network reads);
  a permission other than 0 (the owner) adds a warning, since it decides
  which keys and threshold authorize the transaction. A repeated or
  mistyped one makes `previewTransaction` throw `InvalidTransaction`.

## Messages (TIP-191)

```ts
const signature = trx.signMessage('Hello Tron'); // TronWeb signMessageV2 format
```

Signs `keccak256("\x19TRON Signed Message:\n" + length + message)`. The
prefix ensures a message signature can never be a valid transaction
signature. Strings are signed as UTF-8; pass a `Uint8Array` for raw bytes.

Verify or recover the signer (no wallet needed):

```ts
recoverMessageSigner('tron', 'Hello Tron', signature); // 'T…'
verifyMessage('tron', address, 'Hello Tron', signature); // boolean
```

## Private keys

```ts
importPrivateKey('tron', '4c0883a6…'); // 64 hex, 0x optional (TronLink export)
trx.exportPrivateKey();                // 64 hex, no prefix
```

The same 32-byte key is valid on Ethereum, with a different address
format.

## Errors

| Code | When |
|---|---|
| `InvalidTransaction` | `raw_data_hex` is not hex or not a well-formed `Transaction.raw` |
| `InvalidKey` | private key is not 32 bytes of hex |
