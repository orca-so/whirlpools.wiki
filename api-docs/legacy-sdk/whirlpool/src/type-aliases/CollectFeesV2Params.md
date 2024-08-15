[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectFeesV2Params

# Type Alias: CollectFeesV2Params

> **CollectFeesV2Params**: `object`

Parameters to collect fees from a position.

## Type declaration

### position

> **position**: `PublicKey`

### positionAuthority

> **positionAuthority**: `PublicKey`

### positionTokenAccount

> **positionTokenAccount**: `PublicKey`

### tokenMintA

> **tokenMintA**: `PublicKey`

### tokenMintB

> **tokenMintB**: `PublicKey`

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `PublicKey`

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `PublicKey`

### tokenProgramA

> **tokenProgramA**: `PublicKey`

### tokenProgramB

> **tokenProgramB**: `PublicKey`

### tokenTransferHookAccountsA?

> `optional` **tokenTransferHookAccountsA**: `AccountMeta`[]

### tokenTransferHookAccountsB?

> `optional` **tokenTransferHookAccountsB**: `AccountMeta`[]

### tokenVaultA

> **tokenVaultA**: `PublicKey`

### tokenVaultB

> **tokenVaultB**: `PublicKey`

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

PublicKey for the token A mint.

## Param

PublicKey for the token B mint.

## Param

PublicKey for the token A account that will be withdrawed from.

## Param

PublicKey for the token B account that will be withdrawed from.

## Param

PublicKey for the tokenA vault for this whirlpool.

## Param

PublicKey for the tokenB vault for this whirlpool.

## Param

Optional array of token transfer hook accounts for token A.

## Param

Optional array of token transfer hook accounts for token B.

## Param

PublicKey for the token program for token A.

## Param

PublicKey for the token program for token B.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/collect-fees-ix.ts:31](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/collect-fees-ix.ts#L31)
