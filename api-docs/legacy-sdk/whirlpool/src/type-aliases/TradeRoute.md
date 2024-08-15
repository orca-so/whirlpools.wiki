[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TradeRoute

# Type Alias: TradeRoute

> **TradeRoute**: `object`

A trade route that is ready to execute.
A trade can be broken into multiple sub-trades for potentially better trades.

## Type declaration

### subRoutes

> **subRoutes**: [`SubTradeRoute`](SubTradeRoute.md)[]

### totalAmountIn

> **totalAmountIn**: `BN`

### totalAmountOut

> **totalAmountOut**: `BN`

## Param

The sub-routes that make up the trade route. The sum of all splitPercent should equal 100.

## Param

The total amount of token being traded in for this trade.

## Param

The total amount of token being traded out for this trade.

## Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:55](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L55)
