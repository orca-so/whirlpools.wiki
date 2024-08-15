[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / getAllWhirlpoolAccountsForConfig

# Function: getAllWhirlpoolAccountsForConfig()

> **getAllWhirlpoolAccountsForConfig**(`__namedParameters`): `Promise`\<`ReadonlyMap`\<`string`, [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>\>

Retrieve a list of whirlpool addresses and accounts filtered by the given params using
getProgramAccounts.

## Parameters

• **\_\_namedParameters**

• **\_\_namedParameters.configId**: `Address`

• **\_\_namedParameters.connection**: `Connection`

• **\_\_namedParameters.programId**: `Address`

## Returns

`Promise`\<`ReadonlyMap`\<`string`, [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>\>

tuple of whirlpool addresses and accounts

## Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-utils.ts:23](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-utils.ts#L23)
