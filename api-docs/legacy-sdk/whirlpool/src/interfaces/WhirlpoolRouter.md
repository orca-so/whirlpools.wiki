[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolRouter

# Interface: ~~WhirlpoolRouter~~

Convienience class to find routes through a set of Whirlpools and execute a swap across them.
The router only supports up to 2-hop trades between pools and does not support arbitrage trades
between the same token.

## Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

## Methods

### ~~findAllRoutes()~~

> **findAllRoutes**(`trade`, `opts`?, `fetchOpts`?): `Promise`\<[`TradeRoute`](../type-aliases/TradeRoute.md)[]\>

Finds all possible routes for a trade, ordered by the best other token amount you would get from a trade.
Use [RouterUtils.selectFirstExecutableRoute](../classes/RouterUtils.md#selectfirstexecutableroute) to find the best executable route.

#### Parameters

• **trade**: [`Trade`](../type-aliases/Trade.md)

The trade to find routes for.

• **opts?**: `Partial`\<[`RoutingOptions`](../type-aliases/RoutingOptions.md)\>

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

• **fetchOpts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) to configure the fetching of on-chain data.

#### Returns

`Promise`\<[`TradeRoute`](../type-aliases/TradeRoute.md)[]\>

A list of [TradeRoute](../type-aliases/TradeRoute.md) that can be used to execute a swap, ordered by the best other token amount.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:159](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L159)

***

### ~~findBestRoute()~~

> **findBestRoute**(`trade`, `opts`?, `selectionOpts`?, `fetchOpts`?): `Promise`\<`null` \| [`ExecutableRoute`](../type-aliases/ExecutableRoute.md)\>

Finds all possible routes for a trade and select the best route that is executable
under the current execution environment.

#### Parameters

• **trade**: [`Trade`](../type-aliases/Trade.md)

The trade to find routes for.

• **opts?**: `Partial`\<[`RoutingOptions`](../type-aliases/RoutingOptions.md)\>

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

• **selectionOpts?**: `Partial`\<[`RouteSelectOptions`](../type-aliases/RouteSelectOptions.md)\>

[RouteSelectOptions](../type-aliases/RouteSelectOptions.md) to configure the selection of the best route. Missing options
will be filled with default values from RouterUtils.getDefaultRouteSelectOptions.

• **fetchOpts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) to configure the fetching of on-chain data.

#### Returns

`Promise`\<`null` \| [`ExecutableRoute`](../type-aliases/ExecutableRoute.md)\>

The best [ExecutableRoute](../type-aliases/ExecutableRoute.md) that can be used to execute a swap. If no executable route is found, null is returned.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:184](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L184)

***

### ~~swap()~~

> **swap**(`trade`, `slippage`, `resolvedAtas`): `Promise`\<`TransactionBuilder`\>

Construct a TransactionBuilder to help execute a trade route.

#### Parameters

• **trade**: [`TradeRoute`](../type-aliases/TradeRoute.md)

The trade route to execute.

• **slippage**: `Percentage`

The slippage tolerance for the trade.

• **resolvedAtas**: `null` \| [`AtaAccountInfo`](../type-aliases/AtaAccountInfo.md)[]

The ATA accounts that the executing wallet owns / needed by the execution.
If not provided, the router will attempt to resolve them.

#### Returns

`Promise`\<`TransactionBuilder`\>

A TransactionBuilderthat can be used to execute the trade.
If provvided from [ExecutableRoute](../type-aliases/ExecutableRoute.md), plug the AddressLookupTableAccounts
into builder to lower the transaction size.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:205](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L205)
