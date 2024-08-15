[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TradeHop

# Type Alias: TradeHop

> **TradeHop**: `object`

Represents a quote for a single hop in the path of a [SubTradeRoute](SubTradeRoute.md).

## Type declaration

### amountIn

> **amountIn**: `BN`

### amountOut

> **amountOut**: `BN`

### inputMint

> **inputMint**: `Address`

### mintA

> **mintA**: `Address`

### mintB

> **mintB**: `Address`

### outputMint

> **outputMint**: `Address`

### quote

> **quote**: [`SwapQuote`](SwapQuote.md)

### snapshot

> **snapshot**: [`TradeHopSnapshot`](TradeHopSnapshot.md)

### vaultA

> **vaultA**: `Address`

### vaultB

> **vaultB**: `Address`

### whirlpool

> **whirlpool**: `Address`

## Param

The amount of token being traded in for this hop.

## Param

The amount of token being traded out for this hop.

## Param

The address of the whirlpool that this hop is trading through.

## Param

The address of the input token mint.

## Param

The address of the output token mint.

## Param

The address of the first mint in the pool.

## Param

The address of the second mint in the pool.

## Param

The address of the first vault in the pool.

## Param

The address of the second vault in the pool.

## Param

The [SwapQuote](SwapQuote.md) for this hop.

## Param

A snapshot of the whirlpool condition when this hop was made

## Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:95](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L95)
