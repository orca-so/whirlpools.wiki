[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TickArrayUtil

# Class: TickArrayUtil

A collection of utility functions when interacting with a TickArray.

## Constructors

### new TickArrayUtil()

> **new TickArrayUtil**(): [`TickArrayUtil`](TickArrayUtil.md)

#### Returns

[`TickArrayUtil`](TickArrayUtil.md)

## Methods

### getTickArrayPDAs()

> `static` **getTickArrayPDAs**(`tick`, `tickSpacing`, `numOfTickArrays`, `programId`, `whirlpoolAddress`, `aToB`): `PDA`[]

Return a sequence of tick array pdas based on the sequence start index.

#### Parameters

• **tick**: `number`

A tick in the first tick-array of your sequence

• **tickSpacing**: `number`

Tick spacing for the whirlpool

• **numOfTickArrays**: `number`

The number of TickArray PDAs to generate

• **programId**: `PublicKey`

Program Id of the whirlpool for these tick-arrays

• **whirlpoolAddress**: `PublicKey`

Address for the Whirlpool for these tick-arrays

• **aToB**: `boolean`

#### Returns

`PDA`[]

TickArray PDAs for the sequence`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:275](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L275)

***

### getTickFromArray()

> `static` **getTickFromArray**(`tickArray`, `tickIndex`, `tickSpacing`): [`TickData`](../type-aliases/TickData.md)

Get the tick from tickArray with a global tickIndex.

#### Parameters

• **tickArray**: [`TickArrayData`](../type-aliases/TickArrayData.md)

• **tickIndex**: `number`

• **tickSpacing**: `number`

#### Returns

[`TickData`](../type-aliases/TickData.md)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:248](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L248)

***

### getUninitializedArrays()

> `static` **getUninitializedArrays**(`tickArrays`): `number`[]

Evaluate a list of tick-array data and return the array of indices which the tick-arrays are not initialized.

#### Parameters

• **tickArrays**: readonly (`null` \| [`TickArrayData`](../type-aliases/TickArrayData.md))[]

a list of TickArrayData or null objects from WhirlpoolAccountCacheInterface.getTickArrays

#### Returns

`number`[]

an array of array-index for the input tickArrays that requires initialization.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:360](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L360)

***

### getUninitializedArraysPDAs()

> `static` **getUninitializedArraysPDAs**(`ticks`, `programId`, `whirlpoolAddress`, `tickSpacing`, `fetcher`, `opts`): `Promise`\<`object`[]\>

#### Parameters

• **ticks**: `number`[]

• **programId**: `PublicKey`

• **whirlpoolAddress**: `PublicKey`

• **tickSpacing**: `number`

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **opts**: `SimpleAccountFetchOptions`

#### Returns

`Promise`\<`object`[]\>

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:326](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L326)

***

### getUninitializedArraysString()

> `static` **getUninitializedArraysString**(`tickArrayAddrs`, `fetcher`, `opts`?): `Promise`\<`null` \| `string`\>

Return a string containing all of the uninitialized arrays in the provided addresses.
Useful for creating error messages.

#### Parameters

• **tickArrayAddrs**: `Address`[]

A list of tick-array addresses to verify.

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`null` \| `string`\>

A string of all uninitialized tick array addresses, delimited by ",". Falsy value if all arrays are initialized.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/tick-utils.ts:302](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/tick-utils.ts#L302)
