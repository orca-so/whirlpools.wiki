[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / RouterUtils

# Class: ~~RouterUtils~~

A selection of utility functions for the [WhirlpoolRouter](../interfaces/WhirlpoolRouter.md).

## Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

## Constructors

### new RouterUtils()

> **new RouterUtils**(): [`RouterUtils`](RouterUtils.md)

#### Returns

[`RouterUtils`](RouterUtils.md)

## Methods

### ~~getDefaultRouteOptions()~~

> `static` **getDefaultRouteOptions**(): [`RoutingOptions`](../type-aliases/RoutingOptions.md)

Get the default options for generating trade routes.

#### Returns

[`RoutingOptions`](../type-aliases/RoutingOptions.md)

Default options for generating trade routes.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:249](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L249)

***

### ~~getDefaultSelectOptions()~~

> `static` **getDefaultSelectOptions**(): [`RouteSelectOptions`](../type-aliases/RouteSelectOptions.md)

Get the default options for selecting a route from a list of generated routes.

#### Returns

[`RouteSelectOptions`](../type-aliases/RouteSelectOptions.md)

Default options for selecting a a route from a list of generated routes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:262](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L262)

***

### ~~getPriceImpactForRoute()~~

> `static` **getPriceImpactForRoute**(`trade`, `route`): `Decimal`

Calculate the price impact for a route.

#### Parameters

• **trade**: [`Trade`](../type-aliases/Trade.md)

The trade the user used to derive the route.

• **route**: [`TradeRoute`](../type-aliases/TradeRoute.md)

The route to calculate the price impact for.

#### Returns

`Decimal`

A Decimal object representing the percentage value of the price impact (ex. 3.01%)

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:170](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L170)

***

### ~~getTouchedTickArraysFromRoute()~~

> `static` **getTouchedTickArraysFromRoute**(`route`): `PublicKey`[]

Get the tick arrays addresses that are touched by a route.

#### Parameters

• **route**: [`TradeRoute`](../type-aliases/TradeRoute.md)

The route to get the tick arrays from.

#### Returns

`PublicKey`[]

The tick arrays addresses that are touched by the route.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:230](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L230)

***

### ~~selectFirstExecutableRoute()~~

> `static` **selectFirstExecutableRoute**(`ctx`, `orderedRoutes`, `opts`): `Promise`\<`null` \| [`ExecutableRoute`](../type-aliases/ExecutableRoute.md)\>

Selects the best executable route from a list of routes using the current execution environment.
The wallet support type, available ATA accounts, existance of lookup tables all effect the transaction size
and eligibility of a route.

#### Parameters

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

The [WhirlpoolContext](WhirlpoolContext.md) that represents the current execution environment

• **orderedRoutes**: [`TradeRoute`](../type-aliases/TradeRoute.md)[]

A list of routes to select from, ordered by the best routes (trade amount wise) first.

• **opts**: [`RouteSelectOptions`](../type-aliases/RouteSelectOptions.md)

[RouteSelectOptions](../type-aliases/RouteSelectOptions.md) to configure the selection of the best route.

#### Returns

`Promise`\<`null` \| [`ExecutableRoute`](../type-aliases/ExecutableRoute.md)\>

The best [ExecutableRoute](../type-aliases/ExecutableRoute.md) that can be used to execute a swap. If no executable route is found, null is returned.

#### Deprecated

WhirlpoolRouter will be removed in the future release. Please use endpoint which provides qoutes.

#### Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:71](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L71)
