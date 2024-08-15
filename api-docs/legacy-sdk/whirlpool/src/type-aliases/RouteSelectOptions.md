[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / RouteSelectOptions

# Type Alias: RouteSelectOptions

> **RouteSelectOptions**: `object`

Parameters to configure the selection of the best route.

## Type declaration

### availableAtaAccounts?

> `optional` **availableAtaAccounts**: [`AtaAccountInfo`](AtaAccountInfo.md)[]

### maxSupportedTransactionVersion

> **maxSupportedTransactionVersion**: `"legacy"` \| `number`

### maxTransactionSize

> **maxTransactionSize**: `number`

### onRouteEvaluation()?

> `optional` **onRouteEvaluation**: (`route`, `tx`) => `void`

#### Parameters

• **route**: `Readonly`\<[`TradeRoute`](TradeRoute.md)\>

• **tx**: `TransactionBuilder`

#### Returns

`void`

## Param

The maximum transaction version that the wallet supports.

## Param

The maximum transaction size that the wallet supports.

## Param

A list of ATA accounts that are available in this wallet to use for the swap.

## Param

A callback that is called right before a route is evaluated. Users have a chance to add additional instructions
to be added for an accurate txn size measurement. (ex. Adding a priority fee ix to the transaction)

## Defined in

[legacy-sdk/whirlpool/src/router/public/router-utils.ts:42](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/router-utils.ts#L42)
