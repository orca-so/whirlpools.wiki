[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PoolUtil

# Class: PoolUtil

## Other

### new PoolUtil()

> **new PoolUtil**(): [`PoolUtil`](PoolUtil.md)

#### Returns

[`PoolUtil`](PoolUtil.md)

***

### compareMints()

> `static` **compareMints**(`mintX`, `mintY`): `number`

#### Parameters

• **mintX**: `Address`

• **mintY**: `Address`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:82](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L82)

***

### getFeeRate()

> `static` **getFeeRate**(`feeRate`): `Percentage`

#### Parameters

• **feeRate**: `number`

#### Returns

`Percentage`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:57](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L57)

***

### getProtocolFeeRate()

> `static` **getProtocolFeeRate**(`protocolFeeRate`): `Percentage`

#### Parameters

• **protocolFeeRate**: `number`

#### Returns

`Percentage`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:67](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L67)

***

### getTokenType()

> `static` **getTokenType**(`pool`, `mint`): `undefined` \| [`TokenType`](../enumerations/TokenType.md)

Return the corresponding token type (TokenA/B) for this mint key for a Whirlpool.

#### Parameters

• **pool**: [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

The Whirlpool to evaluate the mint against

• **mint**: `PublicKey`

The token mint PublicKey

#### Returns

`undefined` \| [`TokenType`](../enumerations/TokenType.md)

The match result in the form of TokenType enum. undefined if the token mint is not part of the trade pair of the pool.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:45](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L45)

***

### isRewardInitialized()

> `static` **isRewardInitialized**(`rewardInfo`): `boolean`

#### Parameters

• **rewardInfo**: [`WhirlpoolRewardInfoData`](../type-aliases/WhirlpoolRewardInfoData.md)

#### Returns

`boolean`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:29](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L29)

***

### isSupportedToken()

> `static` **isSupportedToken**(`ctx`, `whirlpoolsConfig`, `tokenMintKey`): `Promise`\<`boolean`\>

#### Parameters

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

• **whirlpoolsConfig**: `PublicKey`

• **tokenMintKey**: `PublicKey`

#### Returns

`Promise`\<`boolean`\>

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:218](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L218)

***

### orderMints()

> `static` **orderMints**(`mintX`, `mintY`): [`Address`, `Address`]

#### Parameters

• **mintX**: `Address`

• **mintY**: `Address`

#### Returns

[`Address`, `Address`]

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:76](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L76)

## Whirlpool Utils

### estimateLiquidityFromTokenAmounts()

> `static` **estimateLiquidityFromTokenAmounts**(`currTick`, `lowerTick`, `upperTick`, `tokenAmount`): `BN`

Estimate the liquidity amount required to increase/decrease liquidity.

// TODO: At the top end of the price range, tick calcuation is off therefore the results can be off

#### Parameters

• **currTick**: `number`

Whirlpool's current tick index (aka price)

• **lowerTick**: `number`

Position lower tick index

• **upperTick**: `number`

Position upper tick index

• **tokenAmount**: [`TokenAmounts`](../type-aliases/TokenAmounts.md)

The desired amount of tokens to deposit/withdraw

#### Returns

`BN`

An estimated amount of liquidity needed to deposit/withdraw the desired amount of tokens.

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:159](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L159)

***

### getTokenAmountsFromLiquidity()

> `static` **getTokenAmountsFromLiquidity**(`liquidity`, `currentSqrtPrice`, `lowerSqrtPrice`, `upperSqrtPrice`, `round_up`): [`TokenAmounts`](../type-aliases/TokenAmounts.md)

#### Parameters

• **liquidity**: `BN`

• **currentSqrtPrice**: `BN`

• **lowerSqrtPrice**: `BN`

• **upperSqrtPrice**: `BN`

• **round\_up**: `boolean`

#### Returns

[`TokenAmounts`](../type-aliases/TokenAmounts.md)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:98](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L98)

***

### toBaseQuoteOrder()

> `static` **toBaseQuoteOrder**(`tokenMintAKey`, `tokenMintBKey`): [`PublicKey`, `PublicKey`]

Given an arbitrary pair of token mints, this function returns an ordering of the token mints
in the format [base, quote]. USD based stable coins are prioritized as the quote currency
followed by variants of SOL.

#### Parameters

• **tokenMintAKey**: `PublicKey`

The mint of token A in the token pair.

• **tokenMintBKey**: `PublicKey`

The mint of token B in the token pair.

#### Returns

[`PublicKey`, `PublicKey`]

A two-element array with the tokens sorted in the order of [baseToken, quoteToken].

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pool-utils.ts:210](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pool-utils.ts#L210)
