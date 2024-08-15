[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PositionImpl

# Class: PositionImpl

Helper class to interact with a Position account and build complex transactions.

## Implements

- [`Position`](../interfaces/Position.md)

## Constructors

### new PositionImpl()

> **new PositionImpl**(`ctx`, `address`, `data`, `whirlpoolData`, `lowerTickArrayData`, `upperTickArrayData`): [`PositionImpl`](PositionImpl.md)

#### Parameters

• **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

• **address**: `PublicKey`

• **data**: [`PositionData`](../type-aliases/PositionData.md)

• **whirlpoolData**: [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

• **lowerTickArrayData**: [`TickArrayData`](../type-aliases/TickArrayData.md)

• **upperTickArrayData**: [`TickArrayData`](../type-aliases/TickArrayData.md)

#### Returns

[`PositionImpl`](PositionImpl.md)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:59](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L59)

## Properties

### address

> `readonly` **address**: `PublicKey`

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:61](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L61)

***

### ctx

> `readonly` **ctx**: [`WhirlpoolContext`](WhirlpoolContext.md)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:60](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L60)

## Methods

### collectFees()

> **collectFees**(`updateFeesAndRewards`, `ownerTokenAccountMap`?, `destinationWallet`?, `positionWallet`?, `ataPayer`?, `opts`?): `Promise`\<`TransactionBuilder`\>

Collect fees from this position

If `positionWallet` is provided, the wallet owners have to sign this transaction.

#### Parameters

• **updateFeesAndRewards**: `boolean` = `true`

if true, add instructions to refresh the accumulated fees and rewards data (default to true unless you know that the collect fees quote and on-chain data match for the "feeOwedA" and "feeOwedB" fields in the Position account)

• **ownerTokenAccountMap?**: `Partial`\<`Record`\<`string`, `Address`\>\>

A record that maps a given mint to the owner's token account for that mint (if an entry doesn't exist, it will be automatically resolved)

• **destinationWallet?**: `Address`

the wallet to deposit tokens into when withdrawing from the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

• **opts?**: `SimpleAccountFetchOptions` = `PREFER_CACHE`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will collect fees from the position

#### Implementation of

[`Position`](../interfaces/Position.md).[`collectFees`](../interfaces/Position.md#collectfees)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:374](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L374)

***

### collectRewards()

> **collectRewards**(`rewardsToCollect`?, `updateFeesAndRewards`?, `ownerTokenAccountMap`?, `destinationWallet`?, `positionWallet`?, `ataPayer`?, `opts`?): `Promise`\<`TransactionBuilder`[]\>

Collect rewards from this position

If `positionWallet` is provided, the wallet owners have to sign this transaction.

#### Parameters

• **rewardsToCollect?**: `Address`[]

reward mints to collect (omitting this parameter means all rewards will be collected)

• **updateFeesAndRewards?**: `boolean` = `true`

if true, add instructions to refresh the accumulated fees and rewards data (default to true unless you know that the collect fees quote and on-chain data match for the "feeOwedA" and "feeOwedB" fields in the Position account)

• **ownerTokenAccountMap?**: `Partial`\<`Record`\<`string`, `Address`\>\>

A record that maps a given mint to the owner's token account for that mint (if an entry doesn't exist, it will be automatically resolved)

• **destinationWallet?**: `Address`

the wallet to deposit tokens into when withdrawing from the position. If null, the WhirlpoolContext wallet is used.

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

• **opts?**: `SimpleAccountFetchOptions` = `IGNORE_CACHE`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`TransactionBuilder`[]\>

the transactions that will collect rewards from the position. The transactions must be executed serially.

#### Implementation of

[`Position`](../interfaces/Position.md).[`collectRewards`](../interfaces/Position.md#collectrewards)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:502](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L502)

***

### decreaseLiquidity()

> **decreaseLiquidity**(`liquidityInput`, `resolveATA`, `sourceWallet`?, `positionWallet`?, `ataPayer`?): `Promise`\<`TransactionBuilder`\>

Withdraw liquidity from this position.

If `positionWallet` is provided, the wallet owners have to sign this transaction.

#### Parameters

• **liquidityInput**: [`DecreaseLiquidityInput`](../type-aliases/DecreaseLiquidityInput.md)

input that defines the desired liquidity amount and minimum tokens willing to be to withdrawn from the position.

• **resolveATA**: `boolean` = `true`

if true, add instructions to create associated token accounts for tokenA,B for the destinationWallet if necessary. (RPC call required)

• **sourceWallet?**: `Address`

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will deposit the tokens into the position when executed.

#### Implementation of

[`Position`](../interfaces/Position.md).[`decreaseLiquidity`](../interfaces/Position.md#decreaseliquidity)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:244](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L244)

***

### getAddress()

> **getAddress**(): `PublicKey`

Return the address for this Whirlpool instance.

#### Returns

`PublicKey`

the PublicKey for this Whirlpool instance.

#### Implementation of

[`Position`](../interfaces/Position.md).[`getAddress`](../interfaces/Position.md#getaddress)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:73](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L73)

***

### getData()

> **getData**(): [`PositionData`](../type-aliases/PositionData.md)

Return the most recently fetched Position account data.

#### Returns

[`PositionData`](../type-aliases/PositionData.md)

most recently fetched PositionData for this address.

#### Implementation of

[`Position`](../interfaces/Position.md).[`getData`](../interfaces/Position.md#getdata)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:77](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L77)

***

### getLowerTickData()

> **getLowerTickData**(): [`TickData`](../type-aliases/TickData.md)

Return the most recently fetched TickData account data for this position's lower tick.

#### Returns

[`TickData`](../type-aliases/TickData.md)

most recently fetched TickData for this position's lower tick.

#### Implementation of

[`Position`](../interfaces/Position.md).[`getLowerTickData`](../interfaces/Position.md#getlowertickdata)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:85](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L85)

***

### getUpperTickData()

> **getUpperTickData**(): [`TickData`](../type-aliases/TickData.md)

Return the most recently fetched TickData account data for this position's upper tick.

#### Returns

[`TickData`](../type-aliases/TickData.md)

most recently fetched TickData for this position's upper tick.

#### Implementation of

[`Position`](../interfaces/Position.md).[`getUpperTickData`](../interfaces/Position.md#getuppertickdata)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:93](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L93)

***

### getWhirlpoolData()

> **getWhirlpoolData**(): [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

Return the most recently fetched Whirlpool account data for this position.

#### Returns

[`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

most recently fetched WhirlpoolData for this position.

#### Implementation of

[`Position`](../interfaces/Position.md).[`getWhirlpoolData`](../interfaces/Position.md#getwhirlpooldata)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:81](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L81)

***

### increaseLiquidity()

> **increaseLiquidity**(`liquidityInput`, `resolveATA`, `sourceWallet`?, `positionWallet`?, `ataPayer`?): `Promise`\<`TransactionBuilder`\>

Deposit additional tokens into this postiion.
The wallet must contain the position token and the necessary token A & B to complete the deposit.
If  `positionWallet` and `wallet` is provided, the wallet owners have to sign this transaction.

#### Parameters

• **liquidityInput**: [`IncreaseLiquidityInput`](../type-aliases/IncreaseLiquidityInput.md)

input that defines the desired liquidity amount and maximum tokens willing to be to deposited.

• **resolveATA**: `boolean` = `true`

if true, add instructions to create associated token accounts for tokenA,B for the destinationWallet if necessary. (RPC call required)

• **sourceWallet?**: `Address`

• **positionWallet?**: `Address`

the wallet to that houses the position token. If null, the WhirlpoolContext wallet is used.

• **ataPayer?**: `Address`

wallet that will fund the creation of the new associated token accounts

#### Returns

`Promise`\<`TransactionBuilder`\>

the transaction that will deposit the tokens into the position when executed.

#### Implementation of

[`Position`](../interfaces/Position.md).[`increaseLiquidity`](../interfaces/Position.md#increaseliquidity)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:106](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L106)

***

### refreshData()

> **refreshData**(): `Promise`\<[`PositionData`](../type-aliases/PositionData.md)\>

Fetch and return the most recently fetched Position account data.

#### Returns

`Promise`\<[`PositionData`](../type-aliases/PositionData.md)\>

the most up to date PositionData for this address.

#### Implementation of

[`Position`](../interfaces/Position.md).[`refreshData`](../interfaces/Position.md#refreshdata)

#### Defined in

[legacy-sdk/whirlpool/src/impl/position-impl.ts:101](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/impl/position-impl.ts#L101)
