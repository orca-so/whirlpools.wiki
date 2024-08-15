[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TickUtil

# Class: TickUtil

A collection of utility functions when interacting with Ticks.

## Constructors

### new TickUtil()

> **new TickUtil**(): [`TickUtil`](TickUtil.md)

#### Returns

[`TickUtil`](TickUtil.md)

## Methods

### checkTickInBounds()

> `static` **checkTickInBounds**(`tick`): `boolean`

#### Parameters

• **tick**: `number`

#### Returns

`boolean`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:181](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L181)

***

### findNextInitializedTickIndex()

> `static` **findNextInitializedTickIndex**(`account`, `currentTickIndex`, `tickSpacing`): `null` \| `number`

Get the next initialized tick index within the same tick array.

#### Parameters

• **account**: [`TickArrayData`](../type-aliases/TickArrayData.md)

• **currentTickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

`null` \| `number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:132](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L132)

***

### findPreviousInitializedTickIndex()

> `static` **findPreviousInitializedTickIndex**(`account`, `currentTickIndex`, `tickSpacing`): `null` \| `number`

Get the previous initialized tick index within the same tick array.

#### Parameters

• **account**: [`TickArrayData`](../type-aliases/TickArrayData.md)

• **currentTickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

`null` \| `number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:112](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L112)

***

### getFullRangeTickIndex()

> `static` **getFullRangeTickIndex**(`tickSpacing`): [`number`, `number`]

Get the minimum and maximum tick index that can be initialized.

#### Parameters

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool

#### Returns

[`number`, `number`]

An array of numbers where the first element is the minimum tick index and the second element is the maximum tick index.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:207](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L207)

***

### getInitializableTickIndex()

> `static` **getInitializableTickIndex**(`tickIndex`, `tickSpacing`): `number`

Get the nearest (rounding down) valid tick index from the tickIndex.
A valid tick index is a point on the tick spacing grid line.

#### Parameters

• **tickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:79](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L79)

***

### getNextInitializableTickIndex()

> `static` **getNextInitializableTickIndex**(`tickIndex`, `tickSpacing`): `number`

#### Parameters

• **tickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:86](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L86)

***

### getOffsetIndex()

> `static` **getOffsetIndex**(`tickIndex`, `arrayStartIndex`, `tickSpacing`): `number`

Get the offset index to access a tick at a given tick-index in a tick-array

#### Parameters

• **tickIndex**: `number`

The tick index for the tick that this offset would access

• **arrayStartIndex**: `number`

The starting tick for the array that this tick-index resides in

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool that this tickArray belongs to

#### Returns

`number`

The offset index that can access the desired tick at the given tick-array

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:37](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L37)

***

### getPrevInitializableTickIndex()

> `static` **getPrevInitializableTickIndex**(`tickIndex`, `tickSpacing`): `number`

#### Parameters

• **tickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:95](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L95)

***

### getStartTickIndex()

> `static` **getStartTickIndex**(`tickIndex`, `tickSpacing`, `offset`): `number`

Get the startIndex of the tick array containing tickIndex.

#### Parameters

• **tickIndex**: `number`

• **tickSpacing**: `number`

• **offset**: `number` = `0`

can be used to get neighboring tick array startIndex.

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:53](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L53)

***

### invertTick()

> `static` **invertTick**(`tick`): `number`

Returns the tick for the inverse of the price that this tick represents.
Eg: Consider tick i where Pb/Pa = 1.0001 ^ i
inverse of this, i.e. Pa/Pb = 1 / (1.0001 ^ i) = 1.0001^-i

#### Parameters

• **tick**: `number`

The tick to invert

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:197](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L197)

***

### isFullRange()

> `static` **isFullRange**(`tickSpacing`, `tickLowerIndex`, `tickUpperIndex`): `boolean`

Check if the tick range is the full range of the Whirlpool.

#### Parameters

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool

• **tickLowerIndex**: `number`

The lower tick index of the range

• **tickUpperIndex**: `number`

The upper tick index of the range

#### Returns

`boolean`

true if the range is the full range of the Whirlpool, false otherwise.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:221](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L221)

***

### isFullRangeOnly()

> `static` **isFullRangeOnly**(`tickSpacing`): `boolean`

Check if a whirlpool is a full-range only pool.

#### Parameters

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool

#### Returns

`boolean`

true if the whirlpool is a full-range only pool, false otherwise.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:235](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L235)

***

### isTickInitializable()

> `static` **isTickInitializable**(`tick`, `tickSpacing`): `boolean`

#### Parameters

• **tick**: `number`

• **tickSpacing**: `number`

#### Returns

`boolean`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:185](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L185)
