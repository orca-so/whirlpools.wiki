[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PDAUtil

# Class: PDAUtil

## Other

### new PDAUtil()

> **new PDAUtil**(): [`PDAUtil`](PDAUtil.md)

#### Returns

[`PDAUtil`](PDAUtil.md)

***

### getTickArrayFromSqrtPrice()

> `static` **getTickArrayFromSqrtPrice**(`sqrtPriceX64`, `tickSpacing`, `whirlpool`, `programId`, `tickArrayOffset`): `PDA`

#### Parameters

• **sqrtPriceX64**: `BN`

• **tickSpacing**: `number`

• **whirlpool**: `PublicKey`

• **programId**: `PublicKey`

• **tickArrayOffset**: `number` = `0`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:132](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L132)

***

### getTickArrayFromTickIndex()

> `static` **getTickArrayFromTickIndex**(`tickIndex`, `tickSpacing`, `whirlpool`, `programId`, `tickArrayOffset`): `PDA`

Get the PDA of the tick array containing tickIndex.
tickArrayOffset can be used to get neighboring tick arrays.

#### Parameters

• **tickIndex**: `number`

• **tickSpacing**: `number`

• **whirlpool**: `PublicKey`

• **programId**: `PublicKey`

• **tickArrayOffset**: `number` = `0`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:113](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L113)

***

### getWhirlpool()

> `static` **getWhirlpool**(`programId`, `whirlpoolsConfigKey`, `tokenMintAKey`, `tokenMintBKey`, `tickSpacing`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolsConfigKey**: `PublicKey`

• **tokenMintAKey**: `PublicKey`

• **tokenMintBKey**: `PublicKey`

• **tickSpacing**: `number`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:32](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L32)

## Program Derived Addresses

### getBundledPosition()

> `static` **getBundledPosition**(`programId`, `positionBundleMintKey`, `bundleIndex`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **positionBundleMintKey**: `PublicKey`

• **bundleIndex**: `number`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:191](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L191)

***

### getConfigExtension()

> `static` **getConfigExtension**(`programId`, `whirlpoolsConfigAddress`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolsConfigAddress**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:244](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L244)

***

### getFeeTier()

> `static` **getFeeTier**(`programId`, `whirlpoolsConfigAddress`, `tickSpacing`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolsConfigAddress**: `PublicKey`

• **tickSpacing**: `number`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:156](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L156)

***

### getOracle()

> `static` **getOracle**(`programId`, `whirlpoolAddress`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolAddress**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:177](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L177)

***

### getPosition()

> `static` **getPosition**(`programId`, `positionMintKey`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **positionMintKey**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:57](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L57)

***

### getPositionBundle()

> `static` **getPositionBundle**(`programId`, `positionBundleMintKey`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **positionBundleMintKey**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:212](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L212)

***

### getPositionBundleMetadata()

> `static` **getPositionBundleMetadata**(`positionBundleMintKey`): `PDA`

#### Parameters

• **positionBundleMintKey**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:227](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L227)

***

### getPositionMetadata()

> `static` **getPositionMetadata**(`positionMintKey`): `PDA`

#### Parameters

• **positionMintKey**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:69](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L69)

***

### getTickArray()

> `static` **getTickArray**(`programId`, `whirlpoolAddress`, `startTick`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolAddress**: `PublicKey`

• **startTick**: `number`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:87](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L87)

***

### getTokenBadge()

> `static` **getTokenBadge**(`programId`, `whirlpoolsConfigAddress`, `tokenMintKey`): `PDA`

#### Parameters

• **programId**: `PublicKey`

• **whirlpoolsConfigAddress**: `PublicKey`

• **tokenMintKey**: `PublicKey`

#### Returns

`PDA`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/pda-utils.ts:264](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/pda-utils.ts#L264)
