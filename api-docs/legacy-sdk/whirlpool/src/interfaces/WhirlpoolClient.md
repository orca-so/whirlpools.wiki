[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolClient

# Interface: WhirlpoolClient

Helper class to help interact with Whirlpool Accounts with a simpler interface.

## Properties

### collectFeesAndRewardsForPositions()

> **collectFeesAndRewardsForPositions**: (`positionAddresses`, `opts`?) => `Promise`\<`TransactionBuilder`[]\>

**`Experimental`**

#### Parameters

• **positionAddresses**: `Address`[]

• **opts?**: `SimpleAccountFetchOptions`

#### Returns

`Promise`\<`TransactionBuilder`[]\>

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:103](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L103)

***

### collectProtocolFeesForPools()

> **collectProtocolFeesForPools**: (`poolAddresses`) => `Promise`\<`TransactionBuilder`\>

#### Parameters

• **poolAddresses**: `Address`[]

the addresses of the Whirlpool accounts to collect protocol fees from

#### Returns

`Promise`\<`TransactionBuilder`\>

A transaction builder to resolve ATA for tokenA and tokenB if needed, and collect protocol fees for all pools

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:133](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L133)

***

### createPool()

> **createPool**: (`whirlpoolsConfig`, `tokenMintA`, `tokenMintB`, `tickSpacing`, `initialTick`, `funder`) => `Promise`\<`object`\>

#### Parameters

• **whirlpoolsConfig**: `Address`

• **tokenMintA**: `Address`

the address of the token A

• **tokenMintB**: `Address`

the address of the token B

• **tickSpacing**: `number`

the space between two ticks in the tick array

• **initialTick**: `number`

the initial tick that the pool is set to (derived from initial price)

• **funder**: `Address`

the account to debit SOL from to fund the creation of the account(s)

#### Returns

`Promise`\<`object`\>

`poolKey`: The public key of the newly created whirlpool account. `tx`: The transaction containing instructions for the on-chain operations.

##### poolKey

> **poolKey**: `PublicKey`

##### tx

> **tx**: `TransactionBuilder`

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:119](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L119)

***

### getContext()

> **getContext**: () => [`WhirlpoolContext`](../classes/WhirlpoolContext.md)

#### Returns

[`WhirlpoolContext`](../classes/WhirlpoolContext.md)

a WhirlpoolContext object

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:35](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L35)

***

### getFetcher()

> **getFetcher**: () => [`WhirlpoolAccountFetcherInterface`](WhirlpoolAccountFetcherInterface.md)

#### Returns

[`WhirlpoolAccountFetcherInterface`](WhirlpoolAccountFetcherInterface.md)

an WhirlpoolAccountCacheInterface instance

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:41](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L41)

***

### getPool()

> **getPool**: (`poolAddress`, `opts`?) => `Promise`\<[`Whirlpool`](Whirlpool.md)\>

#### Parameters

• **poolAddress**: `Address`

the address of the Whirlpool account

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`Whirlpool`](Whirlpool.md)\>

a Whirlpool object to interact with

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:57](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L57)

***

### getPools()

> **getPools**: (`poolAddresses`, `opts`?) => `Promise`\<[`Whirlpool`](Whirlpool.md)[]\>

#### Parameters

• **poolAddresses**: `Address`[]

the addresses of the Whirlpool accounts

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`Whirlpool`](Whirlpool.md)[]\>

a list of Whirlpool objects to interact with

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:68](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L68)

***

### getPosition()

> **getPosition**: (`positionAddress`, `opts`?) => `Promise`\<[`Position`](Position.md)\>

#### Parameters

• **positionAddress**: `Address`

the address of the Position account

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<[`Position`](Position.md)\>

a Position object to interact with.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:80](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L80)

***

### getPositions()

> **getPositions**: (`positionAddresses`, `opts`?) => `Promise`\<`Record`\<`string`, `null` \| [`Position`](Position.md)\>\>

#### Parameters

• **positionAddresses**: `Address`[]

• **opts?**: `SimpleAccountFetchOptions`

an options object to define fetch and cache options when accessing on-chain accounts

#### Returns

`Promise`\<`Record`\<`string`, `null` \| [`Position`](Position.md)\>\>

a Record object between account address and Position. If an address is not a Position account, it will be null.

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:91](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L91)

***

### ~~getRouter()~~

> **getRouter**: (`poolAddresses`) => `Promise`\<[`WhirlpoolRouter`](WhirlpoolRouter.md)\>

#### Parameters

• **poolAddresses**: `Address`[]

the addresses of the Whirlpool account addresses to route through

#### Returns

`Promise`\<[`WhirlpoolRouter`](WhirlpoolRouter.md)\>

a [WhirlpoolRouter](WhirlpoolRouter.md) instance

#### Defined in

[legacy-sdk/whirlpool/src/whirlpool-client.ts:49](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/whirlpool-client.ts#L49)
