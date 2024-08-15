[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SubTradeRoute

# Type Alias: SubTradeRoute

> **SubTradeRoute**: `object`

Represents a fragment of a trade that was splitted into multiple trades for more efficient execution.

## Type declaration

### amountIn

> **amountIn**: `BN`

### amountOut

> **amountOut**: `BN`

### hopQuotes

> **hopQuotes**: [`TradeHop`](TradeHop.md)[]

### path

> **path**: [`Path`](Path.md)

### splitPercent

> **splitPercent**: `number`

## Param

The path of pool addresses that make up this sub trade.

## Param

The percent of the trade that this sub trade represents.

## Param

The amount of token being traded in within this sub-route.

## Param

The amount of token being traded out within this sub-routes.

## Param

The quotes for each hop in the path of this trade.

## Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:71](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L71)
