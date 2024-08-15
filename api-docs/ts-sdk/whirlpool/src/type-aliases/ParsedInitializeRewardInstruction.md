[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeRewardInstruction

# Type Alias: ParsedInitializeRewardInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeRewardInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.funder

> **funder**: `TAccountMetas`\[`1`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`7`\]

### accounts.rewardAuthority

> **rewardAuthority**: `TAccountMetas`\[`0`\]

### accounts.rewardMint

> **rewardMint**: `TAccountMetas`\[`3`\]

### accounts.rewardVault

> **rewardVault**: `TAccountMetas`\[`4`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`6`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`5`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`2`\]

### data

> **data**: [`InitializeRewardInstructionData`](InitializeRewardInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeReward.d.ts:36
