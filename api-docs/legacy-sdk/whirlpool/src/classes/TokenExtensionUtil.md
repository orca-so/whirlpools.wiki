[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TokenExtensionUtil

# Class: TokenExtensionUtil

## Constructors

### new TokenExtensionUtil()

> **new TokenExtensionUtil**(): [`TokenExtensionUtil`](TokenExtensionUtil.md)

#### Returns

[`TokenExtensionUtil`](TokenExtensionUtil.md)

## Methods

### buildTokenExtensionContext()

> `static` **buildTokenExtensionContext**(`fetcher`, `whirlpoolData`, `opts`?): `Promise`\<[`TokenExtensionContext`](../type-aliases/TokenExtensionContext.md)\>

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **whirlpoolData**: [`WhirlpoolData`](../type-aliases/WhirlpoolData.md)

• **opts?**: `SimpleAccountFetchOptions`

#### Returns

`Promise`\<[`TokenExtensionContext`](../type-aliases/TokenExtensionContext.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:110](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L110)

***

### buildTokenExtensionContextForPool()

> `static` **buildTokenExtensionContextForPool**(`fetcher`, `tokenMintA`, `tokenMintB`, `opts`?): `Promise`\<[`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)\>

#### Parameters

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **tokenMintA**: `PublicKey`

• **tokenMintB**: `PublicKey`

• **opts?**: `SimpleAccountFetchOptions`

#### Returns

`Promise`\<[`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)\>

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:147](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L147)

***

### calculateTransferFeeExcludedAmount()

> `static` **calculateTransferFeeExcludedAmount**(`transferFeeIncludedAmount`, `tokenInfo`, `currentEpoch`): [`TransferFeeExcludedAmount`](../type-aliases/TransferFeeExcludedAmount.md)

#### Parameters

• **transferFeeIncludedAmount**: `BN`

• **tokenInfo**: `MintWithTokenProgram`

• **currentEpoch**: `number`

#### Returns

[`TransferFeeExcludedAmount`](../type-aliases/TransferFeeExcludedAmount.md)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:93](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L93)

***

### calculateTransferFeeIncludedAmount()

> `static` **calculateTransferFeeIncludedAmount**(`transferFeeExcludedAmount`, `tokenInfo`, `currentEpoch`): [`TransferFeeIncludedAmount`](../type-aliases/TransferFeeIncludedAmount.md)

#### Parameters

• **transferFeeExcludedAmount**: `BN`

• **tokenInfo**: `MintWithTokenProgram`

• **currentEpoch**: `number`

#### Returns

[`TransferFeeIncludedAmount`](../type-aliases/TransferFeeIncludedAmount.md)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:76](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L76)

***

### getExtraAccountMetasForTransferHook()

> `static` **getExtraAccountMetasForTransferHook**(`connection`, `tokenMintWithProgram`, `source`, `destination`, `owner`): `Promise`\<`undefined` \| `AccountMeta`[]\>

#### Parameters

• **connection**: `Connection`

• **tokenMintWithProgram**: `MintWithTokenProgram`

• **source**: `PublicKey`

• **destination**: `PublicKey`

• **owner**: `PublicKey`

#### Returns

`Promise`\<`undefined` \| `AccountMeta`[]\>

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:167](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L167)

***

### getExtraAccountMetasForTransferHookForPool()

> `static` **getExtraAccountMetasForTransferHookForPool**(`connection`, `tokenExtensionCtx`, `sourceA`, `destinationA`, `ownerA`, `sourceB`, `destinationB`, `ownerB`): `Promise`\<`object`\>

#### Parameters

• **connection**: `Connection`

• **tokenExtensionCtx**: [`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)

• **sourceA**: `PublicKey`

• **destinationA**: `PublicKey`

• **ownerA**: `PublicKey`

• **sourceB**: `PublicKey`

• **destinationB**: `PublicKey`

• **ownerB**: `PublicKey`

#### Returns

`Promise`\<`object`\>

##### tokenTransferHookAccountsA

> **tokenTransferHookAccountsA**: `undefined` \| `AccountMeta`[]

##### tokenTransferHookAccountsB

> **tokenTransferHookAccountsB**: `undefined` \| `AccountMeta`[]

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:209](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L209)

***

### isV2IxRequiredPool()

> `static` **isV2IxRequiredPool**(`tokenExtensionCtx`): `boolean`

#### Parameters

• **tokenExtensionCtx**: [`TokenExtensionContextForPool`](../type-aliases/TokenExtensionContextForPool.md)

#### Returns

`boolean`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:246](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L246)

***

### isV2IxRequiredReward()

> `static` **isV2IxRequiredReward**(`tokenExtensionCtx`, `rewardIndex`): `boolean`

#### Parameters

• **tokenExtensionCtx**: [`TokenExtensionContextForReward`](../type-aliases/TokenExtensionContextForReward.md)

• **rewardIndex**: `number`

#### Returns

`boolean`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts:259](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/token-extension-util.ts#L259)
