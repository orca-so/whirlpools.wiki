[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectAllParams

# Type Alias: CollectAllParams

> **CollectAllParams**: `object`

Common parameters between [CollectAllPositionParams](CollectAllPositionParams.md) & [CollectAllPositionAddressParams](CollectAllPositionAddressParams.md)

## Type declaration

### payer?

> `optional` **payer**: `PublicKey`

### positionAuthority?

> `optional` **positionAuthority**: `PublicKey`

### positionOwner?

> `optional` **positionOwner**: `PublicKey`

### receiver?

> `optional` **receiver**: `PublicKey`

## Param

The destination wallet that collected fees & reward will be sent to. Defaults to ctx.wallet key.

## Param

The wallet key that contains the position token. Defaults to ctx.wallet key.

## Param

The authority key that can authorize operation on the position. Defaults to ctx.wallet key.

## Param

The key that will pay for the initialization of ATA token accounts. Defaults to ctx.wallet key.

## Defined in

[legacy-sdk/whirlpool/src/instructions/composites/collect-all-txn.ts:65](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/composites/collect-all-txn.ts#L65)
