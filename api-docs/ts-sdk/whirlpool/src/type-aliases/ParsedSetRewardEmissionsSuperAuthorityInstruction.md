[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetRewardEmissionsSuperAuthorityInstruction

# Type Alias: ParsedSetRewardEmissionsSuperAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetRewardEmissionsSuperAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.newRewardEmissionsSuperAuthority

> **newRewardEmissionsSuperAuthority**: `TAccountMetas`\[`2`\]

### accounts.rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetRewardEmissionsSuperAuthorityInstructionData`](SetRewardEmissionsSuperAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsSuperAuthority.d.ts:22
