[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedUpdateFeesAndRewardsInstruction

# Type Alias: ParsedUpdateFeesAndRewardsInstruction\<TProgram, TAccountMetas\>

> **ParsedUpdateFeesAndRewardsInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.position

> **position**: `TAccountMetas`\[`1`\]

### accounts.tickArrayLower

> **tickArrayLower**: `TAccountMetas`\[`2`\]

### accounts.tickArrayUpper

> **tickArrayUpper**: `TAccountMetas`\[`3`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`UpdateFeesAndRewardsInstructionData`](UpdateFeesAndRewardsInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/updateFeesAndRewards.d.ts:24
