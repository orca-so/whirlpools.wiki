[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedDeleteTokenBadgeInstruction

# Type Alias: ParsedDeleteTokenBadgeInstruction\<TProgram, TAccountMetas\>

> **ParsedDeleteTokenBadgeInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.receiver

> **receiver**: `TAccountMetas`\[`5`\]

### accounts.tokenBadge

> **tokenBadge**: `TAccountMetas`\[`4`\]

### accounts.tokenBadgeAuthority

> **tokenBadgeAuthority**: `TAccountMetas`\[`2`\]

### accounts.tokenMint

> **tokenMint**: `TAccountMetas`\[`3`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### accounts.whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `TAccountMetas`\[`1`\]

### data

> **data**: [`DeleteTokenBadgeInstructionData`](DeleteTokenBadgeInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/deleteTokenBadge.d.ts:37
