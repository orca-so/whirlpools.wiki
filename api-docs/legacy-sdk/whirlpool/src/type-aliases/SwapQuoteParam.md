[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SwapQuoteParam

# Type Alias: SwapQuoteParam

> **SwapQuoteParam**: `object`

## Type declaration

### aToB

> **aToB**: `boolean`

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: `boolean`

### fallbackTickArray?

> `optional` **fallbackTickArray**: `PublicKey`

### otherAmountThreshold

> **otherAmountThreshold**: `BN`

### sqrtPriceLimit

> **sqrtPriceLimit**: `BN`

### tickArrays

> **tickArrays**: [`TickArray`](TickArray.md)[]

### tokenAmount

> **tokenAmount**: `BN`

### tokenExtensionCtx

> **tokenExtensionCtx**: [`TokenExtensionContextForPool`](TokenExtensionContextForPool.md)

### whirlpoolData

> **whirlpoolData**: [`WhirlpoolData`](WhirlpoolData.md)

## Param

The amount of input or output token to swap from (depending on amountSpecifiedIsInput).

## Param

The maximum/minimum of input/output token to swap into (depending on amountSpecifiedIsInput).

## Param

The maximum/minimum price the swap will swap to.

## Param

The direction of the swap. True if swapping from A to B. False if swapping from B to A.

## Param

Specifies the token the parameter `amount`represents. If true, the amount represents
                                the input token of the swap.

## Param

An sequential array of tick-array objects in the direction of the trade to swap on

## Param

TokenExtensions info for the whirlpool

## Param

Optional. A reserve in case prices move in the opposite direction

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts:49](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts#L49)
