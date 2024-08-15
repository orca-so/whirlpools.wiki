[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedClosePositionInstruction

# Type Alias: ParsedClosePositionInstruction\<TProgram, TAccountMetas\>

> **ParsedClosePositionInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`0`\]

### accounts.positionMint

> **positionMint**: `TAccountMetas`\[`3`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`4`\]

### accounts.receiver

> **receiver**: `TAccountMetas`\[`1`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`5`\]

### data

> **data**: [`ClosePositionInstructionData`](ClosePositionInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/closePosition.d.ts:37
