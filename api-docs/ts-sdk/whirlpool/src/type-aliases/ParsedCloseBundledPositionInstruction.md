[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCloseBundledPositionInstruction

# Type Alias: ParsedCloseBundledPositionInstruction\<TProgram, TAccountMetas\>

> **ParsedCloseBundledPositionInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.bundledPosition

> **bundledPosition**: `TAccountMetas`\[`0`\]

### accounts.positionBundle

> **positionBundle**: `TAccountMetas`\[`1`\]

### accounts.positionBundleAuthority

> **positionBundleAuthority**: `TAccountMetas`\[`3`\]

### accounts.positionBundleTokenAccount

> **positionBundleTokenAccount**: `TAccountMetas`\[`2`\]

### accounts.receiver

> **receiver**: `TAccountMetas`\[`4`\]

### data

> **data**: [`CloseBundledPositionInstructionData`](CloseBundledPositionInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/closeBundledPosition.d.ts:30
