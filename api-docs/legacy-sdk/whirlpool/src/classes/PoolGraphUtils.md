[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PoolGraphUtils

# Class: PoolGraphUtils

A utility class for working with pool graphs

## Constructors

### new PoolGraphUtils()

> **new PoolGraphUtils**(): [`PoolGraphUtils`](PoolGraphUtils.md)

#### Returns

[`PoolGraphUtils`](PoolGraphUtils.md)

## Properties

### PATH\_ID\_DELIMITER

> `readonly` `static` **PATH\_ID\_DELIMITER**: `"-"` = `"-"`

#### Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts:9](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts#L9)

## Methods

### deconstructPathId()

> `static` **deconstructPathId**(`pathId`): readonly [`string`, `string`]

Deconstruct a path id into the two tokens it represents

#### Parameters

• **pathId**: `string`

The path id to deconstruct

#### Returns

readonly [`string`, `string`]

A tuple of the two tokens in the path id. Returns undefined if the provided pathId is invalid.

#### Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts:28](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts#L28)

***

### getSearchPathId()

> `static` **getSearchPathId**(`tokenA`, `tokenB`): `string`

Get a search path id from two tokens. The id can be used to identify a path between the two tokens in [PathSearchEntries](../type-aliases/PathSearchEntries.md).

#### Parameters

• **tokenA**: `Address`

The first token in the path

• **tokenB**: `Address`

The second token in the path

#### Returns

`string`

A path id that can be used to identify a path between the two tokens in [PathSearchEntries](../type-aliases/PathSearchEntries.md).

#### Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-utils.ts#L17)
