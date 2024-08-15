[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedOpenPositionInstruction

# Type Alias: ParsedOpenPositionInstruction\<TProgram, TAccountMetas\>

> **ParsedOpenPositionInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.associatedTokenProgram

> **associatedTokenProgram**: `TAccountMetas`\[`9`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`0`\]

### accounts.owner

> **owner**: `TAccountMetas`\[`1`\]

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionMint

> **positionMint**: `TAccountMetas`\[`3`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`4`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`8`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`7`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`5`\]

### data

> **data**: [`OpenPositionInstructionData`](OpenPositionInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPosition.d.ts:62
