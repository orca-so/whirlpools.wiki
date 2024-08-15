[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / UpdateFeesAndRewardsParams

# Type Alias: UpdateFeesAndRewardsParams

> **UpdateFeesAndRewardsParams**: `object`

Parameters to update fees and reward values for a position.

## Type declaration

### position

> **position**: `PublicKey`

### tickArrayLower

> **tickArrayLower**: `PublicKey`

### tickArrayUpper

> **tickArrayUpper**: `PublicKey`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool that the position will be opened for.

## Param

PublicKey for the  position will be opened for.

## Param

PublicKey for the tick-array account that hosts the tick at the lower tick index.

## Param

PublicKey for the tick-array account that hosts the tick at the upper tick index.

## Defined in

[legacy-sdk/whirlpool/src/instructions/update-fees-and-rewards-ix.ts:16](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/update-fees-and-rewards-ix.ts#L16)
