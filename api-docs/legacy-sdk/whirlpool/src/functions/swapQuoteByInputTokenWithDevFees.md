[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / swapQuoteByInputTokenWithDevFees

# Function: swapQuoteByInputTokenWithDevFees()

> **swapQuoteByInputTokenWithDevFees**(`whirlpool`, `inputTokenMint`, `tokenAmount`, `slippageTolerance`, `programId`, `fetcher`, `devFeePercentage`, `opts`?): `Promise`\<[`DevFeeSwapQuote`](../type-aliases/DevFeeSwapQuote.md)\>

Get an estimated swap quote using input token amount while collecting dev fees.

## Parameters

• **whirlpool**: [`Whirlpool`](../interfaces/Whirlpool.md)

Whirlpool to perform the swap on

• **inputTokenMint**: `Address`

PublicKey for the input token mint to swap with

• **tokenAmount**: `BN`

The amount of input token to swap from

• **slippageTolerance**: `Percentage`

The amount of slippage to account for in this quote

• **programId**: `Address`

PublicKey for the Whirlpool ProgramId

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **devFeePercentage**: `Percentage`

The percentage amount to send to developer wallet prior to the swap. Percentage num/dem values has to match token decimal.

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

## Returns

`Promise`\<[`DevFeeSwapQuote`](../type-aliases/DevFeeSwapQuote.md)\>

a SwapQuote object with slippage adjusted SwapInput parameters & estimates on token amounts, fee & end whirlpool states.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/dev-fee-swap-quote.ts:48](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/dev-fee-swap-quote.ts#L48)
