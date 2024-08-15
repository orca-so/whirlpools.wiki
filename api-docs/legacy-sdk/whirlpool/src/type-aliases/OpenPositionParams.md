[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / OpenPositionParams

# Type Alias: OpenPositionParams

> **OpenPositionParams**: `object`

Parameters to open a position in a Whirlpool.

## Type declaration

### funder

> **funder**: `PublicKey`

### owner

> **owner**: `PublicKey`

### positionMintAddress

> **positionMintAddress**: `PublicKey`

### positionPda

> **positionPda**: `PDA`

### positionTokenAccount

> **positionTokenAccount**: `PublicKey`

### tickLowerIndex

> **tickLowerIndex**: `number`

### tickUpperIndex

> **tickUpperIndex**: `number`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool that the position will be opened for.

## Param

PublicKey for the wallet that will host the minted position token.

## Param

PDA for the derived position address.

## Param

PublicKey for the mint token for the Position token.

## Param

The associated token address for the position token in the owners wallet.

## Param

The tick specifying the lower end of the position range.

## Param

The tick specifying the upper end of the position range.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/open-position-ix.ts:25](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/open-position-ix.ts#L25)
