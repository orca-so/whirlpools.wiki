[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / decreaseLiquidityQuoteByLiquidityWithParams

# Function: decreaseLiquidityQuoteByLiquidityWithParams()

> **decreaseLiquidityQuoteByLiquidityWithParams**(`params`): [`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

Get an estimated quote on the minimum tokens receivable based on the desired withdraw liquidity value.

## Parameters

• **params**: [`DecreaseLiquidityQuoteParam`](../type-aliases/DecreaseLiquidityQuoteParam.md)

## Returns

[`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

An DecreaseLiquidityInput object detailing the tokenMin & liquidity values to use when calling decrease-liquidity-ix.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts:95](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts#L95)
