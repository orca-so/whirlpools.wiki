[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / swapQuoteByOutputToken

# Function: swapQuoteByOutputToken()

> **swapQuoteByOutputToken**(`whirlpool`, `outputTokenMint`, `tokenAmount`, `slippageTolerance`, `programId`, `fetcher`, `opts`?, `useFallbackTickArray`?): `Promise`\<[`SwapQuote`](../type-aliases/SwapQuote.md)\>

Get an estimated swap quote using an output token amount.

Use this quote to get an estimated amount of input token needed to receive
the defined output token amount.

## Parameters

• **whirlpool**: [`Whirlpool`](../interfaces/Whirlpool.md)

Whirlpool to perform the swap on

• **outputTokenMint**: `Address`

PublicKey for the output token mint to swap into

• **tokenAmount**: `BN`

The maximum amount of output token to receive in this swap.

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

[legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts:150](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts#L150)
