[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectProtocolFeesV2Params

# Type Alias: CollectProtocolFeesV2Params

> **CollectProtocolFeesV2Params**: `object`

Parameters to collect protocol fees for a Whirlpool

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `PublicKey`

### tokenMintA

> **tokenMintA**: `PublicKey`

### tokenMintB

> **tokenMintB**: `PublicKey`

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `PublicKey`

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `PublicKey`

### tokenProgramA

> **tokenProgramA**: `PublicKey`

### tokenProgramB

> **tokenProgramB**: `PublicKey`

### tokenTransferHookAccountsA?

> `optional` **tokenTransferHookAccountsA**: `AccountMeta`[]

### tokenTransferHookAccountsB?

> `optional` **tokenTransferHookAccountsB**: `AccountMeta`[]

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

assigned authority in the WhirlpoolsConfig that can collect protocol fees

## Param

PublicKey for the token A mint.

## Param

PublicKey for the token B mint.

## Param

PublicKey for the tokenA vault for this whirlpool.

## Param

PublicKey for the tokenB vault for this whirlpool.

## Param

PublicKey for the associated token account for tokenA in the collection wallet

## Param

PublicKey for the associated token account for tokenA in the collection wallet

## Param

Optional array of token transfer hook accounts for token A.

## Param

Optional array of token transfer hook accounts for token B.

## Param

PublicKey for the token program for token A.

## Param

PublicKey for the token program for token B.

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/collect-protocol-fees-ix.ts:29](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/collect-protocol-fees-ix.ts#L29)
