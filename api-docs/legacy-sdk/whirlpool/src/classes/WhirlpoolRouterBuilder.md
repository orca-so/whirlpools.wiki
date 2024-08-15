[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolRouterBuilder

# Class: ~~WhirlpoolRouterBuilder~~

Builder to build instances of the [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md)

## Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

## Constructors

### new WhirlpoolRouterBuilder()

> **new WhirlpoolRouterBuilder**(): [`WhirlpoolRouterBuilder`](WhirlpoolRouterBuilder.md)

#### Returns

[`WhirlpoolRouterBuilder`](WhirlpoolRouterBuilder.md)

## Methods

### ~~buildWithPoolGraph()~~

> `static` **buildWithPoolGraph**(`ctx`, `graph`): [`WhirlpoolRouter`](../interfaces/WhirlpoolRouter.md)

Builds a [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md) with a prebuilt [PoolGraph](../type-aliases/PoolGraph.md)

#### Parameters

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

A [WhirlpoolContext](WhirlpoolContext.md) for the current execution environment

• **graph**: [`PoolGraph`](../type-aliases/PoolGraph.md)

A [PoolGraph](../type-aliases/PoolGraph.md) that represents the connections between all pools.

#### Returns

[`WhirlpoolRouter`](../interfaces/WhirlpoolRouter.md)

A [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md) that can be used to find routes and execute swaps

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-builder.ts:24](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-builder.ts#L24)

***

### ~~buildWithPools()~~

> `static` **buildWithPools**(`ctx`, `pools`): `Promise`\<[`WhirlpoolRouter`](../interfaces/WhirlpoolRouter.md)\>

Fetch and builds a [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md) with a list of pool addresses.

#### Parameters

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

A [WhirlpoolContext](WhirlpoolContext.md) for the current execution environment

• **pools**: `Address`[]

A list of Addresses that the router will find routes through.

#### Returns

`Promise`\<[`WhirlpoolRouter`](../interfaces/WhirlpoolRouter.md)\>

A [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md) that can be used to find routes and execute swaps

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-builder.ts:39](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-builder.ts#L39)
