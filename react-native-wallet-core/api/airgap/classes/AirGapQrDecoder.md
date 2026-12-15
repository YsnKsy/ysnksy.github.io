# Class: AirGapQrDecoder

Defined in: airgap/qr.ts:277

Incremental, bounded decoder for BC-UR fountain frames from a camera.

## Constructors

### Constructor

> **new AirGapQrDecoder**(`expectedType`, `options?`): `AirGapQrDecoder`

Defined in: airgap/qr.ts:285

#### Parameters

##### expectedType

[`AirGapUrType`](../type-aliases/AirGapUrType.md)

##### options?

[`AirGapQrDecoderOptions`](../interfaces/AirGapQrDecoderOptions.md) = `{}`

#### Returns

`AirGapQrDecoder`

## Accessors

### isComplete

#### Get Signature

> **get** **isComplete**(): `boolean`

Defined in: airgap/qr.ts:391

##### Returns

`boolean`

***

### isError

#### Get Signature

> **get** **isError**(): `boolean`

Defined in: airgap/qr.ts:395

##### Returns

`boolean`

## Methods

### receivePart()

> **receivePart**(`frame`): [`AirGapQrScanProgress`](../interfaces/AirGapQrScanProgress.md)

Defined in: airgap/qr.ts:331

Add one camera result. Repeated or out-of-order fountain frames are safe.

#### Parameters

##### frame

`string`

#### Returns

[`AirGapQrScanProgress`](../interfaces/AirGapQrScanProgress.md)

***

### result()

> **result**(): [`AirGapUrPayload`](../interfaces/AirGapUrPayload.md)

Defined in: airgap/qr.ts:385

The decoded payload is copied and exposed only after complete decoding.

#### Returns

[`AirGapUrPayload`](../interfaces/AirGapUrPayload.md)
