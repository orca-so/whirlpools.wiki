[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitializePositionBundleParams

# Type Alias: InitializePositionBundleParams

> **InitializePositionBundleParams**: `object`

Parameters to initialize a PositionBundle account.

## Type declaration

### funder

> **funder**: `PublicKey`

### owner

> **owner**: `PublicKey`

### positionBundleMintKeypair

> **positionBundleMintKeypair**: `Keypair`

### positionBundlePda

> **positionBundlePda**: `PDA`

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `PublicKey`

## Param

PublicKey for the wallet that will host the minted position bundle token.

## Param

PDA for the derived position bundle address.

## Param

Keypair for the mint for the position bundle token.

## Param

The associated token address for the position bundle token in the owners wallet.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/initialize-position-bundle-ix.ts:23](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/initialize-position-bundle-ix.ts#L23)
