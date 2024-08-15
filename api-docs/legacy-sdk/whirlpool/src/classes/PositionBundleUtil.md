[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PositionBundleUtil

# Class: PositionBundleUtil

A collection of utility functions when interacting with a PositionBundle.

## Constructors

### new PositionBundleUtil()

> **new PositionBundleUtil**(): [`PositionBundleUtil`](PositionBundleUtil.md)

#### Returns

[`PositionBundleUtil`](PositionBundleUtil.md)

## Methods

### checkBundleIndexInBounds()

> `static` **checkBundleIndexInBounds**(`bundleIndex`): `boolean`

Check if the bundle index is in the correct range.

#### Parameters

• **bundleIndex**: `number`

The bundle index to be checked

#### Returns

`boolean`

true if bundle index is in the correct range

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:16](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L16)

***

### convertBitmapToArray()

> `static` **convertBitmapToArray**(`positionBundle`): `boolean`[]

Convert position bitmap to the array of boolean which represent if Bundled Position is open.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle whose bitmap will be converted

#### Returns

`boolean`[]

The array of boolean representing if Bundled Position is open

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:137](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L137)

***

### findUnoccupiedBundleIndex()

> `static` **findUnoccupiedBundleIndex**(`positionBundle`): `null` \| `number`

Get the first unoccupied bundle index in the position bundle.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

#### Returns

`null` \| `number`

The first unoccupied bundle index, null if the position bundle is full

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:123](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L123)

***

### getOccupiedBundleIndexes()

> `static` **getOccupiedBundleIndexes**(`positionBundle`): `number`[]

Get all bundle indexes where the corresponding Bundled Position is open.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

#### Returns

`number`[]

The array of bundle index where the corresponding Bundled Position is open

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:83](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L83)

***

### getUnoccupiedBundleIndexes()

> `static` **getUnoccupiedBundleIndexes**(`positionBundle`): `number`[]

Get all bundle indexes where the corresponding Bundled Position is not open.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

#### Returns

`number`[]

The array of bundle index where the corresponding Bundled Position is not open

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:103](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L103)

***

### isEmpty()

> `static` **isEmpty**(`positionBundle`): `boolean`

Check if all bundle index is unoccupied.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

#### Returns

`boolean`

true if all bundle index is unoccupied

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:71](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L71)

***

### isFull()

> `static` **isFull**(`positionBundle`): `boolean`

Check if all bundle index is occupied.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

#### Returns

`boolean`

true if all bundle index is occupied

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:59](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L59)

***

### isOccupied()

> `static` **isOccupied**(`positionBundle`, `bundleIndex`): `boolean`

Check if the Bundled Position corresponding to the bundle index has been opened.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

• **bundleIndex**: `number`

The bundle index to be checked

#### Returns

`boolean`

true if Bundled Position has been opened

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:27](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L27)

***

### isUnoccupied()

> `static` **isUnoccupied**(`positionBundle`, `bundleIndex`): `boolean`

Check if the Bundled Position corresponding to the bundle index has not been opened.

#### Parameters

• **positionBundle**: [`PositionBundleData`](../type-aliases/PositionBundleData.md)

The position bundle to be checked

• **bundleIndex**: `number`

The bundle index to be checked

#### Returns

`boolean`

true if Bundled Position has not been opened

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts:46](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/position-bundle-util.ts#L46)
