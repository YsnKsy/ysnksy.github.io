# Cosmos SDK

Cosmos SDK chains (Cosmos Hub, Osmosis, Celestia, dYdX, Injective, Sei,
Akash…) use secp256k1 keys and bech32 addresses with a chain-specific
prefix. One `'cosmos'` chain covers them all: pick the network with a
`COSMOS_NETWORKS` preset (`chainId`) or explicit options. The library signs
`SIGN_MODE_DIRECT` transactions (the bytes CosmJS builds), legacy amino
JSON sign docs, and ADR-036 messages (Keplr `signArbitrary`).

## Accounts

```ts
wallet.getAccount('cosmos');                            // Cosmos Hub, m/44'/118'/0'/0/0
wallet.getAccount('cosmos', { chainId: 'osmosis-1' });  // osmo1…, same key as the Hub
wallet.getAccount('cosmos', { chainId: 'injective-1' }); // inj1…, m/44'/60'/0'/0/0, eth_secp256k1
wallet.getAccount('cosmos', { prefix: 'juno', index: 1 }); // any chain: prefix (+ coinType, keyType)
```

| Option | Default | |
|---|---|---|
| `chainId` | — | a chain id of `COSMOS_NETWORKS`: sets `prefix`, `coinType`, `keyType` |
| `prefix` | preset's, else `'cosmos'` | bech32 account prefix; required for an unknown `chainId` |
| `coinType` | preset's, else 60 for `eth_secp256k1` and 118 | SLIP-44 coin type of `m/44'/{coinType}'/{account}'/0/{index}` |
| `keyType` | preset's, else `'secp256k1'` | `'eth_secp256k1'` for Ethermint chains (Injective, Evmos, Dymension) |
| `index`, `account`, `path` | as for every chain | |

Explicit options override the preset. The account carries `prefix` and
`keyType`; `publicKey` is the 33-byte compressed key (hex), the one
`AuthInfo.signer_infos` holds.

- `secp256k1` addresses are `bech32(prefix, ripemd160(sha256(publicKey)))`:
  the same key has the same account on every chain, only the prefix
  differs. Some chains (Terra 330, Secret 529, Kava 459) use their own coin
  type, so Keplr shows a different key there: the presets follow Keplr.
- `eth_secp256k1` addresses are the Ethereum address bytes of the key
  under the chain's prefix (an Injective account and the Ethereum account
  of the same key hold the same 20 bytes); messages and transactions are
  signed over keccak-256 instead of SHA-256.

### Networks

`COSMOS_NETWORKS` lists the presets: `chainId`, `name`, `prefix`,
`coinType`, `keyType`, and the staking `denom` with its `decimals`.
`getCosmosNetwork(chainId)` finds one. The list is a convenience: any Cosmos
SDK chain works with its `prefix` (and `coinType`/`keyType`).

```ts
import { COSMOS_NETWORKS, getCosmosNetwork } from '@ysnksy/react-native-wallet-core';

getCosmosNetwork('celestia'); // { prefix: 'celestia', coinType: 118, denom: 'utia', decimals: 6, … }
COSMOS_NETWORKS.map((n) => n.name);
```

## Addresses

```ts
isValidAddress('cosmos', 'osmo1…');                      // any prefix of COSMOS_NETWORKS
isValidAddress('cosmos', 'osmo1…', { prefix: 'osmo' });  // exactly this prefix (any prefix allowed)
parseAddress('osmo1…'); // [{ chain: 'cosmos', kind: 'cosmos', prefix: 'osmo' }]
```

Valid addresses are lowercase bech32 (not bech32m) of 20 bytes (accounts)
or 32 bytes (module accounts, CosmWasm contracts). Without `prefix`, only
the prefixes of `COSMOS_NETWORKS` are accepted: otherwise a Bitcoin
`bc1q…` address would also read as a Cosmos address with prefix `bc`.
`parseAddress` also accepts upper-case bech32 (QR codes).

## Transactions (`SIGN_MODE_DIRECT`)

Build `bodyBytes` and `authInfoBytes` with CosmJS (or any protobuf
encoder), as for a `DirectSecp256k1Wallet`; the account number and
sequence come from the chain (`/cosmos/auth/v1beta1/accounts/{address}`).

```ts
import { encodePubkey, makeAuthInfoBytes, Registry } from '@cosmjs/proto-signing';
import { encodeSecp256k1Pubkey } from '@cosmjs/amino';
import { fromHex } from '@cosmjs/encoding';
import { defaultRegistryTypes } from '@cosmjs/stargate';

const atom = wallet.getSigner('cosmos');
try {
  const bodyBytes = new Registry(defaultRegistryTypes).encode({
    typeUrl: '/cosmos.tx.v1beta1.TxBody',
    value: {
      messages: [
        {
          typeUrl: '/cosmos.bank.v1beta1.MsgSend',
          value: { fromAddress: atom.address, toAddress: to, amount: [{ denom: 'uatom', amount: '1000000' }] },
        },
      ],
      memo: '',
    },
  });
  const authInfoBytes = makeAuthInfoBytes(
    [{ pubkey: encodePubkey(encodeSecp256k1Pubkey(fromHex(atom.publicKey))), sequence }],
    [{ denom: 'uatom', amount: '5000' }],
    200_000,
    undefined,
    undefined
  );
  const request = { bodyBytes, authInfoBytes, chainId: 'cosmoshub-4', accountNumber };
  const preview = atom.previewDirect(request); // show it, then:
  const { txRaw } = atom.signDirect(request);
  // POST /cosmos/tx/v1beta1/txs { tx_bytes: txRaw, mode: 'BROADCAST_MODE_SYNC' }
} finally {
  atom.destroy();
}
```

`signDirect(request)` returns:

| Field | |
|---|---|
| `signature` | 64-byte `r ‖ s` (low-s), base64: `TxRaw.signatures[0]` |
| `txRaw` | `TxRaw` with this signature, base64: the `tx_bytes` to broadcast |

Signatures and `TxRaw` are byte-identical to CosmJS's
(`DirectSecp256k1Wallet`, `DirectEthSecp256k1Wallet`).

Behaviour:

- `bodyBytes` and `authInfoBytes` are checked before signing: well-formed
  protobuf, at least one message with a `type_url`, UTF-8 strings, 1 MiB at
  most together (CometBFT's `max_tx_bytes`), a chain id of 1 to 50
  characters. Anything else throws `InvalidTransaction`.
- `previewDirect` decodes bank sends, delegations, undelegations, reward
  withdrawals and IBC transfers (with their IBC memo, which can make the
  destination chain forward or spend the funds); other messages are listed
  by type with the status `unknown`. Authz and fee grants (`MsgGrant`,
  `MsgExec`, `MsgGrantAllowance`, and their amino types) are `high-risk`:
  they hand control of the account to another address. The fee, gas
  limit, memo, timeout height, fee payer and granter are shown, as are
  SDK v0.53's timeout timestamp and `unordered` flag (with a warning: an
  unordered transaction stays valid until its timeout timestamp whatever
  the sequence, and sending another one does not cancel it).
- The signed account sequence is shown: `Sequence` for one signer info;
  for several, `Signer N sequence` for each of the first 8, `Signers not
  listed` for how many more, and a warning. A sequence ahead of the
  account's makes the transaction valid later, when the account reaches
  it.
- What is signed but not shown is refused with `InvalidTransaction`: an
  `AuthInfo` tip (SDK v0.46, paid from the tipper to the fee payer, as the
  amino `tip` is refused), a repeated or malformed `unordered` or
  `timeout_timestamp`, any `AuthInfo` field but the signer infos and the
  fee (the SDK allows no unknown one), a signer info that is not a
  message, has an unknown field, or a repeated or mistyped sequence, and
  any `TxBody` field the preview
  does not know whose number has bit 10 clear (0 to 1023 but the known
  ones and `extension_options`, 2048 to 3071…: critical for the SDK).
  Non-critical `TxBody` fields (bit 10 set: 1024 to 2047…) are ignored, as
  the chain ignores them.
- A decoded message is shown as the chain reads it. One whose value is
  malformed, repeats a field (the chain keeps the last one, or merges
  coins), or has fields the preview does not know (ibc-go v9 `tokens` and
  `forwarding`) is `unknown`, with the reason in its summary: it is still
  signed, as the SDK would accept it. Repeated fee fields add a warning.
- Invisible and control characters (bidi overrides, zero-width
  characters…) in the memo and every text field are shown escaped
  (`\u{202E}`), with a warning for the memo.
- The library does not check that `authInfoBytes` names this signer's key
  or the account's current sequence: a node refuses a wrong key or a past
  sequence, but a future sequence becomes valid once the account reaches
  it. Compare the `Sequence` shown with the account's.

## Amino JSON

Legacy amino signing (`SIGN_MODE_LEGACY_AMINO_JSON`), still required by
Ledger and some chains' modules:

```ts
const signature = atom.signAmino(signDoc); // a StdSignDoc object or its JSON text
atom.previewAmino(signDoc);
```

The signature covers the canonical form CosmJS's `serializeSignDoc` and
the SDK produce (keys sorted, no whitespace, `&`, `<`, `>` escaped), so the
key order you pass does not matter. The doc must have `chain_id`,
`account_number`, `sequence`, `fee`, `msgs` (each `{ type, value }`) and
`memo`, and no other member but `timeout_height` (a SDK v0.46 `tip`, paid
to a fee payer the doc does not name, is refused); numbers must be integers
(amounts are strings in amino), and nesting is limited to 32 levels.
Otherwise: `InvalidTransaction`.

The preview decodes `cosmos-sdk/MsgSend`, `MsgDelegate`, `MsgUndelegate`
and `MsgWithdrawDelegationReward` member by member. A message with members
it does not expect, or a field too long to show in full, is `unknown`, as
is every message after the 32nd (one granting permissions is
`high-risk`), for both previews.

## Messages (ADR-036)

```ts
const signature = atom.signMessage('Login to example.com: nonce 42'); // Keplr signArbitrary
verifyMessage('cosmos', address, 'Login to example.com: nonce 42', signature, {
  publicKey, // hex, or base64 as Keplr's pub_key.value
});
```

Signs the ADR-036 amino document (`sign/MsgSignData` with an empty chain
id, account number and sequence), which no chain accepts as a transaction.
Verification needs the signer's public key, since an ADR-036 signature does
not reveal it: it is `false` when the key does not belong to `address`,
for another message, for data over 1 MiB (which `signMessage` refuses),
or for a malformed signature. Pass
`keyType: 'eth_secp256k1'` for an Injective or Evmos address.

## Private keys

```ts
importPrivateKey('cosmos', '4c0883a6…', { chainId: 'osmosis-1' }); // Keplr private key export
importPrivateKey('cosmos', '4c0883a6…', { prefix: 'inj', keyType: 'eth_secp256k1' });
atom.exportPrivateKey(); // 64 hex, no prefix
```

`WalletVault.saveSigner` keeps the prefix and key type with the key.

## Errors

| Code | When |
|---|---|
| `InvalidTransaction` | malformed `bodyBytes`/`authInfoBytes` or amino doc, size or depth bound exceeded, bad chain id |
| `InvalidAddress` | prefix that is not lowercase bech32 (1 to 83 characters); malformed signer address in `verifyMessage` |
| `InvalidKey` | private key is not 32 bytes of hex; public key in `verifyMessage` not on the curve |
| `InvalidArgument` | unknown `chainId` without `prefix`, unknown `keyType`, bytes not given as `Uint8Array`, missing `publicKey` |
