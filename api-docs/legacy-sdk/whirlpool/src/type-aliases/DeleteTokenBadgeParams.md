[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / DeleteTokenBadgeParams

# Type Alias: DeleteTokenBadgeParams

> **DeleteTokenBadgeParams**: `object`

Parameters to delete a TokenBadge account.

## Type declaration

### receiver

> **receiver**: `PublicKey`

### tokenBadge

> **tokenBadge**: `PublicKey`

### tokenBadgeAuthority

> **tokenBadgeAuthority**: `PublicKey`

### tokenMint

> **tokenMint**: `PublicKey`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `PublicKey`

## Param

PublicKey for the whirlpools config account

## Param

PublicKey for the whirlpools config extension account

## Param

PublicKey for the token badge authority

## Param

Publickey for the mint for which the TokenBadge have been initialized

## Param

PublicKey for the token badge account to be deleted

## Param

PublicKey for the account that will receive the rent

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/delete-token-badge-ix.ts:17](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/delete-token-badge-ix.ts#L17)
