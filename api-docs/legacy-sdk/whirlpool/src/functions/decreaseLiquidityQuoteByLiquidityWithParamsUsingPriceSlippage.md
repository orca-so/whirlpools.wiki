[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / decreaseLiquidityQuoteByLiquidityWithParamsUsingPriceSlippage

# Function: decreaseLiquidityQuoteByLiquidityWithParamsUsingPriceSlippage()

> **decreaseLiquidityQuoteByLiquidityWithParamsUsingPriceSlippage**(`params`): [`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

Get an estimated quote on the minimum tokens receivable based on the desired withdraw liquidity value.
This version calculates slippage based on price percentage movement, rather than setting the percentage threshold based on token estimates.

## Parameters

• **params**: [`DecreaseLiquidityQuoteParam`](../type-aliases/DecreaseLiquidityQuoteParam.md)

DecreaseLiquidityQuoteParam

## Returns

[`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

A DecreaseLiquidityQuote object detailing the tokenMin & liquidity values to use when calling decrease-liquidity-ix.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts:179](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts#L179)
