[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SwapInput

# Type Alias: SwapInput

> **SwapInput**: `object`

Parameters that describe the nature of a swap on a Whirlpool.

## Type declaration

### aToB

> **aToB**: `boolean`

### amount

> **amount**: `BN`

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: `boolean`

### otherAmountThreshold

> **otherAmountThreshold**: `BN`

### sqrtPriceLimit

> **sqrtPriceLimit**: `BN`

### supplementalTickArrays?

> `optional` **supplementalTickArrays**: `PublicKey`[]

### tickArray0

> **tickArray0**: `PublicKey`

### tickArray1

> **tickArray1**: `PublicKey`

### tickArray2

> **tickArray2**: `PublicKey`

## Param

The direction of the swap. True if swapping from A to B. False if swapping from B to A.

## Param

Specifies the token the parameter `amount`represents. If true, the amount represents
                                the input token of the swap.

## Param

The amount of input or output token to swap from (depending on amountSpecifiedIsInput).

## Param

The maximum/minimum of input/output token to swap into (depending on amountSpecifiedIsInput).

## Param

The maximum/minimum price the swap will swap to.

## Param

PublicKey of the tick-array where the Whirlpool's currentTickIndex resides in

## Param

The next tick-array in the swap direction. If the swap will not reach the next tick-aray, input the same array as tickArray0.

## Param

The next tick-array in the swap direction after tickArray2. If the swap will not reach the next tick-aray, input the same array as tickArray1.

## Param

(V2 only) Optional array of PublicKey for supplemental tick arrays. swap instruction will ignore this parameter.

## Defined in

[legacy-sdk/whirlpool/src/instructions/swap-ix.ts:46](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/swap-ix.ts#L46)
