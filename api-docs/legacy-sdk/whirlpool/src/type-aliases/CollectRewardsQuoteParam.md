[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / CollectRewardsQuoteParam

# Type Alias: CollectRewardsQuoteParam

> **CollectRewardsQuoteParam**: `object`

Parameters needed to generate a quote on collectible rewards on a position.

## Type declaration

### position

> **position**: [`PositionData`](PositionData.md)

### tickLower

> **tickLower**: [`TickData`](TickData.md)

### tickUpper

> **tickUpper**: [`TickData`](TickData.md)

### timeStampInSeconds?

> `optional` **timeStampInSeconds**: `BN`

### tokenExtensionCtx

> **tokenExtensionCtx**: [`TokenExtensionContextForReward`](TokenExtensionContextForReward.md)

### whirlpool

> **whirlpool**: [`WhirlpoolData`](WhirlpoolData.md)

## Param

the account data for the whirlpool this position belongs to

## Param

the account data for the position

## Param

the TickData account for the lower bound of this position

## Param

the TickData account for the upper bound of this position

## Param

optional parameter to generate this quote to a unix time stamp.

## Defined in

[legacy-sdk/whirlpool/src/quotes/public/collect-rewards-quote.ts:20](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/quotes/public/collect-rewards-quote.ts#L20)
