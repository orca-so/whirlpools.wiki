[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / DevFeeSwapQuote

# Type Alias: DevFeeSwapQuote

> **DevFeeSwapQuote**: [`NormalSwapQuote`](NormalSwapQuote.md) & `object`

A collection of estimated values from quoting a swap that collects a developer-fee.

## Type declaration

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: `true`

### devFeeAmount

> **devFeeAmount**: `BN`

### estimatedSwapFeeAmount

> **estimatedSwapFeeAmount**: `BN`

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

## Param

Approximate feeAmount (LP + protocol fees) charged on this swap

## Param

FeeAmount (developer fees) charged on this swap

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/dev-fee-swap-quote.ts:24](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/dev-fee-swap-quote.ts#L24)
