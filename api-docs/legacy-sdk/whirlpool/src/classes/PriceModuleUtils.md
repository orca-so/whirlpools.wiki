[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PriceModuleUtils

# Class: ~~PriceModuleUtils~~

A list of utility functions for the price module.

## Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

## Constructors

### new PriceModuleUtils()

> **new PriceModuleUtils**(): [`PriceModuleUtils`](PriceModuleUtils.md)

#### Returns

[`PriceModuleUtils`](PriceModuleUtils.md)

## Methods

### ~~fetchDecimalsForMints()~~

> `static` **fetchDecimalsForMints**(`fetcher`, `mints`, `opts`): `Promise`\<[`DecimalsMap`](../type-aliases/DecimalsMap.md)\>

Fetch the decimals to token mapping for the given mints.

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

[WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **mints**: `Address`[]

The mints to fetch decimals for.

• **opts**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`DecimalsMap`](../type-aliases/DecimalsMap.md)\>

A [DecimalsMap](../type-aliases/DecimalsMap.md) of mint addresses to decimals.

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:389](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L389)

***

### ~~fetchPoolDataFromMints()~~

> `static` **fetchPoolDataFromMints**(`fetcher`, `mints`, `config`, `opts`): `Promise`\<[`PoolMap`](../type-aliases/PoolMap.md)\>

Fetch pool data for the given mints by deriving the PDA from all combinations of mints & tick-arrays.
Note that this method can be slow.

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

[WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **mints**: `Address`[]

The mints to fetch pool data for.

• **config**: [`GetPricesConfig`](../type-aliases/GetPricesConfig.md) = `defaultGetPricesConfig`

The configuration for the price calculation.

• **opts**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`PoolMap`](../type-aliases/PoolMap.md)\>

A [PoolMap](../type-aliases/PoolMap.md) of pool addresses to pool data.

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:282](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L282)

***

### ~~fetchTickArraysForPools()~~

> `static` **fetchTickArraysForPools**(`fetcher`, `pools`, `config`, `opts`): `Promise`\<[`TickArrayMap`](../type-aliases/TickArrayMap.md)\>

Fetch tick-array data for the given pools

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

[WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **pools**: [`PoolMap`](../type-aliases/PoolMap.md)

The pools to fetch tick-array data for.

• **config**: [`GetPricesConfig`](../type-aliases/GetPricesConfig.md) = `defaultGetPricesConfig`

The configuration for the price calculation.

• **opts**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`TickArrayMap`](../type-aliases/TickArrayMap.md)\>

A [TickArrayMap](../type-aliases/TickArrayMap.md) of tick-array addresses to tick-array data.

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:330](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L330)
