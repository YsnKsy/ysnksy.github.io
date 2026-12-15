# Stellar

Stellar uses ed25519 keys derived with SLIP-0010 on the SEP-0005 path.
The library signs transaction envelopes (classic operations, fee-bump) and
SEP-53 messages. Building, fee estimation and submission stay with your
app (stellar-base, Horizon, Stellar RPC).

## Addresses

```ts
wallet.getAccount('stellar');               // G…  m/44'/148'/0'
wallet.getAccount('stellar', { index: 1 }); // G…  m/44'/148'/1'

isValidAddress('stellar', 'GA7QYNF7SOWQ3GLR2BGMZEHXAVIRZA4KVWLTJJFC7MGXUA74P7UJVSGZ'); // true
```

| Wallet | Path |
|---|---|
| Freighter, Lobstr, xBull, Ledger, Stellar CLI (SEP-0005) | `m/44'/148'/{index}'` |

The index is the account segment, as SEP-0005 defines it: the `account`
option is ignored on Stellar; use `index` or `path`. SLIP-0010 ed25519 only
supports hardened segments: a path with a non-hardened segment throws
`InvalidDerivationPath`.

Addresses are StrKey (SEP-23): `G…` for an account (56 characters) and
`M…` for a muxed account (an account and a 64-bit id, 69 characters).
`isValidAddress` and `parseAddress` accept both, and check the base32
encoding (upper case, canonical), the version byte and the CRC16 checksum;
`S…` seeds, contracts (`C…`) and other StrKey types are not addresses.
`publicKey` is the 32-byte ed25519 key in hex.

## Transactions

Build the transaction with
[`@stellar/stellar-sdk`](https://github.com/stellar/js-stellar-sdk), which
now includes `@stellar/stellar-base` (deprecated on its own; the classes
below are the same in both), pass its envelope as base64 XDR, then submit
the signed envelope:

```ts
import { Account, Asset, Networks, Operation, TransactionBuilder } from '@stellar/stellar-base';

const xlm = wallet.getSigner('stellar');
try {
  const { sequence } = await horizon.loadAccount(xlm.address); // your Horizon client
  const tx = new TransactionBuilder(new Account(xlm.address, sequence), {
    fee: '100',
    networkPassphrase: Networks.PUBLIC,
  })
    .addOperation(Operation.payment({ destination: to, asset: Asset.native(), amount: '10' }))
    .setTimeout(180)
    .build();
  const envelope = tx.toEnvelope().toXDR('base64');

  const preview = xlm.previewTransaction(envelope, { network: 'public' }); // show it
  const { signedEnvelope, hash } = xlm.signTransaction(envelope, { network: 'public' });
  await horizon.submitTransaction(TransactionBuilder.fromXDR(signedEnvelope, Networks.PUBLIC));
} finally {
  xlm.destroy();
}
```

The signature covers the network: pass `{ network: 'public' | 'testnet' |
'futurenet' }` or, for another network, `{ networkPassphrase }`. Exactly
one of the two is required (`InvalidArgument` otherwise); the passphrases
are exported as `STELLAR_NETWORKS`.

`signTransaction(envelope, network)` returns:

| Field | |
|---|---|
| `signedEnvelope` | the envelope with this signature added, base64 XDR |
| `hash` | the transaction hash, hex: the id Horizon and explorers show |
| `signature` | this signer's ed25519 signature, base64 |

Behaviour:

- v1 envelopes (`ENVELOPE_TYPE_TX`) and fee-bump envelopes are signed. A
  fee-bump is signed by its fee source; sign the inner transaction first,
  then build the fee-bump around it.
- The signature is added after those already present, so a
  multi-signature transaction goes from one signer to the next. Signing
  twice with the same key adds it once; an envelope holds at most 20
  signatures (`SigningFailed`).
- Which keys must sign (account thresholds, extra signers) is decided by
  the network: the library cannot tell, and signs any well-formed envelope.
- Soroban transactions (`invokeHostFunction`, `extendFootprintTtl`,
  `restoreFootprint`, Soroban resource data) and v0 envelopes are refused
  with `InvalidTransaction`: their content cannot be shown before signing.
- Malformed XDR, an envelope over 64 KiB, more than 100 operations, or a
  passphrase over 256 bytes throws `InvalidTransaction` before any key use.

### Preview

`previewTransaction(envelope, network)` decodes the network, source,
fee, sequence number, preconditions (time and ledger bounds, minimum
sequence, extra signers), memo and every operation, with amounts in units
(7 decimals) and assets as `CODE:ISSUER`. `payloadHash` is the transaction
hash. Account merges, and `setOptions` that change signers, weights,
thresholds or flags, are `high-risk`. Warnings name a transaction without
expiry and a passphrase that is not one of the three public networks.

Text from the envelope (memo, home domain, data names) is shown with
invisible, bidirectional and control characters escaped (`\\u{202E}`),
and as hex when it is not UTF-8; a memo that needed it adds a warning,
because exchanges credit deposits by memo. A muxed account is shown with
the `G…` account behind it and its id (`M… (account G…, id 7)`). A
fee-bump preview also counts the signatures of the inner transaction.

## Messages

```ts
const signature = xlm.signMessage('Sign in to example.com\nNonce: 8f3a…'); // base64
verifyMessage('stellar', address, message, signature); // G… or M… address
```

Messages follow SEP-53: the signature covers SHA-256 of
`"Stellar Signed Message:\n"` followed by the message, as
`stellar message sign` and Freighter make it. The prefix keeps a message
signature from ever being a transaction signature. Verification is strict
ed25519; a malformed signature gives `false`.

## Private keys

```ts
importPrivateKey('stellar', 'S…'); // secret seed: Freighter, Lobstr, Stellar Laboratory
xlm.exportPrivateKey();             // 'S…'
```

The seed must be a canonical StrKey with a correct checksum (`InvalidKey`
otherwise).

## Errors

| Code | When |
|---|---|
| `InvalidArgument` | the envelope is not a string; not exactly one of `network` and `networkPassphrase`, an unknown `network` |
| `InvalidDerivationPath` | non-hardened segment, malformed path |
| `InvalidTransaction` | not base64, malformed or oversized XDR, a Soroban transaction, a v0 envelope, an empty or over-long passphrase |
| `SigningFailed` | the envelope already holds 20 signatures |
| `InvalidKey` | not an `S…` seed |
