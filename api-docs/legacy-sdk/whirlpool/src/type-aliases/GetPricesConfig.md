[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / GetPricesConfig

# Type Alias: GetPricesConfig

> **GetPricesConfig**: `object`

A config object for the [PriceModule](../classes/PriceModule.md) functions.

## Type declaration

### programId

> **programId**: `PublicKey`

### quoteTokens

> **quoteTokens**: `PublicKey`[]

### tickSpacings

> **tickSpacings**: `number`[]

### whirlpoolsConfig

> **whirlpoolsConfig**: `PublicKey`

## Param

The group of quote tokens that you want to search Whirlpools for.
                   The first token must be the token that is being priced against the other tokens.
                   The subsequent tokens are alternative tokens that can be used to price the first token.

## Param

The group of tick spacings that you want to search Whirlpools for.

## Param

The public key of the Whirlpool Program account that you want to search Whirlpools for.

## Param

The public key of the WhirlpoolsConfig account that you want to search Whirlpools for.

## Defined in

[legacy-sdk/whirlpool/src/prices/index.ts:25](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/prices/index.ts#L25)
