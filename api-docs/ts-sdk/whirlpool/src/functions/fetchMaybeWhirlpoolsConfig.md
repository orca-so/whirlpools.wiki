[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / fetchMaybeWhirlpoolsConfig

# Function: fetchMaybeWhirlpoolsConfig()

> **fetchMaybeWhirlpoolsConfig**\<`TAddress`\>(`rpc`, `address`, `config`?): `Promise`\<`MaybeAccount`\<[`WhirlpoolsConfig`](../type-aliases/WhirlpoolsConfig.md), `TAddress`\>\>

## Type Parameters

• **TAddress** *extends* `string` = `string`

## Parameters

• **rpc**: `Rpc`\<`GetAccountInfoApi`\>

• **address**: `Address`\<`TAddress`\>

• **config?**: `FetchAccountConfig`

## Returns

`Promise`\<`MaybeAccount`\<[`WhirlpoolsConfig`](../type-aliases/WhirlpoolsConfig.md), `TAddress`\>\>

## Defined in

ts-sdk/client/dist/generated/accounts/whirlpoolsConfig.d.ts:21
