[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedOpenBundledPositionInstruction

# Type Alias: ParsedOpenBundledPositionInstruction\<TProgram, TAccountMetas\>

> **ParsedOpenBundledPositionInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.bundledPosition

> **bundledPosition**: `TAccountMetas`\[`0`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`5`\]

### accounts.positionBundle

> **positionBundle**: `TAccountMetas`\[`1`\]

### accounts.positionBundleAuthority

> **positionBundleAuthority**: `TAccountMetas`\[`3`\]

### accounts.positionBundleTokenAccount

> **positionBundleTokenAccount**: `TAccountMetas`\[`2`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`7`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`4`\]

### data

> **data**: [`OpenBundledPositionInstructionData`](OpenBundledPositionInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openBundledPosition.d.ts:42
