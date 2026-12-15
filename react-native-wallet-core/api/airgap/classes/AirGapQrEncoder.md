# Class: AirGapQrEncoder

Defined in: airgap/qr.ts:419

Encoder facade for animated QR renderers. `nextPart()` may be called forever.

## Constructors

### Constructor

> **new AirGapQrEncoder**(`encoder`): `AirGapQrEncoder`

Defined in: airgap/qr.ts:420

#### Parameters

##### encoder

`UREncoder`

#### Returns

`AirGapQrEncoder`

## Accessors

### fragmentsLength

#### Get Signature

> **get** **fragmentsLength**(): `number`

Defined in: airgap/qr.ts:432

##### Returns

`number`

***

### messageLength

#### Get Signature

> **get** **messageLength**(): `number`

Defined in: airgap/qr.ts:436

##### Returns

`number`

## Methods

### encodeWhole()

> **encodeWhole**(): `string`[]

Defined in: airgap/qr.ts:428

Finite source fragments, useful for saving or copying a QR sequence.

#### Returns

`string`[]

***

### nextPart()

> **nextPart**(): `string`

Defined in: airgap/qr.ts:423

The next QR frame (`ur:…` text) to display; loops over the fragments.

#### Returns

`string`
