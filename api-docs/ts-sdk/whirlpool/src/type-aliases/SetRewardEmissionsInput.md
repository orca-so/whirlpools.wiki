[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardEmissionsInput

# Type Alias: SetRewardEmissionsInput\<TAccountWhirlpool, TAccountRewardAuthority, TAccountRewardVault\>

> **SetRewardEmissionsInput**\<`TAccountWhirlpool`, `TAccountRewardAuthority`, `TAccountRewardVault`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardAuthority** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

## Type declaration

### emissionsPerSecondX64

> **emissionsPerSecondX64**: [`SetRewardEmissionsInstructionDataArgs`](SetRewardEmissionsInstructionDataArgs.md)\[`"emissionsPerSecondX64"`\]

### rewardAuthority

> **rewardAuthority**: `TransactionSigner`\<`TAccountRewardAuthority`\>

### rewardIndex

> **rewardIndex**: [`SetRewardEmissionsInstructionDataArgs`](SetRewardEmissionsInstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardVault

> **rewardVault**: `Address`\<`TAccountRewardVault`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissions.d.ts:21
