[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetRewardAuthorityBySuperAuthorityParams

# Type Alias: SetRewardAuthorityBySuperAuthorityParams

> **SetRewardAuthorityBySuperAuthorityParams**: `object`

Parameters to update the reward authority at a particular rewardIndex on a Whirlpool.

## Type declaration

### newRewardAuthority

> **newRewardAuthority**: `PublicKey`

### rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `PublicKey`

### rewardIndex

> **rewardIndex**: `number`

### whirlpool

> **whirlpool**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

PublicKey for the whirlpool to update. This whirlpool has to be part of the provided WhirlpoolsConfig space.

## Param

The public key for the WhirlpoolsConfig this pool is initialized in

## Param

The reward index that we'd like to update. (0 <= index <= NUM_REWARDS).

## Param

The current rewardEmissionsSuperAuthority in the WhirlpoolsConfig

## Param

The new rewardAuthority in the Whirlpool at the rewardIndex

## Defined in

[legacy-sdk/whirlpool/src/instructions/set-reward-authority-by-super-authority-ix.ts:16](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/set-reward-authority-by-super-authority-ix.ts#L16)
