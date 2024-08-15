[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitConfigParams

# Type Alias: InitConfigParams

> **InitConfigParams**: `object`

Parameters to initialize a WhirlpoolsConfig account.

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `PublicKey`

### defaultProtocolFeeRate

> **defaultProtocolFeeRate**: `number`

### feeAuthority

> **feeAuthority**: `PublicKey`

### funder

> **funder**: `PublicKey`

### rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `PublicKey`

### whirlpoolsConfigKeypair

> **whirlpoolsConfigKeypair**: `Keypair`

## Param

Generated keypair for the WhirlpoolsConfig.

## Param

Authority authorized to initialize fee-tiers and set customs fees.

## Param

Authority authorized to collect protocol fees.

## Param

Authority authorized to set reward authorities in pools.

## Param

The default protocol fee rate. Stored as a basis point of the total fees collected by feeRate.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/initialize-config-ix.ts:19](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/initialize-config-ix.ts#L19)
