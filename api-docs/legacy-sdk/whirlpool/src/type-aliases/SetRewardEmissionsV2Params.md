[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetRewardEmissionsV2Params

# Type Alias: SetRewardEmissionsV2Params

> **SetRewardEmissionsV2Params**: `object`

Parameters to set rewards emissions for a reward in a Whirlpool

## Type declaration

### emissionsPerSecondX64

> **emissionsPerSecondX64**: `BN`

### rewardAuthority

> **rewardAuthority**: `PublicKey`

### rewardIndex

> **rewardIndex**: `number`

### rewardVaultKey

> **rewardVaultKey**: `PublicKey`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool which the reward resides in.

## Param

The reward index that we'd like to initialize. (0 <= index <= NUM_REWARDS).

## Param

PublicKey of the vault for this reward index.

## Param

Assigned authority by the reward_super_authority for the specified reward-index in this Whirlpool

## Param

The new emissions per second to set for this reward.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/set-reward-emissions-ix.ts:16](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/set-reward-emissions-ix.ts#L16)
