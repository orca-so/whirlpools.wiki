[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCollectRewardV2Instruction

# Type Alias: ParsedCollectRewardV2Instruction\<TProgram, TAccountMetas\>

> **ParsedCollectRewardV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`8`\]

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`1`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`3`\]

### accounts.rewardMint

> **rewardMint**: `TAccountMetas`\[`5`\]

### accounts.rewardOwnerAccount

> **rewardOwnerAccount**: `TAccountMetas`\[`4`\]

### accounts.rewardTokenProgram

> **rewardTokenProgram**: `TAccountMetas`\[`7`\]

### accounts.rewardVault

> **rewardVault**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`CollectRewardV2InstructionData`](CollectRewardV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectRewardV2.d.ts:42
