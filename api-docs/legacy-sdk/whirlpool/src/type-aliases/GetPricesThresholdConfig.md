[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / GetPricesThresholdConfig

# Type Alias: GetPricesThresholdConfig

> **GetPricesThresholdConfig**: `object`

A config object for the [PriceModule](../classes/PriceModule.md) functions to define thresholds for price calculations.
Whirlpools that do not fit the criteria set by the parameters below will be excluded in the price calculation.

## Type declaration

### amountOut

> **amountOut**: `BN`

### priceImpactThreshold

> **priceImpactThreshold**: `number`

## Param

The token amount in terms of the first quote token amount to evaluate a Whirlpool's liquidity against.

## Param

Using amountOut to perform a swap quote on a pool, this value is the maximum price impact
                            that a Whirlpool can have to be included in the price calculation.

## Defined in

[legacy-sdk/whirlpool/src/prices/index.ts:41](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/index.ts#L41)
