[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetDefaultProtocolFeeRateParams

# Type Alias: SetDefaultProtocolFeeRateParams

> **SetDefaultProtocolFeeRateParams**: `object`

Parameters to set the default fee rate for a FeeTier.

## Type declaration

### defaultProtocolFeeRate

> **defaultProtocolFeeRate**: `number`

### feeAuthority

> **feeAuthority**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

The public key for the WhirlpoolsConfig this pool is initialized in

## Param

Authority authorized in the WhirlpoolsConfig to set default fee rates.

## Param

The new default protocol fee rate for this config. Stored as a basis point of the total fees collected by feeRate.

## Defined in

[legacy-sdk/whirlpool/src/instructions/set-default-protocol-fee-rate-ix.ts:14](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/set-default-protocol-fee-rate-ix.ts#L14)
