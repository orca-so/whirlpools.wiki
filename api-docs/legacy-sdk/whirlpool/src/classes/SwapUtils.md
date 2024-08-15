[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SwapUtils

# Class: SwapUtils

## Other

### new SwapUtils()

> **new SwapUtils**(): [`SwapUtils`](SwapUtils.md)

#### Returns

[`SwapUtils`](SwapUtils.md)

***

### calculateSwapAmountsFromQuote()

> `static` **calculateSwapAmountsFromQuote**(`amount`, `estAmountIn`, `estAmountOut`, `slippageTolerance`, `amountSpecifiedIsInput`): `Pick`\<[`SwapInput`](../type-aliases/SwapInput.md), `"amount"` \| `"otherAmountThreshold"`\>

Calculate the SwapInput parameters `amount` & `otherAmountThreshold` based on the amountIn & amountOut estimates from a quote.

#### Parameters

• **amount**: `BN`

The amount of tokens the user wanted to swap from.

• **estAmountIn**: `BN`

The estimated amount of input tokens expected in a `SwapQuote`

• **estAmountOut**: `BN`

The estimated amount of output tokens expected from a `SwapQuote`

• **slippageTolerance**: `Percentage`

The amount of slippage to adjust for.

• **amountSpecifiedIsInput**: `boolean`

Specifies the token the parameter `amount`represents in the swap quote. If true, the amount represents
                                the input token of the swap.

#### Returns

`Pick`\<[`SwapInput`](../type-aliases/SwapInput.md), `"amount"` \| `"otherAmountThreshold"`\>

A Partial `SwapInput` object containing the slippage adjusted 'amount' & 'otherAmountThreshold' parameters.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:264](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L264)

***

### getBatchTickArrays()

> `static` **getBatchTickArrays**(`programId`, `fetcher`, `tickArrayRequests`, `opts`?): `Promise`\<[`TickArray`](../type-aliases/TickArray.md)[][]\>

Fetch a batch of tick-arrays for a set of TA requests.

#### Parameters

• **programId**: `PublicKey`

The Whirlpool programId which the Whirlpool lives on.

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **tickArrayRequests**: [`TickArrayRequest`](../interfaces/TickArrayRequest.md)[]

An array of [TickArrayRequest](../interfaces/TickArrayRequest.md) of tick-arrays to request for.

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`TickArray`](../type-aliases/TickArray.md)[][]\>

A array of request indicies mapped to an array of resulting PublicKeys.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:189](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L189)

***

### getDefaultOtherAmountThreshold()

> `static` **getDefaultOtherAmountThreshold**(`amountSpecifiedIsInput`): `BN`

Get the default values for the otherAmountThreshold parameter in a swap.

#### Parameters

• **amountSpecifiedIsInput**: `boolean`

The direction of a swap

#### Returns

`BN`

The default values for the otherAmountThreshold parameter in a swap.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:59](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L59)

***

### getDefaultSqrtPriceLimit()

> `static` **getDefaultSqrtPriceLimit**(`aToB`): `BN`

Get the default values for the sqrtPriceLimit parameter in a swap.

#### Parameters

• **aToB**: `boolean`

The direction of a swap

#### Returns

`BN`

The default values for the sqrtPriceLimit parameter in a swap.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:50](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L50)

***

### getSwapDirection()

> `static` **getSwapDirection**(`pool`, `swapTokenMint`, `swapTokenIsInput`): `undefined` \| [`SwapDirection`](../enumerations/SwapDirection.md)

Given the intended token mint to swap, return the swap direction of a swap for a Whirlpool

#### Parameters

• **pool**: [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

The Whirlpool to evaluate the mint against

• **swapTokenMint**: `PublicKey`

The token mint PublicKey the user bases their swap against

• **swapTokenIsInput**: `boolean`

Whether the swap token is the input token. (similar to amountSpecifiedIsInput from swap Ix)

#### Returns

`undefined` \| [`SwapDirection`](../enumerations/SwapDirection.md)

The direction of the swap given the swapTokenMint. undefined if the token mint is not part of the trade pair of the pool.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:72](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L72)

***

### getSwapParamsFromQuote()

> `static` **getSwapParamsFromQuote**(`quote`, `ctx`, `whirlpool`, `inputTokenAssociatedAddress`, `outputTokenAssociatedAddress`, `wallet`): [`SwapParams`](../type-aliases/SwapParams.md)

Convert a quote object and WhirlpoolClient's [Whirlpool](../interfaces/Whirlpool.md) object into a [SwapParams](../type-aliases/SwapParams.md) type
to be plugged into [WhirlpoolIx.swapIx](WhirlpoolIx.md#swapix).

#### Parameters

• **quote**: [`SwapInput`](../type-aliases/SwapInput.md)

A [SwapQuote](../type-aliases/SwapQuote.md) type generated from [swapQuoteWithParams](../functions/swapQuoteWithParams.md)

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

[WhirlpoolContext](WhirlpoolContext.md)

• **whirlpool**: [`Whirlpool`](../interfaces/Whirlpool.md)

A [Whirlpool](../interfaces/Whirlpool.md) object from WhirlpoolClient

• **inputTokenAssociatedAddress**: `Address`

The public key for the ATA of the input token in the swap

• **outputTokenAssociatedAddress**: `Address`

The public key for the ATA of the input token in the swap

• **wallet**: `PublicKey`

The token authority for this swap

#### Returns

[`SwapParams`](../type-aliases/SwapParams.md)

A converted [SwapParams](../type-aliases/SwapParams.md) generated from the input

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:304](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L304)

***

### getSwapParamsFromQuoteKeys()

> `static` **getSwapParamsFromQuoteKeys**(`quote`, `ctx`, `whirlpool`, `tokenVaultA`, `tokenVaultB`, `inputTokenAssociatedAddress`, `outputTokenAssociatedAddress`, `wallet`): [`SwapParams`](../type-aliases/SwapParams.md)

#### Parameters

• **quote**: [`SwapInput`](../type-aliases/SwapInput.md)

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

• **whirlpool**: `PublicKey`

• **tokenVaultA**: `PublicKey`

• **tokenVaultB**: `PublicKey`

• **inputTokenAssociatedAddress**: `Address`

• **outputTokenAssociatedAddress**: `Address`

• **wallet**: `PublicKey`

#### Returns

[`SwapParams`](../type-aliases/SwapParams.md)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:325](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L325)

***

### interpolateUninitializedTickArrays()

> `static` **interpolateUninitializedTickArrays**(`whirlpoolAddress`, `tickArrays`): [`TickArray`](../type-aliases/TickArray.md)[]

Given a set of tickArrays, interpolate the tickArrays with zeroed tick data if they are not initialized.

#### Parameters

• **whirlpoolAddress**: `PublicKey`

PublicKey of the whirlpool to swap on.

• **tickArrays**: [`TickArray`](../type-aliases/TickArray.md)[]

Fetched tickArrays to interpolate.

#### Returns

[`TickArray`](../type-aliases/TickArray.md)[]

An array of TickArray objects with zeroed tick data if they are not initialized.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:241](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L241)

## Whirlpool Utils

### getFallbackTickArrayPublicKey()

> `static` **getFallbackTickArrayPublicKey**(`tickArrays`, `tickSpacing`, `aToB`, `programId`, `whirlpoolAddress`): `undefined` \| `PublicKey`

Given the tickArrays, return the fallback tickArray account that this swap may traverse across.

#### Parameters

• **tickArrays**: [`TickArray`](../type-aliases/TickArray.md)[]

An array of tickArrays to be used in the swap.

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool.

• **aToB**: `boolean`

The direction of the trade.

• **programId**: `PublicKey`

The Whirlpool programId which the Whirlpool lives on.

• **whirlpoolAddress**: `PublicKey`

PublicKey of the whirlpool to swap on.

#### Returns

`undefined` \| `PublicKey`

A PublicKey for the fallback tickArray account that this swap may traverse across. If the fallback tickArray does not exist, return undefined.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:126](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L126)

***

### getTickArrayPublicKeys()

> `static` **getTickArrayPublicKeys**(`tickCurrentIndex`, `tickSpacing`, `aToB`, `programId`, `whirlpoolAddress`): `PublicKey`[]

Given the current tick-index, returns the dervied PDA and fetched data
for the tick-arrays that this swap may traverse across.

#### Parameters

• **tickCurrentIndex**: `number`

The current tickIndex for the Whirlpool to swap on.

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool.

• **aToB**: `boolean`

The direction of the trade.

• **programId**: `PublicKey`

The Whirlpool programId which the Whirlpool lives on.

• **whirlpoolAddress**: `PublicKey`

PublicKey of the whirlpool to swap on.

#### Returns

`PublicKey`[]

An array of PublicKey[] for the tickArray accounts that this swap may traverse across.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:99](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L99)

***

### getTickArrays()

> `static` **getTickArrays**(`tickCurrentIndex`, `tickSpacing`, `aToB`, `programId`, `whirlpoolAddress`, `fetcher`, `opts`?): `Promise`\<[`TickArray`](../type-aliases/TickArray.md)[]\>

Given the current tick-index, returns TickArray objects that this swap may traverse across.

#### Parameters

• **tickCurrentIndex**: `number`

The current tickIndex for the Whirlpool to swap on.

• **tickSpacing**: `number`

The tickSpacing for the Whirlpool.

• **aToB**: `boolean`

The direction of the trade.

• **programId**: `PublicKey`

The Whirlpool programId which the Whirlpool lives on.

• **whirlpoolAddress**: `PublicKey`

PublicKey of the whirlpool to swap on.

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`TickArray`](../type-aliases/TickArray.md)[]\>

An array of PublicKey[] for the tickArray accounts that this swap may traverse across.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/swap-utils.ts:163](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/swap-utils.ts#L163)
