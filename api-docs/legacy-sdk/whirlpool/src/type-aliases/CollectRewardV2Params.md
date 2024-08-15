[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectRewardV2Params

# Type Alias: CollectRewardV2Params

> **CollectRewardV2Params**: `object`

Parameters to collect rewards from a reward index in a position.

## Type declaration

### position

> **position**: `PublicKey`

### positionAuthority

> **positionAuthority**: `PublicKey`

### positionTokenAccount

> **positionTokenAccount**: `PublicKey`

### rewardIndex

> **rewardIndex**: `number`

### rewardMint

> **rewardMint**: `PublicKey`

### rewardOwnerAccount

> **rewardOwnerAccount**: `PublicKey`

### rewardTokenProgram

> **rewardTokenProgram**: `PublicKey`

### rewardTransferHookAccounts?

> `optional` **rewardTransferHookAccounts**: `AccountMeta`[]

### rewardVault

> **rewardVault**: `PublicKey`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool that the position will be opened for.

## Param

PublicKey for the  position will be opened for.

## Param

PublicKey for the position token's associated token address.

## Param

authority that owns the token corresponding to this desired position.

## Param

The reward index that we'd like to initialize. (0 <= index <= NUM_REWARDS).

## Param

PublicKey for the reward token mint.

## Param

PublicKey for the reward token account that the reward will deposit into.

## Param

PublicKey of the vault account that reward will be withdrawn from.

## Param

Optional array of token transfer hook accounts for the reward token.

## Param

PublicKey for the token program.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/collect-reward-ix.ts:26](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/collect-reward-ix.ts#L26)
