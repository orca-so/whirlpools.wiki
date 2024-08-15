[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitFeeTierParams

# Type Alias: InitFeeTierParams

> **InitFeeTierParams**: `object`

Parameters to initialize a FeeTier account.

## Type declaration

### defaultFeeRate

> **defaultFeeRate**: `number`

### feeAuthority

> **feeAuthority**: `PublicKey`

### feeTierPda

> **feeTierPda**: `PDA`

### funder

> **funder**: `PublicKey`

### tickSpacing

> **tickSpacing**: `number`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

PublicKey for the whirlpool config space that the fee-tier will be initialized for.

## Param

PDA for the fee-tier account that will be initialized

## Param

The tick spacing this fee tier recommends its default fee rate for.

## Param

The default fee rate for this fee-tier. Stored as a hundredths of a basis point.

## Param

Authority authorized to initialize fee-tiers and set customs fees.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/initialize-fee-tier-ix.ts:20](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/initialize-fee-tier-ix.ts#L20)
