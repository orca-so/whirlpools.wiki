[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / swapQuoteWithParams

# Function: swapQuoteWithParams()

> **swapQuoteWithParams**(`params`, `slippageTolerance`): [`SwapQuote`](../type-aliases/SwapQuote.md)

Perform a sync swap quote based on the basic swap instruction parameters.

## Parameters

• **params**: [`SwapQuoteParam`](../type-aliases/SwapQuoteParam.md)

SwapQuote parameters

• **slippageTolerance**: `Percentage`

The amount of slippage to account for when generating the final quote.

## Returns

[`SwapQuote`](../type-aliases/SwapQuote.md)

a SwapQuote object with slippage adjusted SwapInput parameters & estimates on token amounts, fee & end whirlpool states.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts:181](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts#L181)
