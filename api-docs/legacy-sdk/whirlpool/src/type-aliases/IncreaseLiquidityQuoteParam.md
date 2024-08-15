[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / IncreaseLiquidityQuoteParam

# Type Alias: IncreaseLiquidityQuoteParam

> **IncreaseLiquidityQuoteParam**: `object`

## Type declaration

### inputTokenAmount

> **inputTokenAmount**: `BN`

### inputTokenMint

> **inputTokenMint**: `PublicKey`

### slippageTolerance

> **slippageTolerance**: `Percentage`

### sqrtPrice

> **sqrtPrice**: `BN`

### tickCurrentIndex

> **tickCurrentIndex**: `number`

### tickLowerIndex

> **tickLowerIndex**: `number`

### tickUpperIndex

> **tickUpperIndex**: `number`

### tokenExtensionCtx

> **tokenExtensionCtx**: [`TokenExtensionContextForPool`](TokenExtensionContextForPool.md)

### tokenMintA

> **tokenMintA**: `PublicKey`

### tokenMintB

> **tokenMintB**: `PublicKey`

## Param

The amount of input tokens to deposit.

## Param

The mint of the input token the user would like to deposit.

## Param

The mint of tokenA in the Whirlpool the user is depositing into.

## Param

The mint of tokenB in the Whirlpool the user is depositing into.

## Param

The Whirlpool's current tickIndex

## Param

The Whirlpool's current sqrtPrice

## Param

The lower index of the position that we are withdrawing from.

## Param

The upper index of the position that we are withdrawing from.

## Param

The maximum slippage allowed when calculating the minimum tokens received.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts:37](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts#L37)
