[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolAccountFetcher

# Class: WhirlpoolAccountFetcher

Fetcher and cache layer for fetching [WhirlpoolSupportedTypes](../type-aliases/WhirlpoolSupportedTypes.md) from the network
Default implementation for [WhirlpoolAccountFetcherInterface](../interfaces/WhirlpoolAccountFetcherInterface.md)

## Implements

- [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

## Constructors

### new WhirlpoolAccountFetcher()

> **new WhirlpoolAccountFetcher**(`connection`, `fetcher`): [`WhirlpoolAccountFetcher`](WhirlpoolAccountFetcher.md)

#### Parameters

• **connection**: `Connection`

• **fetcher**: `AccountFetcher`\<[`WhirlpoolSupportedTypes`](../type-aliases/WhirlpoolSupportedTypes.md), `SimpleAccountFetchOptions`\>

#### Returns

[`WhirlpoolAccountFetcher`](WhirlpoolAccountFetcher.md)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:67](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L67)

## Properties

### connection

> `readonly` **connection**: `Connection`

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:68](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L68)

***

### fetcher

> `readonly` **fetcher**: `AccountFetcher`\<[`WhirlpoolSupportedTypes`](../type-aliases/WhirlpoolSupportedTypes.md), `SimpleAccountFetchOptions`\>

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:69](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L69)

## Methods

### getAccountRentExempt()

> **getAccountRentExempt**(`refresh`): `Promise`\<`number`\>

Fetch and cache the rent exempt value

#### Parameters

• **refresh**: `boolean` = `false`

If true, will always fetch from the network

#### Returns

`Promise`\<`number`\>

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getAccountRentExempt`](../interfaces/WhirlpoolAccountFetcherInterface.md#getaccountrentexempt)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:75](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L75)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getConfig`](../interfaces/WhirlpoolAccountFetcherInterface.md#getconfig)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:181](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L181)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getConfigExtension`](../interfaces/WhirlpoolAccountFetcherInterface.md#getconfigextension)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:206](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L206)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getConfigExtensions`](../interfaces/WhirlpoolAccountFetcherInterface.md#getconfigextensions)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:216](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L216)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getConfigs`](../interfaces/WhirlpoolAccountFetcherInterface.md#getconfigs)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:187](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L187)

***

### getEpoch()

> **getEpoch**(`refresh`): `Promise`\<`number`\>

Fetch and cache the current epoch info

#### Parameters

• **refresh**: `boolean` = `false`

If true, will always fetch from the network

#### Returns

`Promise`\<`number`\>

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getEpoch`](../interfaces/WhirlpoolAccountFetcherInterface.md#getepoch)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:87](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L87)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getFeeTier`](../interfaces/WhirlpoolAccountFetcherInterface.md#getfeetier)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:145](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L145)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getFeeTiers`](../interfaces/WhirlpoolAccountFetcherInterface.md#getfeetiers)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:151](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L151)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getMintInfo`](../interfaces/WhirlpoolAccountFetcherInterface.md#getmintinfo)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:169](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L169)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getMintInfos`](../interfaces/WhirlpoolAccountFetcherInterface.md#getmintinfos)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:175](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L175)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPool`](../interfaces/WhirlpoolAccountFetcherInterface.md#getpool)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:109](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L109)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPools`](../interfaces/WhirlpoolAccountFetcherInterface.md#getpools)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:115](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L115)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPosition`](../interfaces/WhirlpoolAccountFetcherInterface.md#getposition)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:121](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L121)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPositionBundle`](../interfaces/WhirlpoolAccountFetcherInterface.md#getpositionbundle)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:193](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L193)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPositionBundles`](../interfaces/WhirlpoolAccountFetcherInterface.md#getpositionbundles)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:199](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L199)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getPositions`](../interfaces/WhirlpoolAccountFetcherInterface.md#getpositions)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:127](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L127)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTickArray`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettickarray)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:133](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L133)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTickArrays`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettickarrays)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:139](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L139)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTokenBadge`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettokenbadge)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:227](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L227)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTokenBadges`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettokenbadges)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:233](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L233)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTokenInfo`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettokeninfo)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:157](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L157)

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

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`getTokenInfos`](../interfaces/WhirlpoolAccountFetcherInterface.md#gettokeninfos)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:163](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L163)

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

• **now**: `number` = `...`

The current timestamp to use for the cache

#### Returns

`void`

#### Implementation of

[`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md).[`populateCache`](../interfaces/WhirlpoolAccountFetcherInterface.md#populatecache)

#### Defined in

[legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts:240](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/network/public/fetcher/fetcher-impl.ts#L240)
