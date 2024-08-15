[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CloseBundledPositionParams

# Type Alias: CloseBundledPositionParams

> **CloseBundledPositionParams**: `object`

Parameters to close a bundled position in a Whirlpool.

## Type declaration

### bundleIndex

> **bundleIndex**: `number`

### bundledPosition

> **bundledPosition**: `PublicKey`

### positionBundle

> **positionBundle**: `PublicKey`

### positionBundleAuthority

> **positionBundleAuthority**: `PublicKey`

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `PublicKey`

### receiver

> **receiver**: `PublicKey`

## Param

PublicKey for the bundled position.

## Param

PublicKey for the position bundle.

## Param

The associated token address for the position bundle token in the owners wallet.

## Param

authority that owns the token corresponding to this desired bundled position.

## Param

The bundle index that holds the bundled position.

## Param

PublicKey for the wallet that will receive the rented lamports.

## Defined in

[legacy-sdk/whirlpool/src/instructions/close-bundled-position-ix.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/close-bundled-position-ix.ts#L17)
