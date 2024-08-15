[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / DecreaseLiquidityParams

# Type Alias: DecreaseLiquidityParams

> **DecreaseLiquidityParams**: `object` & [`DecreaseLiquidityInput`](DecreaseLiquidityInput.md)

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

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `PublicKey`

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `PublicKey`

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

PublicKey for the token A account that will be withdrawed from.

## Param

PublicKey for the token B account that will be withdrawed from.

## Param

PublicKey for the tokenA vault for this whirlpool.

## Param

PublicKey for the tokenB vault for this whirlpool.

## Param

PublicKey for the tick-array account that hosts the tick at the lower tick index.

## Param

PublicKey for the tick-array account that hosts the tick at the upper tick index.

## Param

authority that owns the token corresponding to this desired position.

## Defined in

[legacy-sdk/whirlpool/src/instructions/decrease-liquidity-ix.ts:25](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/decrease-liquidity-ix.ts#L25)
