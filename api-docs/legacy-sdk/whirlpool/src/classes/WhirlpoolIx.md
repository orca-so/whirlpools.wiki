[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolIx

# Class: WhirlpoolIx

Instruction builders for the Whirlpools program.

## Constructors

### new WhirlpoolIx()

> **new WhirlpoolIx**(): [`WhirlpoolIx`](WhirlpoolIx.md)

#### Returns

[`WhirlpoolIx`](WhirlpoolIx.md)

## Methods

### closeBundledPositionIx()

> `static` **closeBundledPositionIx**(`program`, `params`): `Instruction`

Close a bundled position in a Whirlpool.

#### Special Errors
`InvalidBundleIndex` - If the provided bundle index is out of bounds.
`ClosePositionNotEmpty` - The provided position account is not empty.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`CloseBundledPositionParams`](../type-aliases/CloseBundledPositionParams.md)

CloseBundledPositionParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:554](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L554)

***

### closePositionIx()

> `static` **closePositionIx**(`program`, `params`): `Instruction`

Close a position in a Whirlpool. Burns the position token in the owner's wallet.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`ClosePositionParams`](../type-aliases/ClosePositionParams.md)

ClosePositionParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:180](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L180)

***

### collectFeesIx()

> `static` **collectFeesIx**(`program`, `params`): `Instruction`

Collect fees accrued for this position.
Call updateFeesAndRewards before this to update the position to the newest accrued values.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`CollectFeesParams`](../type-aliases/CollectFeesParams.md)

CollectFeesParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:262](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L262)

***

### collectFeesV2Ix()

> `static` **collectFeesV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`CollectFeesV2Params`](../type-aliases/CollectFeesV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:563](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L563)

***

### collectProtocolFeesIx()

> `static` **collectProtocolFeesIx**(`program`, `params`): `Instruction`

Collect protocol fees accrued in this Whirlpool.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`CollectProtocolFeesParams`](../type-aliases/CollectProtocolFeesParams.md)

CollectProtocolFeesParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:276](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L276)

***

### collectProtocolFeesV2Ix()

> `static` **collectProtocolFeesV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`CollectProtocolFeesV2Params`](../type-aliases/CollectProtocolFeesV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:570](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L570)

***

### collectRewardIx()

> `static` **collectRewardIx**(`program`, `params`): `Instruction`

Collect rewards accrued for this reward index in a position.
Call updateFeesAndRewards before this to update the position to the newest accrued values.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`CollectRewardParams`](../type-aliases/CollectRewardParams.md)

CollectRewardParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:291](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L291)

***

### collectRewardV2Ix()

> `static` **collectRewardV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`CollectRewardV2Params`](../type-aliases/CollectRewardV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:577](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L577)

***

### decreaseLiquidityIx()

> `static` **decreaseLiquidityIx**(`program`, `params`): `Instruction`

Remove liquidity to a position in the Whirlpool. This call also updates the position's accrued fees and rewards.

#### Special Errors
- `LiquidityZero` - Provided liquidity amount is zero.
- `LiquidityTooHigh` - Provided liquidity exceeds u128::max.
- `TokenMinSubceeded` - The required token to perform this operation subceeds the user defined amount.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`DecreaseLiquidityParams`](../type-aliases/DecreaseLiquidityParams.md)

DecreaseLiquidityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:166](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L166)

***

### decreaseLiquidityV2Ix()

> `static` **decreaseLiquidityV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`DecreaseLiquidityV2Params`](../type-aliases/DecreaseLiquidityV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:584](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L584)

***

### deletePositionBundleIx()

> `static` **deletePositionBundleIx**(`program`, `params`): `Instruction`

Deletes a PositionBundle account.

#### Special Errors
`PositionBundleNotDeletable` - The provided position bundle has open positions.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`DeletePositionBundleParams`](../type-aliases/DeletePositionBundleParams.md)

DeletePositionBundleParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:516](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L516)

***

### deleteTokenBadgeIx()

> `static` **deleteTokenBadgeIx**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`DeleteTokenBadgeParams`](../type-aliases/DeleteTokenBadgeParams.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:660](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L660)

***

### increaseLiquidityIx()

> `static` **increaseLiquidityIx**(`program`, `params`): `Instruction`

Add liquidity to a position in the Whirlpool. This call also updates the position's accrued fees and rewards.

#### Special Errors
`LiquidityZero` - Provided liquidity amount is zero.
`LiquidityTooHigh` - Provided liquidity exceeds u128::max.
`TokenMaxExceeded` - The required token to perform this operation exceeds the user defined amount.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`IncreaseLiquidityParams`](../type-aliases/IncreaseLiquidityParams.md)

IncreaseLiquidityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:147](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L147)

***

### increaseLiquidityV2Ix()

> `static` **increaseLiquidityV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`IncreaseLiquidityV2Params`](../type-aliases/IncreaseLiquidityV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:591](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L591)

***

### initTickArrayIx()

> `static` **initTickArrayIx**(`program`, `params`): `Instruction`

Initializes a TickArray account.

#### Special Errors
 `InvalidStartTick` - if the provided start tick is out of bounds or is not a multiple of TICK_ARRAY_SIZE * tick spacing.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitTickArrayParams`](../type-aliases/InitTickArrayParams.md)

InitTickArrayParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:91](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L91)

***

### initializeConfigExtensionIx()

> `static` **initializeConfigExtensionIx**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`InitConfigExtensionParams`](../type-aliases/InitConfigExtensionParams.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:632](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L632)

***

### initializeConfigIx()

> `static` **initializeConfigIx**(`program`, `params`): `Instruction`

Initializes a WhirlpoolsConfig account that hosts info & authorities
required to govern a set of Whirlpools.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitConfigParams`](../type-aliases/InitConfigParams.md)

InitConfigParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:20](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L20)

***

### initializeFeeTierIx()

> `static` **initializeFeeTierIx**(`program`, `params`): `Instruction`

Initializes a fee tier account usable by Whirlpools in this WhirlpoolsConfig space.

 Special Errors
`FeeRateMaxExceeded` - If the provided default_fee_rate exceeds MAX_FEE_RATE.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitFeeTierParams`](../type-aliases/InitFeeTierParams.md)

InitFeeTierParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:37](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L37)

***

### initializePoolIx()

> `static` **initializePoolIx**(`program`, `params`): `Instruction`

Initializes a tick_array account to represent a tick-range in a Whirlpool.

Special Errors
`InvalidTokenMintOrder` - The order of mints have to be ordered by
`SqrtPriceOutOfBounds` - provided initial_sqrt_price is not between 2^-64 to 2^64

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitPoolParams`](../type-aliases/InitPoolParams.md)

InitPoolParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:55](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L55)

***

### initializePoolV2Ix()

> `static` **initializePoolV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`InitPoolV2Params`](../type-aliases/InitPoolV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:598](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L598)

***

### initializePositionBundleIx()

> `static` **initializePositionBundleIx**(`program`, `params`): `Instruction`

Initializes a PositionBundle account.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitializePositionBundleParams`](../type-aliases/InitializePositionBundleParams.md)

InitializePositionBundleParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:482](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L482)

***

### initializePositionBundleWithMetadataIx()

> `static` **initializePositionBundleWithMetadataIx**(`program`, `params`): `Instruction`

Initializes a PositionBundle account.
Additional Metaplex metadata is appended to identify the token.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitializePositionBundleParams`](../type-aliases/InitializePositionBundleParams.md) & `object`

InitializePositionBundleParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:497](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L497)

***

### initializeRewardIx()

> `static` **initializeRewardIx**(`program`, `params`): `Instruction`

Initialize reward for a Whirlpool. A pool can only support up to a set number of rewards.
The initial emissionsPerSecond is set to 0.

#### Special Errors
- `InvalidRewardIndex` - If the provided reward index doesn't match the lowest uninitialized index in this pool,
                         or exceeds NUM_REWARDS, or all reward slots for this pool has been initialized.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`InitializeRewardParams`](../type-aliases/InitializeRewardParams.md)

InitializeRewardParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:74](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L74)

***

### initializeRewardV2Ix()

> `static` **initializeRewardV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`InitializeRewardV2Params`](../type-aliases/InitializeRewardV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:605](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L605)

***

### initializeTokenBadgeIx()

> `static` **initializeTokenBadgeIx**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`InitializeTokenBadgeParams`](../type-aliases/InitializeTokenBadgeParams.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:653](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L653)

***

### openBundledPositionIx()

> `static` **openBundledPositionIx**(`program`, `params`): `Instruction`

Open a bundled position in a Whirlpool.
No new tokens are issued because the owner of the position bundle becomes the owner of the position.
The position will start off with 0 liquidity.

#### Special Errors
`InvalidBundleIndex` - If the provided bundle index is out of bounds.
`InvalidTickIndex` - If a provided tick is out of bounds, out of order or not a multiple of the tick-spacing in this pool.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`OpenBundledPositionParams`](../type-aliases/OpenBundledPositionParams.md)

OpenBundledPositionParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:536](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L536)

***

### openPositionIx()

> `static` **openPositionIx**(`program`, `params`): `Instruction`

Open a position in a Whirlpool. A unique token will be minted to represent the position in the users wallet.
The position will start off with 0 liquidity.

#### Special Errors
`InvalidTickIndex` - If a provided tick is out of bounds, out of order or not a multiple of the tick-spacing in this pool.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`OpenPositionParams`](../type-aliases/OpenPositionParams.md)

OpenPositionParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:109](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L109)

***

### openPositionWithMetadataIx()

> `static` **openPositionWithMetadataIx**(`program`, `params`): `Instruction`

Open a position in a Whirlpool. A unique token will be minted to represent the position
in the users wallet. Additional Metaplex metadata is appended to identify the token.
The position will start off with 0 liquidity.

#### Special Errors
`InvalidTickIndex` - If a provided tick is out of bounds, out of order or not a multiple of the tick-spacing in this pool.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`OpenPositionParams`](../type-aliases/OpenPositionParams.md) & `object`

OpenPositionParams object and a derived PDA that hosts the position's metadata.

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:128](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L128)

***

### setCollectProtocolFeesAuthorityIx()

> `static` **setCollectProtocolFeesAuthorityIx**(`program`, `params`): `Instruction`

Sets the fee authority to collect protocol fees for a WhirlpoolsConfig.
Only the current collect protocol fee authority has permission to invoke this instruction.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetCollectProtocolFeesAuthorityParams`](../type-aliases/SetCollectProtocolFeesAuthorityParams.md)

SetCollectProtocolFeesAuthorityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:306](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L306)

***

### setConfigExtensionAuthorityIx()

> `static` **setConfigExtensionAuthorityIx**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`SetConfigExtensionAuthorityParams`](../type-aliases/SetConfigExtensionAuthorityParams.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:639](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L639)

***

### setDefaultFeeRateIx()

> `static` **setDefaultFeeRateIx**(`program`, `params`): `Instruction`

Updates a fee tier account with a new default fee rate. The new rate will not retroactively update
initialized pools.

#### Special Errors
- `FeeRateMaxExceeded` - If the provided default_fee_rate exceeds MAX_FEE_RATE.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetDefaultFeeRateParams`](../type-aliases/SetDefaultFeeRateParams.md)

SetDefaultFeeRateParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:324](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L324)

***

### setDefaultProtocolFeeRateIx()

> `static` **setDefaultProtocolFeeRateIx**(`program`, `params`): `Instruction`

Updates a WhirlpoolsConfig with a new default protocol fee rate. The new rate will not retroactively update
initialized pools.

#### Special Errors
- `ProtocolFeeRateMaxExceeded` - If the provided default_protocol_fee_rate exceeds MAX_PROTOCOL_FEE_RATE.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetDefaultProtocolFeeRateParams`](../type-aliases/SetDefaultProtocolFeeRateParams.md)

SetDefaultFeeRateParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:342](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L342)

***

### setFeeAuthorityIx()

> `static` **setFeeAuthorityIx**(`program`, `params`): `Instruction`

Sets the fee authority for a WhirlpoolsConfig.
The fee authority can set the fee & protocol fee rate for individual pools or set the default fee rate for newly minted pools.
Only the current fee authority has permission to invoke this instruction.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetFeeAuthorityParams`](../type-aliases/SetFeeAuthorityParams.md)

SetFeeAuthorityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:358](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L358)

***

### setFeeRateIx()

> `static` **setFeeRateIx**(`program`, `params`): `Instruction`

Sets the fee rate for a Whirlpool.
Only the current fee authority has permission to invoke this instruction.

#### Special Errors
- `FeeRateMaxExceeded` - If the provided fee_rate exceeds MAX_FEE_RATE.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetFeeRateParams`](../type-aliases/SetFeeRateParams.md)

SetFeeRateParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:376](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L376)

***

### setProtocolFeeRateIx()

> `static` **setProtocolFeeRateIx**(`program`, `params`): `Instruction`

Sets the protocol fee rate for a Whirlpool.
Only the current fee authority has permission to invoke this instruction.

#### Special Errors
- `ProtocolFeeRateMaxExceeded` - If the provided default_protocol_fee_rate exceeds MAX_PROTOCOL_FEE_RATE.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetProtocolFeeRateParams`](../type-aliases/SetProtocolFeeRateParams.md)

SetFeeRateParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:394](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L394)

***

### setRewardAuthorityBySuperAuthorityIx()

> `static` **setRewardAuthorityBySuperAuthorityIx**(`program`, `params`): `Instruction`

Set the whirlpool reward authority at the provided `reward_index`.
Only the current reward super authority has permission to invoke this instruction.

#### Special Errors
- `InvalidRewardIndex` - If the provided reward index doesn't match the lowest uninitialized index in this pool,
                         or exceeds NUM_REWARDS.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetRewardAuthorityBySuperAuthorityParams`](../type-aliases/SetRewardAuthorityBySuperAuthorityParams.md)

SetRewardAuthorityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:413](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L413)

***

### setRewardAuthorityIx()

> `static` **setRewardAuthorityIx**(`program`, `params`): `Instruction`

Set the whirlpool reward authority at the provided `reward_index`.
Only the current reward authority for this reward index has permission to invoke this instruction.

#### Special Errors
- `InvalidRewardIndex` - If the provided reward index doesn't match the lowest uninitialized index in this pool,
                         or exceeds NUM_REWARDS.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetRewardAuthorityParams`](../type-aliases/SetRewardAuthorityParams.md)

SetRewardAuthorityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:432](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L432)

***

### setRewardEmissionsIx()

> `static` **setRewardEmissionsIx**(`program`, `params`): `Instruction`

Set the reward emissions for a reward in a Whirlpool.

#### Special Errors
- `RewardVaultAmountInsufficient` - The amount of rewards in the reward vault cannot emit more than a day of desired emissions.
- `InvalidTimestamp` - Provided timestamp is not in order with the previous timestamp.
- `InvalidRewardIndex` - If the provided reward index doesn't match the lowest uninitialized index in this pool,
                         or exceeds NUM_REWARDS.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetRewardEmissionsParams`](../type-aliases/SetRewardEmissionsParams.md)

SetRewardEmissionsParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:452](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L452)

***

### setRewardEmissionsSuperAuthorityIx()

> `static` **setRewardEmissionsSuperAuthorityIx**(`program`, `params`): `Instruction`

Set the whirlpool reward super authority for a WhirlpoolsConfig
Only the current reward super authority has permission to invoke this instruction.
This instruction will not change the authority on any `WhirlpoolRewardInfo` whirlpool rewards.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SetRewardEmissionsSuperAuthorityParams`](../type-aliases/SetRewardEmissionsSuperAuthorityParams.md)

SetRewardEmissionsSuperAuthorityParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:468](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L468)

***

### setRewardEmissionsV2Ix()

> `static` **setRewardEmissionsV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`SetRewardEmissionsV2Params`](../type-aliases/SetRewardEmissionsV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:612](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L612)

***

### setTokenBadgeAuthorityIx()

> `static` **setTokenBadgeAuthorityIx**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`SetTokenBadgeAuthorityParams`](../type-aliases/SetTokenBadgeAuthorityParams.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:646](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L646)

***

### swapIx()

> `static` **swapIx**(`program`, `params`): `Instruction`

Perform a swap in this Whirlpool

#### Special Errors
- `ZeroTradableAmount` - User provided parameter `amount` is 0.
- `InvalidSqrtPriceLimitDirection` - User provided parameter `sqrt_price_limit` does not match the direction of the trade.
- `SqrtPriceOutOfBounds` - User provided parameter `sqrt_price_limit` is over Whirlppool's max/min bounds for sqrt-price.
- `InvalidTickArraySequence` - User provided tick-arrays are not in sequential order required to proceed in this trade direction.
- `TickArraySequenceInvalidIndex` - The swap loop attempted to access an invalid array index during the query of the next initialized tick.
- `TickArrayIndexOutofBounds` - The swap loop attempted to access an invalid array index during tick crossing.
- `LiquidityOverflow` - Liquidity value overflowed 128bits during tick crossing.
- `InvalidTickSpacing` - The swap pool was initialized with tick-spacing of 0.

### Parameters

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`SwapParams`](../type-aliases/SwapParams.md)

[SwapParams](../type-aliases/SwapParams.md)

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:205](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L205)

***

### swapV2Ix()

> `static` **swapV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`SwapV2Params`](../type-aliases/SwapV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:619](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L619)

***

### twoHopSwapIx()

> `static` **twoHopSwapIx**(`program`, `params`): `Instruction`

Perform a two-hop-swap in this Whirlpool

#### Special Errors
- `ZeroTradableAmount` - User provided parameter `amount` is 0.
- `InvalidSqrtPriceLimitDirection` - User provided parameter `sqrt_price_limit` does not match the direction of the trade.
- `SqrtPriceOutOfBounds` - User provided parameter `sqrt_price_limit` is over Whirlppool's max/min bounds for sqrt-price.
- `InvalidTickArraySequence` - User provided tick-arrays are not in sequential order required to proceed in this trade direction.
- `TickArraySequenceInvalidIndex` - The swap loop attempted to access an invalid array index during the query of the next initialized tick.
- `TickArrayIndexOutofBounds` - The swap loop attempted to access an invalid array index during tick crossing.
- `LiquidityOverflow` - Liquidity value overflowed 128bits during tick crossing.
- `InvalidTickSpacing` - The swap pool was initialized with tick-spacing of 0.
- `DuplicateTwoHopPool` - Swaps on the same pool are not allowed.
- `InvalidIntermediaryMint` - The first and second leg of the hops do not share a common token.

### Parameters

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: `TwoHopSwapParams`

TwoHopSwapParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:229](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L229)

***

### twoHopSwapV2Ix()

> `static` **twoHopSwapV2Ix**(`program`, `params`): `Instruction`

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

• **params**: [`TwoHopSwapV2Params`](../type-aliases/TwoHopSwapV2Params.md)

#### Returns

`Instruction`

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:623](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L623)

***

### updateFeesAndRewardsIx()

> `static` **updateFeesAndRewardsIx**(`program`, `params`): `Instruction`

Update the accrued fees and rewards for a position.

#### Special Errors
`TickNotFound` - Provided tick array account does not contain the tick for this position.
`LiquidityZero` - Position has zero liquidity and therefore already has the most updated fees and reward values.

#### Parameters

• **program**: `Program`\<`Whirlpool`\>

program object containing services required to generate the instruction

• **params**: [`UpdateFeesAndRewardsParams`](../type-aliases/UpdateFeesAndRewardsParams.md)

UpdateFeesAndRewardsParams object

#### Returns

`Instruction`

- Instruction to perform the action.

#### Defined in

[legacy-sdk/whirlpool/src/ix.ts:247](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/ix.ts#L247)
