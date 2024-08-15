[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetFeeRateParams

# Type Alias: SetFeeRateParams

> **SetFeeRateParams**: `object`

Parameters to set fee rate for a Whirlpool.

## Type declaration

### feeAuthority

> **feeAuthority**: `PublicKey`

### feeRate

> **feeRate**: `number`

### whirlpool

> **whirlpool**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

PublicKey for the whirlpool to update. This whirlpool has to be part of the provided WhirlpoolsConfig space.

## Param

The public key for the WhirlpoolsConfig this pool is initialized in

## Param

Authority authorized in the WhirlpoolsConfig to set default fee rates.

## Param

The new fee rate for this fee-tier. Stored as a hundredths of a basis point.

## Defined in

[legacy-sdk/whirlpool/src/instructions/set-fee-rate-ix.ts:15](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/set-fee-rate-ix.ts#L15)
