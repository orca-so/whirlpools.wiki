[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolAccountFetcherInterface

# Interface: WhirlpoolAccountFetcherInterface

Fetcher interface for fetching [WhirlpoolSupportedTypes](../type-aliases/WhirlpoolSupportedTypes.md) from the network

## Methods

### getAccountRentExempt()

> **getAccountRentExempt**(`refresh`?): `Promise`\<`number`\>

Fetch and cache the rent exempt value

#### Parameters

• **refresh?**: `boolean`

If true, will always fetch from the network

#### Returns

`Promise`\<`number`\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:73](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L73)

***

### getConfig()

> **getConfig**(`address`, `opts`?): `Promise`\<`null` \| [`WhirlpoolsConfigData`](../type-aliases/WhirlpoolsConfigData.md)\>

Fetch and cache the account for a given WhirlpoolConfig address

#### Parameters

• **address**: `Address`

The address of the WhirlpoolConfig account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`WhirlpoolsConfigData`](../type-aliases/WhirlpoolsConfigData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:206](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L206)

***

### getConfigExtension()

> **getConfigExtension**(`address`, `opts`?): `Promise`\<`null` \| [`WhirlpoolsConfigExtensionData`](../type-aliases/WhirlpoolsConfigExtensionData.md)\>

Fetch and cache the account for a given WhirlpoolConfigExtension address

#### Parameters

• **address**: `Address`

The address of the WhirlpoolConfigExtension account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`WhirlpoolsConfigExtensionData`](../type-aliases/WhirlpoolsConfigExtensionData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:246](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L246)

***

### getConfigExtensions()

> **getConfigExtensions**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolsConfigExtensionData`](../type-aliases/WhirlpoolsConfigExtensionData.md)\>\>

Fetch and cache the accounts for a given array of WhirlpoolConfigExtension addresses

#### Parameters

• **addresses**: `Address`[]

The array of WhirlpoolConfigExtension account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolsConfigExtensionData`](../type-aliases/WhirlpoolsConfigExtensionData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:256](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L256)

***

### getConfigs()

> **getConfigs**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolsConfigData`](../type-aliases/WhirlpoolsConfigData.md)\>\>

Fetch and cache the accounts for a given array of WhirlpoolConfig addresses

#### Parameters

• **addresses**: `Address`[]

The array of WhirlpoolConfig account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolsConfigData`](../type-aliases/WhirlpoolsConfigData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:216](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L216)

***

### getEpoch()

> **getEpoch**(`refresh`?): `Promise`\<`number`\>

Fetch and cache the current epoch info

#### Parameters

• **refresh?**: `boolean`

If true, will always fetch from the network

#### Returns

`Promise`\<`number`\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:79](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L79)

***

### getFeeTier()

> **getFeeTier**(`address`, `opts`?): `Promise`\<`null` \| [`FeeTierData`](../type-aliases/FeeTierData.md)\>

Fetch and cache the account for a given FeeTier address

#### Parameters

• **address**: `Address`

The address of the fee tier account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`FeeTierData`](../type-aliases/FeeTierData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:146](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L146)

***

### getFeeTiers()

> **getFeeTiers**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`FeeTierData`](../type-aliases/FeeTierData.md)\>\>

Fetch and cache the accounts for a given array of FeeTier addresses

#### Parameters

• **addresses**: `Address`[]

The array of fee tier account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`FeeTierData`](../type-aliases/FeeTierData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:156](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L156)

***

### getMintInfo()

> **getMintInfo**(`address`, `opts`?): `Promise`\<`null` \| `MintWithTokenProgram`\>

Fetch and cache the account for a given Mint address

#### Parameters

• **address**: `Address`

The address of the mint account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| `MintWithTokenProgram`\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:186](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L186)

***

### getMintInfos()

> **getMintInfos**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| `MintWithTokenProgram`\>\>

Fetch and cache the accounts for a given array of Mint addresses

#### Parameters

• **addresses**: `Address`[]

The array of mint account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| `MintWithTokenProgram`\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:196](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L196)

***

### getPool()

> **getPool**(`address`, `opts`?): `Promise`\<`null` \| [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>

Fetch and cache the account for a given Whirlpool addresses

#### Parameters

• **address**: `Address`

The mint address

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:86](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L86)

***

### getPools()

> **getPools**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>\>

Fetch and cache the accounts for a given array of Whirlpool addresses

#### Parameters

• **addresses**: `Address`[]

The array of mint addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:96](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L96)

***

### getPosition()

> **getPosition**(`address`, `opts`?): `Promise`\<`null` \| [`PositionData`](../type-aliases/PositionData.md)\>

Fetch and cache the account for a given Position address

#### Parameters

• **address**: `Address`

The address of the position account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`PositionData`](../type-aliases/PositionData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:106](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L106)

***

### getPositionBundle()

> **getPositionBundle**(`address`, `opts`?): `Promise`\<`null` \| [`PositionBundleData`](../type-aliases/PositionBundleData.md)\>

Fetch and cache the account for a given PositionBundle address

#### Parameters

• **address**: `Address`

The address of the position bundle account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`PositionBundleData`](../type-aliases/PositionBundleData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:226](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L226)

***

### getPositionBundles()

> **getPositionBundles**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`PositionBundleData`](../type-aliases/PositionBundleData.md)\>\>

Fetch and cache the accounts for a given array of PositionBundle addresses

#### Parameters

• **addresses**: `Address`[]

The array of position bundle account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`PositionBundleData`](../type-aliases/PositionBundleData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:236](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L236)

***

### getPositions()

> **getPositions**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`PositionData`](../type-aliases/PositionData.md)\>\>

Fetch and cache the accounts for a given array of Position addresses

#### Parameters

• **addresses**: `Address`[]

The array of position account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`PositionData`](../type-aliases/PositionData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:116](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L116)

***

### getTickArray()

> **getTickArray**(`address`, `opts`?): `Promise`\<`null` \| [`TickArrayData`](../type-aliases/TickArrayData.md)\>

Fetch and cache the account for a given TickArray address.

#### Parameters

• **address**: `Address`

The address of the tick array account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`TickArrayData`](../type-aliases/TickArrayData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:126](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L126)

***

### getTickArrays()

> **getTickArrays**(`addresses`, `opts`?): `Promise`\<readonly (`null` \| [`TickArrayData`](../type-aliases/TickArrayData.md))[]\>

Fetch and cache the accounts for a given array of TickArray addresses

#### Parameters

• **addresses**: `Address`[]

The array of tick array account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<readonly (`null` \| [`TickArrayData`](../type-aliases/TickArrayData.md))[]\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:136](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L136)

***

### getTokenBadge()

> **getTokenBadge**(`address`, `opts`?): `Promise`\<`null` \| [`TokenBadgeData`](../type-aliases/TokenBadgeData.md)\>

Fetch and cache the account for a given TokenBadge address

#### Parameters

• **address**: `Address`

The address of the TokenBadge account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| [`TokenBadgeData`](../type-aliases/TokenBadgeData.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:266](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L266)

***

### getTokenBadges()

> **getTokenBadges**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| [`TokenBadgeData`](../type-aliases/TokenBadgeData.md)\>\>

Fetch and cache the accounts for a given array of TokenBadge addresses

#### Parameters

• **addresses**: `Address`[]

The array of TokenBadge account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| [`TokenBadgeData`](../type-aliases/TokenBadgeData.md)\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:276](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L276)

***

### getTokenInfo()

> **getTokenInfo**(`address`, `opts`?): `Promise`\<`null` \| `AccountWithTokenProgram`\>

Fetch and cache the account for a given TokenAccount address

#### Parameters

• **address**: `Address`

The address of the token account

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`null` \| `AccountWithTokenProgram`\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:166](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L166)

***

### getTokenInfos()

> **getTokenInfos**(`addresses`, `opts`?): `Promise`\<`ReadonlyMap`\<`string`, `null` \| `AccountWithTokenProgram`\>\>

Fetch and cache the accounts for a given array of TokenAccount addresses

#### Parameters

• **addresses**: `Address`[]

The array of token account addresses

• **opts?**: `SimpleAccountFetchOptions`

[WhirlpoolAccountFetchOptions](../type-aliases/WhirlpoolAccountFetchOptions.md) instance to dictate fetch behavior

#### Returns

`Promise`\<`ReadonlyMap`\<`string`, `null` \| `AccountWithTokenProgram`\>\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:176](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L176)

***

### populateCache()

> **populateCache**\<`T`\>(`accounts`, `parser`, `now`): `void`

Populate the fetcher's cache with the given WhirlpoolsData accounts

#### Type Parameters

• **T** *extends* [`WhirlpoolSupportedTypes`](../type-aliases/WhirlpoolSupportedTypes.md)

#### Parameters

• **accounts**: `ReadonlyMap`\<`string`, `T`\>

The map of addresses to on-chain account data

• **parser**: `ParsableEntity`\<`T`\>

The ParsableEntity instance to parse the accounts

• **now**: `number`

The current timestamp to use for the cache

#### Returns

`void`

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts:287](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-types.ts#L287)
