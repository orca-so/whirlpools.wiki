[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeRewardV2Instruction

# Type Alias: ParsedInitializeRewardV2Instruction\<TProgram, TAccountMetas\>

> **ParsedInitializeRewardV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.funder

> **funder**: `TAccountMetas`\[`1`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`8`\]

### accounts.rewardAuthority

> **rewardAuthority**: `TAccountMetas`\[`0`\]

### accounts.rewardMint

> **rewardMint**: `TAccountMetas`\[`3`\]

### accounts.rewardTokenBadge

> **rewardTokenBadge**: `TAccountMetas`\[`4`\]

### accounts.rewardTokenProgram

> **rewardTokenProgram**: `TAccountMetas`\[`6`\]

### accounts.rewardVault

> **rewardVault**: `TAccountMetas`\[`5`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`7`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`2`\]

### data

> **data**: [`InitializeRewardV2InstructionData`](InitializeRewardV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeRewardV2.d.ts:38
