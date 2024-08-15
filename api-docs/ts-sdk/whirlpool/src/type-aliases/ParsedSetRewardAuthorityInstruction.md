[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetRewardAuthorityInstruction

# Type Alias: ParsedSetRewardAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetRewardAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.newRewardAuthority

> **newRewardAuthority**: `TAccountMetas`\[`2`\]

### accounts.rewardAuthority

> **rewardAuthority**: `TAccountMetas`\[`1`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetRewardAuthorityInstructionData`](SetRewardAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthority.d.ts:26
