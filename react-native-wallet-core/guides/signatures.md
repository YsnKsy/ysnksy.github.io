# Message signatures: sign, verify, recover

Every chain can sign a message (proof of ownership, sign-in) and verify one.
Verification needs no wallet: it works in a watch-only app or, with the
[WebAssembly build](../getting-started/web-and-node.md), on a server.

| Chain | Format | Sign | Verify / recover |
|---|---|---|---|
| Ethereum / EVM | EIP-191 `personal_sign` | `EthereumSigner.signMessage` | `verifyMessage`, `recoverMessageSigner('ethereum', …)` |
| | EIP-712 typed data | `signTypedData` | `recoverTypedDataSigner` |
| Tron | TIP-191 (`signMessageV2`) | `TronSigner.signMessage` | `verifyMessage`, `recoverMessageSigner('tron', …)` |
| Solana | ed25519 over the bytes | `SolanaSigner.signMessage` | `verifyMessage` |
| Cosmos SDK | ADR-036 (Keplr `signArbitrary`) | `CosmosSigner.signMessage` | `verifyMessage` with `{ publicKey }` |
| Stellar | SEP-53 (ed25519 over SHA-256 of the prefixed message, base64) | `StellarSigner.signMessage` | `verifyMessage` |
| Bitcoin | BIP-322 (`smp…` / `ful…`), legacy | `UtxoSigner.signMessage` | `verifyMessage`, `verifyUtxoMessage` |
| Litecoin, Dogecoin, Dash, DigiByte, Ravencoin | legacy `signmessage` (each coin's magic) | `UtxoSigner.signMessage` | `verifyMessage`, `verifyUtxoMessage` |

```ts
import { verifyMessage } from '@ysnksy/react-native-wallet-core';

const signature = signer.signMessage('Sign in to example.com, nonce 8d2f');
verifyMessage(signer.chain, signer.address, 'Sign in to example.com, nonce 8d2f', signature); // true
```

Before asking for approval, use the signer's `previewMessage(message)` to
display the exact UTF-8 text or bytes. Invisible controls and bidirectional
text characters are escaped; long previews are marked `unknown`. For
transaction and typed-data previews, see [Preview before signing](signing-previews.md).

`verifyMessage` returns `false` for a malformed signature. It throws
`InvalidArgument` for an unknown chain or an unknown network (UTXO), and
`InvalidAddress` for a malformed address of a UTXO chain or Cosmos; on
Ethereum, Tron, Solana and Stellar a malformed address gives `false`.
Cosmos verification also needs the signer's public key (`options.publicKey`,
hex or base64): an ADR-036 signature does not reveal it.

## Bitcoin: BIP-322 and legacy

```ts
const btc = wallet.getSigner('bitcoin', { addressType: 'taproot' });
btc.signMessage('proof of reserves');                       // BIP-322 (default on Bitcoin)
wallet.getSigner('bitcoin', { addressType: 'legacy' })
  .signMessage('hello', { format: 'legacy' });               // Electrum / Bitcoin Core `signmessage`
```

- **BIP-322** is what Sparrow, Bitcoin Core 31+, Unisat and Xverse produce.
  Native SegWit and Taproot use the compact "simple" form (`smp…`), legacy
  and nested SegWit the "full" form (`ful…`).
- **Legacy** covers P2PKH, nested and native SegWit (BIP-137 headers).
  Taproot has no legacy format.

`verifyUtxoMessage` tells *valid*, *invalid* and *inconclusive* apart:

```ts
verifyUtxoMessage('bitcoin', address, message, signature);
// { status: 'valid', lockTime: 0, sequence: 0 } | { status: 'invalid' } | { status: 'inconclusive' }
```

*Inconclusive* means a well-formed proof for a script this library does not
evaluate (anything but single-key and standard P2WSH multisig); other verifiers may
accept it. Proofs of funds (`pof…`) are not evaluated: `verifyUtxoMessage`
returns `inconclusive` for them, and `verifyMessage` returns `false`.

## Ethereum and Tron: recovering the signer

ECDSA signatures carry the signer: `recoverMessageSigner` returns the
address (EIP-55 checksummed on Ethereum, `T…` on Tron). Compare it to the
address you expected; `verifyMessage` does exactly that, case-insensitively
on Ethereum. High-s signatures are rejected (`InvalidSignature`) for
`personal_sign`, EIP-712 and TIP-191 alike.

## Sign-in with a wallet

For "Sign-In with Ethereum" (EIP-4361) or Solana's equivalent, build the
message text with a SIWE library and sign it with `signMessage`; check it
server-side with `verifyMessage` and your nonce.
