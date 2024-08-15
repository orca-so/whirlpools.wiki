[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / IncreaseLiquidityV2Params

# Type Alias: IncreaseLiquidityV2Params

> **IncreaseLiquidityV2Params**: `object` & [`IncreaseLiquidityInput`](IncreaseLiquidityInput.md)

Parameters to increase liquidity for a position.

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

The total amount of Liquidity the user is willing to deposit.

## Param

The maximum amount of token A to add to the position.

## Param

The maximum amount of token B to add to the position.

## Param

PublicKey for the whirlpool that the position will be opened for.

## Param

PublicKey for the  position will be opened for.

## Param

PublicKey for the position token's associated token address.

## Param

authority that owns the token corresponding to this desired position.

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

PublicKey for the tick-array account that hosts the tick at the lower tick index.

## Param

PublicKey for the tick-array account that hosts the tick at the upper tick index.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/increase-liquidity-ix.ts:33](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/increase-liquidity-ix.ts#L33)
