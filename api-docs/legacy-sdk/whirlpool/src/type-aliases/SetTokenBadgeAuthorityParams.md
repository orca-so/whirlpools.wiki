[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / SetTokenBadgeAuthorityParams

# Type Alias: SetTokenBadgeAuthorityParams

> **SetTokenBadgeAuthorityParams**: `object`

Parameters to set the token badge authority in a WhirlpoolsConfigExtension

## Type declaration

### configExtensionAuthority

> **configExtensionAuthority**: `PublicKey`

### newTokenBadgeAuthority

> **newTokenBadgeAuthority**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `PublicKey`

## Param

PublicKey for the whirlpools config account

## Param

The public key for the WhirlpoolsConfigExtension

## Param

The current configExtensionAuthority in the WhirlpoolsConfigExtension

## Param

The new tokenBadgeAuthority in the WhirlpoolsConfigExtension

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/set-token-badge-authority-ix.ts:15](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/set-token-badge-authority-ix.ts#L15)
