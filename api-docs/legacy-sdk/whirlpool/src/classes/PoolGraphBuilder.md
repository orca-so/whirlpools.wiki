[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PoolGraphBuilder

# Class: PoolGraphBuilder

A builder class for creating a [PoolGraph](../type-aliases/PoolGraph.md)

Note: we use an adjacency list as a representation of our pool graph,
since we assume that most token pairings don't exist as pools

## Constructors

### new PoolGraphBuilder()

> **new PoolGraphBuilder**(): [`PoolGraphBuilder`](PoolGraphBuilder.md)

#### Returns

[`PoolGraphBuilder`](PoolGraphBuilder.md)

## Methods

### buildPoolGraph()

> `static` **buildPoolGraph**(`poolTokenPairs`): [`PoolGraph`](../type-aliases/PoolGraph.md)

Build a [PoolGraph](../type-aliases/PoolGraph.md) from a list of pools in the format of [PoolTokenPair](../interfaces/PoolTokenPair.md)

#### Parameters

• **poolTokenPairs**: [`PoolTokenPair`](../interfaces/PoolTokenPair.md)[]

a list of [PoolTokenPair](../interfaces/PoolTokenPair.md) to generate this pool graph

#### Returns

[`PoolGraph`](../type-aliases/PoolGraph.md)

A [PoolGraph](../type-aliases/PoolGraph.md) with the provided pools

#### Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-builder.ts:47](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-builder.ts#L47)

***

### buildPoolGraphWithFetch()

> `static` **buildPoolGraphWithFetch**(`pools`, `fetcher`): `Promise`\<[`PoolGraph`](../type-aliases/PoolGraph.md)\>

Fetch data and build a [PoolGraph](../type-aliases/PoolGraph.md) from a list of pools addresses

#### Parameters

• **pools**: `Address`[]

a list of pool addresses to generate this pool graph

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

#### Returns

`Promise`\<[`PoolGraph`](../type-aliases/PoolGraph.md)\>

A [PoolGraph](../type-aliases/PoolGraph.md) with the provided pools

#### Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-builder.ts:21](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph-builder.ts#L21)
