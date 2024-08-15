[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / swapQuoteByInputToken

# Function: swapQuoteByInputToken()

> **swapQuoteByInputToken**(`whirlpool`, `inputTokenMint`, `tokenAmount`, `slippageTolerance`, `programId`, `fetcher`, `opts`?, `useFallbackTickArray`?): `Promise`\<[`SwapQuote`](../type-aliases/SwapQuote.md)\>

Get an estimated swap quote using input token amount.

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

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

• **useFallbackTickArray?**: [`UseFallbackTickArray`](../enumerations/UseFallbackTickArray.md) = `UseFallbackTickArray.Never`

An enum to specify when to use fallback tick array in a swap quote.

## Returns

`Promise`\<[`SwapQuote`](../type-aliases/SwapQuote.md)\>

a SwapQuote object with slippage adjusted SwapInput parameters & estimates on token amounts, fee & end whirlpool states.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts:110](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts#L110)
