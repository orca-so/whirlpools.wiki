[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / InitTickArrayParams

# Type Alias: InitTickArrayParams

> **InitTickArrayParams**: `object`

Parameters to initialize a TickArray account.

## Type declaration

### funder

> **funder**: `PublicKey`

### startTick

> **startTick**: `number`

### tickArrayPda

> **tickArrayPda**: `PDA`

### whirlpool

> **whirlpool**: `PublicKey`

## Param

PublicKey for the whirlpool that the initialized tick-array will host ticks for.

## Param

PDA for the tick array account that will be initialized

## Param

The starting tick index for this tick-array. Has to be a multiple of TickArray size & the tick spacing of this pool.

## Param

The account that would fund the creation of this account

## Defined in

[legacy-sdk/whirlpool/src/instructions/initialize-tick-array-ix.ts:16](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/initialize-tick-array-ix.ts#L16)
