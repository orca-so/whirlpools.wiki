[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / decreaseLiquidityQuoteByLiquidity

# Function: decreaseLiquidityQuoteByLiquidity()

> **decreaseLiquidityQuoteByLiquidity**(`liquidity`, `slippageTolerance`, `position`, `whirlpool`, `tokenExtensionCtx`): [`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

Get an estimated quote on the minimum tokens receivable based on the desired withdraw liquidity value.

## Parameters

• **liquidity**: `BN`

The desired liquidity to withdraw from the Whirlpool

• **slippageTolerance**: `Percentage`

The maximum slippage allowed when calculating the minimum tokens received.

• **position**: [`Position`](../interfaces/Position.md)

A Position helper class to help interact with the Position account.

• **whirlpool**: [`Whirlpool`](../interfaces/Whirlpool.md)

A Whirlpool helper class to help interact with the Whirlpool account.

• **tokenExtensionCtx**: [`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)

## Returns

[`DecreaseLiquidityQuote`](../type-aliases/DecreaseLiquidityQuote.md)

An DecreaseLiquidityQuote object detailing the tokenMin & liquidity values to use when calling decrease-liquidity-ix.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts:62](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/decrease-liquidity-quote.ts#L62)
