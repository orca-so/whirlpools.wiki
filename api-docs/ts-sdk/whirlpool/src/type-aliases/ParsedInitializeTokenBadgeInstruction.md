[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeTokenBadgeInstruction

# Type Alias: ParsedInitializeTokenBadgeInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeTokenBadgeInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.funder

> **funder**: `TAccountMetas`\[`5`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`6`\]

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

> **data**: [`InitializeTokenBadgeInstructionData`](InitializeTokenBadgeInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTokenBadge.d.ts:40
