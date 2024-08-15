[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetRewardAuthorityParams

# Type Alias: SetRewardAuthorityParams

> **SetRewardAuthorityParams**: `object`

Parameters to update the reward authority at a particular rewardIndex on a Whirlpool.

## Type declaration

### newRewardAuthority

> **newRewardAuthority**: `PublicKey`

### rewardAuthority

> **rewardAuthority**: `PublicKey`

### rewardIndex

> **rewardIndex**: `number`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool to update.

## Param

The reward index that we'd like to update. (0 <= index <= NUM_REWARDS).

## Param

The current rewardAuthority in the Whirlpool at the rewardIndex

## Param

The new rewardAuthority in the Whirlpool at the rewardIndex

## Defined in

[legacy-sdk/whirlpool/src/instructions/set-reward-authority-ix.ts:15](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/set-reward-authority-ix.ts#L15)
