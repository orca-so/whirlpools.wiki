[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedDeletePositionBundleInstruction

# Type Alias: ParsedDeletePositionBundleInstruction\<TProgram, TAccountMetas\>

> **ParsedDeletePositionBundleInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.positionBundle

> **positionBundle**: `TAccountMetas`\[`0`\]

### accounts.positionBundleMint

> **positionBundleMint**: `TAccountMetas`\[`1`\]

### accounts.positionBundleOwner

> **positionBundleOwner**: `TAccountMetas`\[`3`\]

### accounts.positionBundleTokenAccount

> **positionBundleTokenAccount**: `TAccountMetas`\[`2`\]

### accounts.receiver

> **receiver**: `TAccountMetas`\[`4`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`5`\]

### data

> **data**: [`DeletePositionBundleInstructionData`](DeletePositionBundleInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/deletePositionBundle.d.ts:28
