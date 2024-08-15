[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PoolGraph

# Type Alias: PoolGraph

> **PoolGraph**: `object`

A type representing an undirected graph of pools that can be used to find paths between two tokens.
In this graph, nodes are token mints, and edges are pools

## Type declaration

### getPath()

> **getPath**: (`startMint`, `endMint`, `options`?) => [`Path`](Path.md)[]

#### Parameters

• **startMint**: `Address`

The token the path starts from

• **endMint**: `Address`

The token the path ends in

• **options?**: [`PathSearchOptions`](PathSearchOptions.md)

Options for finding a path

#### Returns

[`Path`](Path.md)[]

A list of path between the two tokens. If no path are found, it will be an empty array.

### getAllPaths()

Get a list of all paths for this pool graph.

#### Parameters

• **options?**: [`PathSearchOptions`](PathSearchOptions.md)

Options for finding a path

#### Returns

[`PathSearchEntries`](PathSearchEntries.md)

An array of all permutations of token-pairs to the paths for each pair.

### getPathsForPairs()

Get a map of paths from a list of token pairs for this pool graph.

Notes:
- Only support paths with up to 2 edges
- Paths searching between two identical token mints are not supported.

#### Parameters

• **searchTokenPairs**: [`Address`, `Address`][]

A list of token pairs to find paths for. The first token in the pair is the start token, and the second token is the end token.

• **options?**: [`PathSearchOptions`](PathSearchOptions.md)

Options for finding a path

#### Returns

[`PathSearchEntries`](PathSearchEntries.md)

An array of search result entires in the same order as the searchTokenPairs.

## Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph.ts:62](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph.ts#L62)
