[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / ClosePositionParams

# Type Alias: ClosePositionParams

> **ClosePositionParams**: `object`

Parameters to close a position in a Whirlpool.

## Type declaration

### position

> **position**: `PublicKey`

### positionAuthority

> **positionAuthority**: `PublicKey`

### positionMint

> **positionMint**: `PublicKey`

### positionTokenAccount

> **positionTokenAccount**: `PublicKey`

### receiver

> **receiver**: `PublicKey`

## Param

PublicKey for the wallet that will receive the rented lamports.

## Param

PublicKey for the position.

## Param

PublicKey for the mint token for the Position token.

## Param

The associated token address for the position token in the owners wallet.

## Param

Authority that owns the position token.

## Defined in

[legacy-sdk/whirlpool/src/instructions/close-position-ix.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/close-position-ix.ts#L17)
