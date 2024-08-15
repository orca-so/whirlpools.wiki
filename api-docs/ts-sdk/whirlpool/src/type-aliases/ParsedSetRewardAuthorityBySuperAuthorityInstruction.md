[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetRewardAuthorityBySuperAuthorityInstruction

# Type Alias: ParsedSetRewardAuthorityBySuperAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetRewardAuthorityBySuperAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.newRewardAuthority

> **newRewardAuthority**: `TAccountMetas`\[`3`\]

### accounts.rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `TAccountMetas`\[`2`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetRewardAuthorityBySuperAuthorityInstructionData`](SetRewardAuthorityBySuperAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthorityBySuperAuthority.d.ts:28
