[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectProtocolFeesParams

# Type Alias: CollectProtocolFeesParams

> **CollectProtocolFeesParams**: `object`

Parameters to collect protocol fees for a Whirlpool

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `PublicKey`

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

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

The public key for the WhirlpoolsConfig this pool is initialized in

## Param

PublicKey for the whirlpool that the position will be opened for.

## Param

PublicKey for the tokenA vault for this whirlpool.

## Param

PublicKey for the tokenB vault for this whirlpool.

## Param

PublicKey for the associated token account for tokenA in the collection wallet

## Param

PublicKey for the associated token account for tokenA in the collection wallet

## Param

assigned authority in the WhirlpoolsConfig that can collect protocol fees

## Defined in

[legacy-sdk/whirlpool/src/instructions/collect-protocol-fees-ix.ts:19](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/collect-protocol-fees-ix.ts#L19)
