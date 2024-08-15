[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / increaseLiquidityQuoteByInputTokenWithParams

# Function: increaseLiquidityQuoteByInputTokenWithParams()

> **increaseLiquidityQuoteByInputTokenWithParams**(`param`): [`IncreaseLiquidityQuote`](../type-aliases/IncreaseLiquidityQuote.md)

Get an estimated quote on the maximum tokens required to deposit based on a specified input token amount.

## Parameters

• **param**: [`IncreaseLiquidityQuoteParam`](../type-aliases/IncreaseLiquidityQuoteParam.md)

IncreaseLiquidityQuoteParam

## Returns

[`IncreaseLiquidityQuote`](../type-aliases/IncreaseLiquidityQuote.md)

An IncreaseLiquidityInput object detailing the required token amounts & liquidity values to use when calling increase-liquidity-ix.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts:485](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts#L485)
