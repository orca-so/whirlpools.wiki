[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeTickArrayInstruction

# Type Alias: ParsedInitializeTickArrayInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeTickArrayInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.funder

> **funder**: `TAccountMetas`\[`1`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`3`\]

### accounts.tickArray

> **tickArray**: `TAccountMetas`\[`2`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`InitializeTickArrayInstructionData`](InitializeTickArrayInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTickArray.d.ts:36
