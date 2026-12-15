# Preview before signing

Each signer can produce a read-only `SigningPreview` for the transaction,
authorization, typed data or message that is about to be signed. The shape is
shared across chains:

```ts
interface SigningPreview {
  chain: Chain;
  payloadType: 'transaction' | 'message' | 'typed-data' | 'authorization';
  payloadHash?: string;
  actions: readonly SigningPreviewAction[];
  warnings: readonly string[];
}

interface SigningPreviewAction {
  kind: string;
  status: 'decoded' | 'unknown' | 'high-risk';
  summary: string;
  fields: readonly { label: string; value: string }[];
}
```

`payloadHash` is a chain-specific digest or fingerprint: for example, an
EVM signing digest, a Solana message hash, a Tron transaction ID, or a hash
of the canonical PSBT. It is absent for message previews and is not always
the digest a signer computes for an individual input.

Call the preview immediately before signing, display all its actions and
warnings, then pass the same payload to the signer:

```ts
const preview = eth.previewTransaction(tx);
showSigningPreview(preview);
const signed = eth.signTransaction(tx);
```

Every action matters. A transaction can have a decoded envelope and an
unknown contract call in separate actions. `decoded` means the shown fields
were parsed, not that the action is safe. Treat `unknown` as opaque: decode
it with a trusted, chain-aware implementation or block the signature. Make
`high-risk` actions prominent and require explicit approval. The preview is
an aid for the app's confirmation screen; it does not replace your own
signing policy.

## Methods

| Signer | Preview methods |
|---|---|
| `EthereumSigner` | `previewTransaction(tx)`, `previewAuthorization(request)`, `previewTypedData(data)`, `previewMessage(message)` |
| `UtxoSigner` | `previewPsbt(psbt)`, `previewMessage(message, options?)` |
| `SolanaSigner` | `previewTransaction(base64Transaction)`, `previewMessage(message)` |
| `TronSigner` | `previewTransaction(rawDataHex)`, `previewMessage(message)` |
| `CosmosSigner` | `previewDirect(request)`, `previewAmino(signDoc)`, `previewMessage(message)` |
| `StellarSigner` | `previewTransaction(envelope, { network })`, `previewMessage(message)` |
| `Wallet` | `previewPsbt(psbt, { chain, network? })` for a wallet-wide PSBT, before `signPsbt` |

Use the same `chain` and `network` for `Wallet.previewPsbt` and
`Wallet.signPsbt`; a PSBT has no chain marker. Single-key UTXO signers use
their own chain and network. The preview lists each input and output. Input
amounts from `witness_utxo` alone are marked unknown, including Taproot
amounts: no signature has been produced yet to commit to them. A fee appears
only when every input has a matching previous transaction. Outputs are
decoded, but the preview cannot determine which output is change; compare
likely change with a descriptor from the same wallet.

## What the core decodes

- **EVM transactions:** recipient, value, chain ID, fees, access-list count
  and transaction hash. A native-value transfer is shown, with a risk flag
  because offline data cannot tell whether the recipient is a contract.
  Calls and deployments show their selector or bytecode prefix but remain
  `unknown` without ABI or bytecode interpretation. EIP-7702 delegates are
  `high-risk`.
- **EIP-712:** domain, primary type, message and signing digest are shown;
  the action remains `unknown` because the schema is not interpreted.
  Long domain or message JSON fields are clipped with a warning. Permit-like
  messages can authorize asset movement.
- **UTXO chains (Bitcoin, Litecoin, Dogecoin, Dash, DigiByte, Ravencoin):** every input and output amount, decoded
  addresses or scripts, and input amount verification; the fee is shown only
  when every input has a matching previous transaction. Taproot `witness_utxo`
  amounts remain unverified until their signatures exist.
- **Solana:** System Program transfers are decoded. Other instructions and
  unresolved v0 address lookups remain `unknown`.
- **Stellar:** every classic operation is decoded (payments, path
  payments, offers, trustlines, account options, claimable balances,
  sponsorships, clawbacks, liquidity pools), with the network, fee,
  sequence, time bounds and memo. Account merges and changes of signers,
  weights, thresholds or flags are `high-risk`. Soroban transactions are
  refused, not previewed.
- **Tron:** native TRX transfers are decoded. Contract calls include their
  fee limit, destination and calldata prefix, but remain `unknown` without a
  trusted ABI. Other contract types also remain `unknown` unless your app
  can decode and verify them. The contract's permission ID is shown, with
  a warning when it is not the owner permission.
- **Cosmos SDK:** bank sends, delegations, undelegations, reward
  withdrawals and IBC transfers are decoded, with the fee, gas, memo, fee
  payer or granter, and the signed account sequence. Authz and fee-grant messages are `high-risk`; other
  messages remain `unknown`, listed by type.
- **Messages:** UTF-8 text or raw bytes are shown with invisible control and
  bidirectional text characters escaped. Long previews are truncated and
  marked `unknown`; inspect the complete message before signing.

The native previews include a chain-specific hash or fingerprint where
available. Keep the preview adjacent to the signing confirmation so the user
can compare it with what the app will sign.
