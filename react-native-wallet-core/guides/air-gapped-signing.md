# Air-gapped signing over QR

The `/airgap` API encodes and decodes Blockchain Commons UR (BC-UR) frames.
It does not include a camera or QR renderer: use the app's camera to feed
scanned text into `AirGapQrDecoder`, and render `AirGapQrEncoder.nextPart()`
as an animated QR code.

The transport supports Bitcoin `crypto-psbt`, Bitcoin `crypto-account`,
Ethereum `crypto-hdkey`, and EIP-4527 `eth-sign-request` / `eth-signature`.
The hardware device keeps its private key offline; only a public account,
unsigned payload and returned signatures cross the QR link.

## Bitcoin PSBT

Encode an unsigned PSBT and advance the QR animation on a timer:

```ts
import { encodeCryptoPsbtUr } from '@ysnksy/react-native-wallet-core/airgap';
import { Psbt } from 'bitcoinjs-lib';

declare const unsignedPsbt: Psbt;
declare function setQrValue(frame: string): void;

const encoder = encodeCryptoPsbtUr(unsignedPsbt.toBase64());
setQrValue(encoder.nextPart()); // call again from the QR animation timer
```

Scan the returned frames. The decoder rejects other UR types and bounds the
message to 2 MiB by default, with a 16 MiB absolute ceiling, and to 1,000
fountain parts and 10,000 new frames (about 200 KB in the encoder's 200-byte
fragments). It refuses a fragment whose length does not match its part
count and skips frames it has already read: they do not count. A frame's
fountain part must be exactly the CBOR an encoder writes (an array of
five items: four unsigned integers of at most 32 bits, then a fragment of
1 to 4,096 bytes that ends the frame), checked before bc-ur decodes it;
anything else is `Invalid QR fragment`. It ignores
mixed parts that mix more than 32 fragments (a scan completes as fast
without them) and holds at most the part count plus 100 mixed parts
waiting to reduce, but still takes parts that mix a single fragment: a
scan can start anywhere in the animation. Configure a larger
`maxMessageBytes`, `maxParts` and `maxFrames` only when the PSBT and QR
source are trusted: each new mixed frame costs work linear in the part
count, times the parts the decoder holds.

```ts
import {
  AirGapQrDecoder,
  decodeCryptoPsbtUrPayload,
} from '@ysnksy/react-native-wallet-core/airgap';
import {
  assertPsbtResponseMatchesRequest,
  combinePsbtResponse,
} from '@ysnksy/react-native-wallet-core/bitcoinjs';
import { Psbt } from 'bitcoinjs-lib';

declare const unsignedPsbt: Psbt; // the same request PSBT sent to the device
const decoder = new AirGapQrDecoder('crypto-psbt');
function onQrScanned(frame: string) {
  const progress = decoder.receivePart(frame);
  if (progress.state === 'error') throw new Error(progress.error);
  if (progress.state !== 'complete') return;

  const signedBase64 = decodeCryptoPsbtUrPayload(decoder.result());
  const response = Psbt.fromBase64(signedBase64);
  assertPsbtResponseMatchesRequest(unsignedPsbt, response);
  const combined = combinePsbtResponse(unsignedPsbt, response);
  // Verify signatures, preview outputs and fees, then finalize deliberately.
  void combined;
}
void onQrScanned;
```

`assertPsbtResponseMatchesRequest` compares version, locktime, every input
outpoint and sequence, and every output script and value. It does not verify
the signatures. Verify all signatures with the configured bitcoinjs ECC
implementation, inspect the transaction, and only then finalize or broadcast.
For the preview shape this library offers, see
[Signing previews](signing-previews.md).

## Import a Bitcoin account

Use `new AirGapQrDecoder('crypto-account')` and pass its completed result to
`decodeCryptoAccountUrPayload`. It returns the master fingerprint and output
descriptors. Private key payloads are refused. An xpub cannot spend, but it
can reveal the account's addresses and transaction history; treat it as
private information.

## Import an Ethereum account

EIP-4527 hardware wallets commonly export `crypto-hdkey`. Decode it with
`new AirGapQrDecoder('crypto-hdkey')` and `decodeCryptoHdKeyUrPayload` to get
the public extended key, origin path and master fingerprint. The helper
refuses private or master keys.

## Create an EIP-4527 request

The caller supplies the already-serialized bytes. Use RLP bytes for a legacy
transaction, typed transaction bytes for EIP-2718 transactions, UTF-8 JSON
bytes for EIP-712 data, or the raw message bytes for a personal message.

```ts
import { createEip4527SignRequest } from '@ysnksy/react-native-wallet-core/airgap';

declare const unsignedTransactionBytes: Uint8Array;
declare const signerAddress: string;
declare function renderQr(frame: string): void;

const { requestId, encoder } = createEip4527SignRequest({
  signData: unsignedTransactionBytes,
  dataType: 'typed-transaction',
  chainId: 1,
  derivationPath: "m/44'/60'/0'/0/0",
  masterFingerprint: '73c5da0a',
  address: signerAddress,
  origin: 'Example Wallet',
});
renderQr(encoder.nextPart());
void requestId; // retain it with the request for response matching
```

When the device returns `eth-signature`, scan it with
`new AirGapQrDecoder('eth-signature')`, then pass the completed payload and
the original `requestId` to `decodeEip4527SignatureUrPayload`. It rejects a
response with a different request id or a signature that is not 65 bytes.
The application must still recover and compare the signer address, attach
the signature to the original request, and preview the result before sending
it to a network.

## Platform integration

- Stop the QR animation and clear the encoder when the signing view closes.
- Clear decoder state when the request is cancelled or changes.
- Show progress and allow the user to restart a failed scan.
- If secure random UUID generation is unavailable in the runtime, pass a
  unique `requestId`; React Native apps can load `react-native-get-random-values`
  before app startup to provide `crypto.getRandomValues`.
- Never log QR payloads. They contain public keys, transaction details, and
  signatures that can reveal sensitive wallet activity.
- The `crypto-account` and `crypto-hdkey` helpers import public key material;
  they do not create a watch-only `Wallet` or connect to a network.

The EVM encoding follows [EIP-4527](https://eips.ethereum.org/EIPS/eip-4527),
which is marked stagnant. Confirm the UR type and supported signing modes on
the specific device and firmware before using it with funds.
