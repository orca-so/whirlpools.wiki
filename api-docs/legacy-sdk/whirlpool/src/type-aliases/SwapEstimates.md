[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SwapEstimates

# Type Alias: SwapEstimates

> **SwapEstimates**: `object`

A collection of estimated values from quoting a swap.

## Type declaration

### estimatedAmountIn

> **estimatedAmountIn**: `BN`

### estimatedAmountOut

> **estimatedAmountOut**: `BN`

### estimatedEndSqrtPrice

> **estimatedEndSqrtPrice**: `BN`

### estimatedEndTickIndex

> **estimatedEndTickIndex**: `number`

### estimatedFeeAmount

> **estimatedFeeAmount**: `BN`

### transferFee

> **transferFee**: `object`

### transferFee.deductedFromEstimatedAmountOut

> **deductedFromEstimatedAmountOut**: `BN`

### transferFee.deductingFromEstimatedAmountIn

> **deductingFromEstimatedAmountIn**: `BN`

## Param

Approximate number of input token swapped in the swap

## Param

Approximate number of output token swapped in the swap

## Param

Approximate tick-index the Whirlpool will land on after this swap

## Param

Approximate sqrtPrice the Whirlpool will land on after this swap

## Param

Approximate feeAmount (all fees) charged on this swap

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts:78](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/swap-quote.ts#L78)
