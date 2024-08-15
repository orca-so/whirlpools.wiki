[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PathSearchEntries

# Type Alias: PathSearchEntries

> **PathSearchEntries**: readonly [`string`, [`Path`](Path.md)[]][]

Results for a series of graph search queries between two tokens.
The search id for each entry can be obtained from PoolGraphUtils.getSearchRouteId
If a path exist between tokens for that search id, it will be an array of paths.
If paths do not exist, it will be an empty array.

## Defined in

[legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph.ts:21](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/graphs/public/pool-graph.ts#L21)
