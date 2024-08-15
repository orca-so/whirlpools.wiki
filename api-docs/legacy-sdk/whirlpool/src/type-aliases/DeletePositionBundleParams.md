[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / DeletePositionBundleParams

# Type Alias: DeletePositionBundleParams

> **DeletePositionBundleParams**: `object`

Parameters to delete a PositionBundle account.

## Type declaration

### owner

> **owner**: `PublicKey`

### positionBundle

> **positionBundle**: `PublicKey`

### positionBundleMint

> **positionBundleMint**: `PublicKey`

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `PublicKey`

### receiver

> **receiver**: `PublicKey`

## Param

PublicKey for the wallet that owns the position bundle token.

## Param

PublicKey for the position bundle.

## Param

PublicKey for the mint for the position bundle token.

## Param

The associated token address for the position bundle token in the owners wallet.

## Param

PublicKey for the wallet that will receive the rented lamports.

## Defined in

[legacy-sdk/whirlpool/src/instructions/delete-position-bundle-ix.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/delete-position-bundle-ix.ts#L17)
