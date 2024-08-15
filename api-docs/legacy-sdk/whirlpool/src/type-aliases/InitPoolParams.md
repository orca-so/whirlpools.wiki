[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitPoolParams

# Type Alias: InitPoolParams

> **InitPoolParams**: `object`

Parameters to initialize a Whirlpool account.

## Type declaration

### feeTierKey

> **feeTierKey**: `PublicKey`

### funder

> **funder**: `PublicKey`

### initSqrtPrice

> **initSqrtPrice**: `BN`

### tickSpacing

> **tickSpacing**: `number`

### tokenMintA

> **tokenMintA**: `PublicKey`

### tokenMintB

> **tokenMintB**: `PublicKey`

### tokenVaultAKeypair

> **tokenVaultAKeypair**: `Keypair`

### tokenVaultBKeypair

> **tokenVaultBKeypair**: `Keypair`

### whirlpoolPda

> **whirlpoolPda**: `PDA`

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

The desired initial sqrt-price for this pool

## Param

The public key for the WhirlpoolsConfig this pool is initialized in

## Param

PDA for the whirlpool account that would be initialized

## Param

Mint public key for token A

## Param

Mint public key for token B

## Param

Keypair of the token A vault for this pool

## Param

Keypair of the token B vault for this pool

## Param

PublicKey of the fee-tier account that this pool would use for the fee-rate

## Param

The desired tick spacing for this pool.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/initialize-pool-ix.ts:24](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/initialize-pool-ix.ts#L24)
