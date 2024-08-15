[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / increaseLiquidityQuoteByInputTokenUsingPriceSlippage

# Function: increaseLiquidityQuoteByInputTokenUsingPriceSlippage()

> **increaseLiquidityQuoteByInputTokenUsingPriceSlippage**(`inputTokenMint`, `inputTokenAmount`, `tickLower`, `tickUpper`, `slippageTolerance`, `whirlpool`, `tokenExtensionCtx`): [`IncreaseLiquidityQuote`](../type-aliases/IncreaseLiquidityQuote.md)

Get an estimated quote on the maximum tokens required to deposit based on a specified input token amount.
This new version calculates slippage based on price percentage movement, rather than setting the percentage threshold based on token estimates.

## Parameters

• **inputTokenMint**: `Address`

The mint of the input token the user would like to deposit.

• **inputTokenAmount**: `Decimal`

The amount of input tokens to deposit.

• **tickLower**: `number`

The lower index of the position that we are depositing into.

• **tickUpper**: `number`

The upper index of the position that we are depositing into.

• **slippageTolerance**: `Percentage`

The maximum slippage allowed when calculating the minimum tokens received.

• **whirlpool**: [`Whirlpool`](../interfaces/Whirlpool.md)

A Whirlpool helper class to help interact with the Whirlpool account.

• **tokenExtensionCtx**: [`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)

## Returns

[`IncreaseLiquidityQuote`](../type-aliases/IncreaseLiquidityQuote.md)

An IncreaseLiquidityInput object detailing the required token amounts & liquidity values to use when calling increase-liquidity-ix.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts:81](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/increase-liquidity-quote.ts#L81)
