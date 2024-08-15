[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / OpenBundledPositionParams

# Type Alias: OpenBundledPositionParams

> **OpenBundledPositionParams**: `object`

Parameters to open a bundled position in a Whirlpool.

## Type declaration

### bundleIndex

> **bundleIndex**: `number`

### bundledPositionPda

> **bundledPositionPda**: `PDA`

### funder

> **funder**: `PublicKey`

### positionBundle

> **positionBundle**: `PublicKey`

### positionBundleAuthority

> **positionBundleAuthority**: `PublicKey`

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `PublicKey`

### tickLowerIndex

> **tickLowerIndex**: `number`

### tickUpperIndex

> **tickUpperIndex**: `number`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool that the bundled position will be opened for.

## Param

PDA for the derived bundled position address.

## Param

PublicKey for the position bundle.

## Param

The associated token address for the position bundle token in the owners wallet.

## Param

authority that owns the token corresponding to this desired bundled position.

## Param

The bundle index that holds the bundled position.

## Param

The tick specifying the lower end of the bundled position range.

## Param

The tick specifying the upper end of the bundled position range.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/open-bundled-position-ix.ts:22](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/open-bundled-position-ix.ts#L22)
