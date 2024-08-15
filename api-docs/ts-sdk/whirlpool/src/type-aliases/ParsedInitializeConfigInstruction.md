[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeConfigInstruction

# Type Alias: ParsedInitializeConfigInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeConfigInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.config

> **config**: `TAccountMetas`\[`0`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`1`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`2`\]

### data

> **data**: [`InitializeConfigInstructionData`](InitializeConfigInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfig.d.ts:35
