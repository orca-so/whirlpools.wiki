[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SwapParams

# Type Alias: SwapParams

> **SwapParams**: [`SwapInput`](SwapInput.md) & `object`

Raw parameters and accounts to swap on a Whirlpool

## Type declaration

### oracle

> **oracle**: `PublicKey`

### tokenAuthority

> **tokenAuthority**: `PublicKey`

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

Parameters in [SwapInput](SwapInput.md)

## Param

PublicKey for the whirlpool that the swap will occur on

## Param

PublicKey for the associated token account for tokenA in the collection wallet

## Param

PublicKey for the associated token account for tokenB in the collection wallet

## Param

PublicKey for the tokenA vault for this whirlpool.

## Param

PublicKey for the tokenB vault for this whirlpool.

## Param

PublicKey for the oracle account for this Whirlpool.

## Param

authority to withdraw tokens from the input token account

## Defined in

[legacy-sdk/whirlpool/src/instructions/swap-ix.ts:21](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/swap-ix.ts#L21)
