[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / ExecutableRoute

# Type Alias: ExecutableRoute

> **ExecutableRoute**: readonly [[`TradeRoute`](TradeRoute.md), `AddressLookupTableAccount`[] \| `undefined`]

A trade route that is ready to execute.
Contains the [TradeRoute](TradeRoute.md) and a possible set of AddressLookupTableAccount that
is needed to successfully execute the trade.

If the lookup table accounts are undefined, then the trade can be executed with a legacy transaction.

## Defined in

[legacy-sdk/whirlpool/src/router/public/index.ts:128](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/router/public/index.ts#L128)
