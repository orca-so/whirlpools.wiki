[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetRewardEmissionsV2Instruction

# Type Alias: ParsedSetRewardEmissionsV2Instruction\<TProgram, TAccountMetas\>

> **ParsedSetRewardEmissionsV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.rewardAuthority

> **rewardAuthority**: `TAccountMetas`\[`1`\]

### accounts.rewardVault

> **rewardVault**: `TAccountMetas`\[`2`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetRewardEmissionsV2InstructionData`](SetRewardEmissionsV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsV2.d.ts:29
