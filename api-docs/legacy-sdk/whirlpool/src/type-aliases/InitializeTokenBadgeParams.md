[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitializeTokenBadgeParams

# Type Alias: InitializeTokenBadgeParams

> **InitializeTokenBadgeParams**: `object`

Parameters to initialize a TokenBadge account.

## Type declaration

### funder

> **funder**: `PublicKey`

### tokenBadgeAuthority

> **tokenBadgeAuthority**: `PublicKey`

### tokenBadgePda

> **tokenBadgePda**: `PDA`

### tokenMint

> **tokenMint**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `PublicKey`

## Param

The public key for the WhirlpoolsConfig

## Param

The public key for the WhirlpoolsConfigExtension

## Param

The public key for the tokenBadgeAuthority

## Param

The public key for the mint for which the TokenBadge is being initialized

## Param

The PDA for the TokenBadge account

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/initialize-token-badge-ix.ts:18](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/initialize-token-badge-ix.ts#L18)
