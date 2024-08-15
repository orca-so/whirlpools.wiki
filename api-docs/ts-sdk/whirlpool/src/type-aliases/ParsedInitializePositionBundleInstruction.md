[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializePositionBundleInstruction

# Type Alias: ParsedInitializePositionBundleInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializePositionBundleInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.associatedTokenProgram

> **associatedTokenProgram**: `TAccountMetas`\[`8`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`4`\]

### accounts.positionBundle

> **positionBundle**: `TAccountMetas`\[`0`\]

### accounts.positionBundleMint

> **positionBundleMint**: `TAccountMetas`\[`1`\]

### accounts.positionBundleOwner

> **positionBundleOwner**: `TAccountMetas`\[`3`\]

### accounts.positionBundleTokenAccount

> **positionBundleTokenAccount**: `TAccountMetas`\[`2`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`7`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`6`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`5`\]

### data

> **data**: [`InitializePositionBundleInstructionData`](InitializePositionBundleInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundle.d.ts:46
