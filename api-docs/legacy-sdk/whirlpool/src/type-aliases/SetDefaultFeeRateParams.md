[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetDefaultFeeRateParams

# Type Alias: SetDefaultFeeRateParams

> **SetDefaultFeeRateParams**: `object`

Parameters to set the default fee rate for a FeeTier.

## Type declaration

### defaultFeeRate

> **defaultFeeRate**: `number`

### feeAuthority

> **feeAuthority**: `PublicKey`

### tickSpacing

> **tickSpacing**: `number`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

The public key for the WhirlpoolsConfig this fee-tier is initialized in

## Param

Authority authorized in the WhirlpoolsConfig to set default fee rates.

## Param

The tick spacing of the fee-tier that we would like to update.

## Param

The new default fee rate for this fee-tier. Stored as a hundredths of a basis point.

## Defined in

[legacy-sdk/whirlpool/src/instructions/set-default-fee-rate-ix.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/set-default-fee-rate-ix.ts#L17)
