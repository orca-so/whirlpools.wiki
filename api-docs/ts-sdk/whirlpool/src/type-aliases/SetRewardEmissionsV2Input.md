[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardEmissionsV2Input

# Type Alias: SetRewardEmissionsV2Input\<TAccountWhirlpool, TAccountRewardAuthority, TAccountRewardVault\>

> **SetRewardEmissionsV2Input**\<`TAccountWhirlpool`, `TAccountRewardAuthority`, `TAccountRewardVault`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardAuthority** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

## Type declaration

### emissionsPerSecondX64

> **emissionsPerSecondX64**: [`SetRewardEmissionsV2InstructionDataArgs`](SetRewardEmissionsV2InstructionDataArgs.md)\[`"emissionsPerSecondX64"`\]

### rewardAuthority

> **rewardAuthority**: `TransactionSigner`\<`TAccountRewardAuthority`\>

### rewardIndex

> **rewardIndex**: [`SetRewardEmissionsV2InstructionDataArgs`](SetRewardEmissionsV2InstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardVault

> **rewardVault**: `Address`\<`TAccountRewardVault`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsV2.d.ts:21
