[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / Position

# Interface: Position

Helper class to interact with a Position account and build complex transactions.

## Properties

### collectFees()

> **collectFees**: (`updateFeesAndRewards`?, `ownerTokenAccountMap`?, `destinationWallet`?, `positionWallet`?, `ataPayer`?, `opts`?) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **updateFeesAndRewards?**: `boolean`

if true, add instructions to refresh the accumulated fees and rewards data (default to true unless you know that the collect fees quote and on-chain data match for the "feeOwedA" and "feeOwedB" fields in the Position account)

• **ownerTokenAccountMap?**: `Partial`\<`Record`\<`string`, `Address`\>\>

A record that maps a given mint to the owner's token account for that mint (if an entry doesn't exist, it will be automatically resolved)

• **destinationWallet?**: `Address`

the wallet to deposit tokens into when withdrawing from the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will collect fees from the position

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:410](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L410)

***

### collectRewards()

> **collectRewards**: (`rewardsToCollect`?, `updateFeesAndRewards`?, `ownerTokenAccountMap`?, `destinationWallet`?, `positionWallet`?, `ataPayer`?, `opts`?) => `Promise`\<`TransactionBuilder`[]\>

#### Parameters

• **rewardsToCollect?**: `Address`[]

reward mints to collect (omitting this parameter means all rewards will be collected)

• **updateFeesAndRewards?**: `boolean`

if true, add instructions to refresh the accumulated fees and rewards data (default to true unless you know that the collect fees quote and on-chain data match for the "feeOwedA" and "feeOwedB" fields in the Position account)

• **ownerTokenAccountMap?**: `Partial`\<`Record`\<`string`, `Address`\>\>

A record that maps a given mint to the owner's token account for that mint (if an entry doesn't exist, it will be automatically resolved)

• **destinationWallet?**: `Address`

the wallet to deposit tokens into when withdrawing from the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`TransactionBuilder`[]\>

the transactions that will collect rewards from the position. The transactions must be executed serially.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:433](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L433)

***

### decreaseLiquidity()

> **decreaseLiquidity**: (`liquidityInput`, `resolveATA`?, `destinationWallet`?, `positionWallet`?, `ataPayer`?) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **liquidityInput**: [`DecreaseLiquidityInput`](../type-aliases/DecreaseLiquidityInput.md)

input that defines the desired liquidity amount and minimum tokens willing to be to withdrawn from the position.

• **resolveATA?**: `boolean`

if true, add instructions to create associated token accounts for tokenA,B for the destinationWallet if necessary. (RPC call required)

• **destinationWallet?**: `Address`

the wallet to deposit tokens into when withdrawing from the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will deposit the tokens into the position when executed.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:389](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L389)

***

### getAddress()

> **getAddress**: () => `PublicKey`

#### Returns

`PublicKey`

the PublicKey for this Whirlpool instance.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:325](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L325)

***

### getData()

> **getData**: () => [`PositionData`](../type-aliases/PositionData.md)

#### Returns

[`PositionData`](../type-aliases/PositionData.md)

most recently fetched PositionData for this address.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:331](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L331)

***

### getLowerTickData()

> **getLowerTickData**: () => [`TickData`](../type-aliases/TickData.md)

#### Returns

[`TickData`](../type-aliases/TickData.md)

most recently fetched TickData for this position's lower tick.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:343](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L343)

***

### getUpperTickData()

> **getUpperTickData**: () => [`TickData`](../type-aliases/TickData.md)

#### Returns

[`TickData`](../type-aliases/TickData.md)

most recently fetched TickData for this position's upper tick.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:349](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L349)

***

### getWhirlpoolData()

> **getWhirlpoolData**: () => [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

#### Returns

[`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

most recently fetched WhirlpoolData for this position.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:337](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L337)

***

### increaseLiquidity()

> **increaseLiquidity**: (`liquidityInput`, `resolveATA`?, `wallet`?, `positionWallet`?, `ataPayer`?) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **liquidityInput**: [`IncreaseLiquidityInput`](../type-aliases/IncreaseLiquidityInput.md)

input that defines the desired liquidity amount and maximum tokens willing to be to deposited.

• **resolveATA?**: `boolean`

if true, add instructions to create associated token accounts for tokenA,B for the destinationWallet if necessary. (RPC call required)

• **wallet?**: `Address`

to withdraw tokens to deposit into the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will deposit the tokens into the position when executed.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:369](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L369)

***

### refreshData()

> **refreshData**: () => `Promise`\<[`PositionData`](../type-aliases/PositionData.md)\>

#### Returns

`Promise`\<[`PositionData`](../type-aliases/PositionData.md)\>

the most up to date PositionData for this address.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:355](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L355)
