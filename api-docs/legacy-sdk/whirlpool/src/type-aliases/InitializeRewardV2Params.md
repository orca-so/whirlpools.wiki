[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitializeRewardV2Params

# Type Alias: InitializeRewardV2Params

> **InitializeRewardV2Params**: `object`

Parameters to initialize a rewards for a Whirlpool

## Type declaration

### funder

> **funder**: `PublicKey`

### rewardAuthority

> **rewardAuthority**: `PublicKey`

### rewardIndex

> **rewardIndex**: `number`

### rewardMint

> **rewardMint**: `PublicKey`

### rewardTokenBadge

> **rewardTokenBadge**: `PublicKey`

### rewardTokenProgram

> **rewardTokenProgram**: `PublicKey`

### rewardVaultKeypair

> **rewardVaultKeypair**: `Keypair`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool config space that the fee-tier will be initialized for.

## Param

The reward index that we'd like to initialize. (0 <= index <= NUM_REWARDS).

## Param

PublicKey for the reward mint that we'd use for the reward index.

## Param

PublicKey for the TokenBadge for this reward mint.

## Param

Keypair of the vault for this reward index.

## Param

Assigned authority by the reward_super_authority for the specified reward-index in this Whirlpool

## Param

The account that would fund the creation of this account

## Param

PublicKey for the token program.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/initialize-reward-ix.ts:22](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/initialize-reward-ix.ts#L22)
