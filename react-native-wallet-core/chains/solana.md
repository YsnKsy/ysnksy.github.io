# Solana

Solana uses ed25519 keys derived with SLIP-0010. The library signs
serialized transactions (legacy and v0) and off-chain messages.

## Addresses

```ts
wallet.getAccount('solana');               // m/44'/501'/0'/0', Phantom's first account
wallet.getAccount('solana', { index: 1 }); // m/44'/501'/1'/0'
wallet.getAccount('solana', { path: "m/44'/501'/0'" }); // solana-keygen / Ledger layout

isValidAddress('solana', 'So1…');
```

| Wallet | Path |
|---|---|
| Phantom, Solflare, Backpack (default) | `m/44'/501'/{index}'/0'` |
| `solana-keygen`, Ledger | `m/44'/501'/{index}'` |

SLIP-0010 ed25519 only supports hardened segments: a path with a
non-hardened segment throws `InvalidDerivationPath`. The `account` option is
ignored on Solana; use `index` or `path`.

`isValidAddress` checks that the string is base58 for 32 bytes. It does not
check that the point is on the curve (strings over 44 characters are refused before decoding), because program-derived addresses
(PDAs) are valid recipients.

`publicKey` is the 32-byte ed25519 key in hex; the address is the same key
in base58.

## Transactions

Build the transaction with `@solana/web3.js` or `@solana/kit`, serialize it
**without** requiring all signatures, sign, and send:

```ts
import { Connection, PublicKey, SystemProgram, Transaction } from '@solana/web3.js';

const connection = new Connection(RPC_URL);
const sol = wallet.getSigner('solana');
try {
  const from = new PublicKey(sol.address);
  const { blockhash } = await connection.getLatestBlockhash();
  const tx = new Transaction({ feePayer: from, recentBlockhash: blockhash }).add(
    SystemProgram.transfer({ fromPubkey: from, toPubkey: new PublicKey(to), lamports: 1_000_000 })
  );
  const unsigned = tx.serialize({ requireAllSignatures: false }).toString('base64');

  const { transaction, signature, fullySigned } = sol.signTransaction(unsigned);
  if (fullySigned) {
    await connection.sendRawTransaction(Buffer.from(transaction, 'base64'));
  }
} finally {
  sol.destroy();
}
```

`signTransaction(base64)` returns:

| Field | |
|---|---|
| `transaction` | the signed transaction, base64, wire format |
| `signature` | this signer's signature, base58; it is the transaction id when this signer is the fee payer |
| `fullySigned` | `true` when every required signature is present |

Behaviour:

- Legacy and versioned (v0, with address lookup tables) transactions are
  supported.
- The signature goes in this key's slot. If the key is not a required
  signer, `SigningFailed`.
- Signatures already present for other signers are kept, so a
  multi-signer transaction can be passed from one signer to the next until
  `fullySigned` is `true`.
- Malformed input throws `InvalidTransaction`.

## Messages

```ts
const signature = sol.signMessage('Sign in to example.com\nNonce: 8f3a…'); // base58
const sig2 = sol.signMessage(new Uint8Array([1, 2, 3]));
```

`signMessage` implements the wallet standard's `signMessage` (Sign In With
Solana). It **refuses bytes that parse as a transaction message**
(`SigningFailed`), so a dapp cannot get a transfer signed behind a "sign this
message" prompt. Use `signTransaction` for transactions.

Verify a signature (no wallet needed):

```ts
import { verifyMessage } from '@ysnksy/react-native-wallet-core';
verifyMessage('solana', address, message, signature); // strict ed25519 (no small-order keys)
```

## With @solana/kit

`toKitSigner(signer)` from `@ysnksy/react-native-wallet-core/solana-kit`
is a kit transaction and message partial signer, usable as fee payer with
`signTransactionMessageWithSigners`; see
[Library adapters](../guides/adapters.md#solanakit).

## Private keys

```ts
importPrivateKey('solana', base58Keypair); // Phantom / Solflare / Backpack export (64 bytes)
importPrivateKey('solana', base58Secret);  // 32-byte secret
importPrivateKey('solana', '[174,47,…]');  // solana-keygen id.json content

sol.exportPrivateKey();  // base58 64-byte keypair: Phantom "Import private key"
sol.exportKeypairJson(); // '[174,47,…]': solana-keygen file
```

A 64-byte keypair whose public half does not match its secret half is
rejected (`InvalidKey`).

## Errors

| Code | When |
|---|---|
| `InvalidDerivationPath` | non-hardened segment, malformed path |
| `InvalidTransaction` | not base64, not a valid wire-format transaction |
| `SigningFailed` | the key is not a required signer; a message that is a transaction |
| `InvalidKey` | unparseable key, inconsistent keypair |
