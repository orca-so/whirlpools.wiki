[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / Whirlpool

# Interface: Whirlpool

Helper class to interact with a Whirlpool account and build complex transactions.

## Properties

### closePosition()

> **closePosition**: (`positionAddress`, `slippageTolerance`, `destinationWallet`?, `positionWallet`?, `payer`?, `usePriceSlippage`?) => `Promise`\<`TransactionBuilder`[]\>

#### Parameters

• **positionAddress**: `Address`

The address of the position account.

• **slippageTolerance**: `Percentage`

The amount of slippage the caller is willing to accept when withdrawing liquidity.

• **destinationWallet?**: `Address`

The wallet that the tokens withdrawn and rent lamports will be sent to. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

The wallet that houses the position token that corresponds to this position address. If null, the WhirlpoolContext wallet is used.

• **payer?**: `Address`

the wallet that will fund the cost needed to initialize the token ATA accounts. If null, the WhirlpoolContext wallet is used.

• **usePriceSlippage?**: `boolean`

if true, use the price slippage to calculate the minimum tokens to receive. If false, use the token slippage.

#### Returns

`Promise`\<`TransactionBuilder`[]\>

transactions that will close the position. The transactions must be executed serially.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:281](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L281)

***

### getAddress()

> **getAddress**: () => `PublicKey`

#### Returns

`PublicKey`

the PublicKey for this Whirlpool instance.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:158](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L158)

***

### getData()

> **getData**: () => [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

#### Returns

[`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

most recently fetched WhirlpoolData for this address.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:164](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L164)

***

### getRewardInfos()

> **getRewardInfos**: () => [`WhirlpoolRewardInfo`](../type-aliases/WhirlpoolRewardInfo.md)[]

#### Returns

[`WhirlpoolRewardInfo`](../type-aliases/WhirlpoolRewardInfo.md)[]

Array of 3 WhirlpoolRewardInfos. However, not all of them may be initialized. Use the initialized field on WhirlpoolRewardInfo to check if the reward is active.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:200](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L200)

***

### getTokenAInfo()

> **getTokenAInfo**: () => [`TokenInfo`](../type-aliases/TokenInfo.md)

#### Returns

[`TokenInfo`](../type-aliases/TokenInfo.md)

TokenInfo for token A

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:176](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L176)

***

### getTokenBInfo()

> **getTokenBInfo**: () => [`TokenInfo`](../type-aliases/TokenInfo.md)

#### Returns

[`TokenInfo`](../type-aliases/TokenInfo.md)

TokenInfo for token B

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:182](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L182)

***

### getTokenVaultAInfo()

> **getTokenVaultAInfo**: () => `AccountWithTokenProgram`

#### Returns

`AccountWithTokenProgram`

TokenAccountInfo for token vault A

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:188](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L188)

***

### getTokenVaultBInfo()

> **getTokenVaultBInfo**: () => `AccountWithTokenProgram`

#### Returns

`AccountWithTokenProgram`

TokenAccountInfo for token vault B

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:194](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L194)

***

### initTickArrayForTicks()

> **initTickArrayForTicks**: (`ticks`, `funder`?, `opts`?) => `Promise`\<`null` \| `TransactionBuilder`\>

#### Parameters

• **ticks**: `number`[]

A group of ticks that define the desired tick-arrays to initialize. If the tick's array has been initialized, it will be ignored.

• **funder?**: `Address`

the wallet that will fund the cost needed to initialize the position. If null, the WhirlpoolContext wallet is used.

• **opts?**: `SimpleAccountFetchOptions`

an [WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`null` \| `TransactionBuilder`\>

a transaction that will initialize the defined tick-arrays if executed. Return null if all of the tick's arrays are initialized.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:212](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L212)

***

### openPosition()

> **openPosition**: (`tickLower`, `tickUpper`, `liquidityInput`, `wallet`?, `funder`?, `positionMint`?) => `Promise`\<`object`\>

#### Parameters

• **tickLower**: `number`

the tick index for the lower bound of this position

• **tickUpper**: `number`

the tick index for the upper bound of this position

• **liquidityInput**: [`IncreaseLiquidityInput`](../type-aliases/IncreaseLiquidityInput.md)

an InputLiquidityInput type to define the desired liquidity amount to deposit

• **wallet?**: `Address`

the wallet to withdraw tokens to deposit into the position and house the position token. If null, the WhirlpoolContext wallet is used.

• **funder?**: `Address`

the wallet that will fund the cost needed to initialize the position. If null, the WhirlpoolContext wallet is used.

• **positionMint?**: `PublicKey`

the mint address of the position token to be created. If null, a new mint address will be created.

#### Returns

`Promise`\<`object`\>

`positionMint` - the position to be created. `tx` - The transaction containing the instructions to perform the operation on chain.

##### positionMint

> **positionMint**: `PublicKey`

##### tx

> **tx**: `TransactionBuilder`

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:233](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L233)

***

### openPositionWithMetadata()

> **openPositionWithMetadata**: (`tickLower`, `tickUpper`, `liquidityInput`, `wallet`?, `funder`?, `positionMint`?) => `Promise`\<`object`\>

#### Parameters

• **tickLower**: `number`

the tick index for the lower bound of this position

• **tickUpper**: `number`

the tick index for the upper bound of this position

• **liquidityInput**: [`IncreaseLiquidityInput`](../type-aliases/IncreaseLiquidityInput.md)

input that defines the desired liquidity amount and maximum tokens willing to be to deposited.

• **wallet?**: `Address`

the wallet to withdraw tokens to deposit into the position and house the position token. If null, the WhirlpoolContext wallet is used.

• **funder?**: `Address`

the wallet that will fund the cost needed to initialize the position. If null, the WhirlpoolContext wallet is used.

• **positionMint?**: `PublicKey`

the mint address of the position token to be created. If null, a new mint address will be created.

#### Returns

`Promise`\<`object`\>

`positionMint` - the position to be created. `tx` - The transaction containing the instructions to perform the operation on chain.

##### positionMint

> **positionMint**: `PublicKey`

##### tx

> **tx**: `TransactionBuilder`

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:257](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L257)

***

### refreshData()

> **refreshData**: () => `Promise`\<[`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>

#### Returns

`Promise`\<[`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>

the most up to date WhirlpoolData for this address.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:170](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L170)

***

### swap()

> **swap**: (`input`, `wallet`?) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **input**: [`SwapInput`](../type-aliases/SwapInput.md)

A quote on the desired tokenIn and tokenOut for this swap. Use [swapQuoteWithParams](../functions/swapQuoteWithParams.md) or other swap quote functions to generate this object.

• **wallet?**: `PublicKey`

The wallet that tokens will be withdrawn and deposit into. If null, the WhirlpoolContext wallet is used.

#### Returns

`Promise`\<`TransactionBuilder`\>

a transaction that will perform the swap once executed.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:297](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L297)

***

### swapWithDevFees()

> **swapWithDevFees**: (`input`, `devFeeWallet`, `wallet`?, `payer`?) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **input**: [`DevFeeSwapInput`](../type-aliases/DevFeeSwapInput.md)

A quote on the desired tokenIn and tokenOut for this swap. Use [swapQuoteByInputTokenWithDevFees](../functions/swapQuoteByInputTokenWithDevFees.md) to generate this object.

• **devFeeWallet**: `PublicKey`

The wallet that developer fees will be deposited into.

• **wallet?**: `PublicKey`

The wallet that swap tokens will be withdrawn and deposit into. If null, the WhirlpoolContext wallet is used.

• **payer?**: `PublicKey`

The wallet that will fund the cost needed to initialize the dev wallet token ATA accounts. If null, the WhirlpoolContext wallet is used.

#### Returns

`Promise`\<`TransactionBuilder`\>

a transaction that will perform the swap once executed.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:308](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L308)
