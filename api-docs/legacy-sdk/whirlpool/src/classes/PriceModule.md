[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PriceModule

# Class: ~~PriceModule~~

PriceModule is a static class that provides functions for fetching and calculating
token prices for a set of pools or mints.

## Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

## Other

### new PriceModule()

> **new PriceModule**(): [`PriceModule`](PriceModule.md)

#### Returns

[`PriceModule`](PriceModule.md)

***

### ~~fetchTokenPricesByMints()~~

> `static` **fetchTokenPricesByMints**(`fetcher`, `mints`, `config`, `thresholdConfig`, `opts`, `availableData`): `Promise`\<[`PriceMap`](../type-aliases/PriceMap.md)\>

Fetches and calculates the prices for a set of tokens.
This method will derive the pools that need to be queried from the mints and is not performant.

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

[WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **mints**: `Address`[]

The mints to fetch prices for.

• **config**: [`GetPricesConfig`](../type-aliases/GetPricesConfig.md) = `defaultGetPricesConfig`

The configuration for the price calculation.

• **thresholdConfig**: [`GetPricesThresholdConfig`](../type-aliases/GetPricesThresholdConfig.md) = `defaultGetPricesThresholdConfig`

The threshold configuration for the price calculation.

• **opts**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

• **availableData**: `Partial`\<[`PriceCalculationData`](../type-aliases/PriceCalculationData.md)\> = `{}`

Data that is already available to avoid redundant fetches.

#### Returns

`Promise`\<[`PriceMap`](../type-aliases/PriceMap.md)\>

A map of token addresses to prices.

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:48](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L48)

***

### ~~fetchTokenPricesByPools()~~

> `static` **fetchTokenPricesByPools**(`fetcher`, `pools`, `config`, `thresholdConfig`, `opts`): `Promise`\<[`PriceMap`](../type-aliases/PriceMap.md)\>

Fetches and calculates the token prices from a set of pools.

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

[WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **pools**: `Address`[]

The pools to fetch prices for.

• **config**: [`GetPricesConfig`](../type-aliases/GetPricesConfig.md) = `defaultGetPricesConfig`

The configuration for the price calculation.

• **thresholdConfig**: [`GetPricesThresholdConfig`](../type-aliases/GetPricesThresholdConfig.md) = `defaultGetPricesThresholdConfig`

The threshold configuration for the price calculation.

• **opts**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`PriceMap`](../type-aliases/PriceMap.md)\>

A map of token addresses to prices

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:104](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L104)

## PriceModule

### ~~calculateTokenPrices()~~

> `static` **calculateTokenPrices**(`mints`, `priceCalcData`, `config`, `thresholdConfig`): [`PriceMap`](../type-aliases/PriceMap.md)

Calculate the price of each token in the mints array.

Each token will be priced against the first quote token in the config.quoteTokens array
with sufficient liquidity. If a token does not have sufficient liquidity against the
first quote token, then it will be priced against the next quote token in the array.
If a token does not have sufficient liquidity against any quote token,
then the price will be set to null.

#### Parameters

• **mints**: `Address`[]

The mints to calculate prices for.

• **priceCalcData**: [`PriceCalculationData`](../type-aliases/PriceCalculationData.md)

The data required to calculate prices.

• **config**: [`GetPricesConfig`](../type-aliases/GetPricesConfig.md) = `defaultGetPricesConfig`

The configuration for the price calculation.

• **thresholdConfig**: [`GetPricesThresholdConfig`](../type-aliases/GetPricesThresholdConfig.md) = `defaultGetPricesThresholdConfig`

The threshold configuration for the price calculation.

#### Returns

[`PriceMap`](../type-aliases/PriceMap.md)

A map of token addresses to prices.

#### Deprecated

PriceModule will be removed in the future release. Please use endpoint which provides prices.

#### Defined in

[legacy-sdk/whirlpool/src/prices/price-module.ts:172](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/price-module.ts#L172)
