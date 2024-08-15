[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / DecreaseLiquidityV2Params

# Type Alias: DecreaseLiquidityV2Params

> **DecreaseLiquidityV2Params**: `object` & [`DecreaseLiquidityInput`](DecreaseLiquidityInput.md)

Parameters to remove liquidity from a position.

## Type declaration

### position

> **position**: `PublicKey`

### positionAuthority

> **positionAuthority**: `PublicKey`

### positionTokenAccount

> **positionTokenAccount**: `PublicKey`

### tickArrayLower

> **tickArrayLower**: `PublicKey`

### tickArrayUpper

> **tickArrayUpper**: `PublicKey`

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

The total amount of Liquidity the user is withdrawing

## Param

The minimum amount of token A to remove from the position.

## Param

The minimum amount of token B to remove from the position.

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

## Param

PublicKey for the tick-array account that hosts the tick at the lower tick index.

## Param

PublicKey for the tick-array account that hosts the tick at the upper tick index.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/decrease-liquidity-ix.ts:36](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/decrease-liquidity-ix.ts#L36)
