[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedOpenPositionWithMetadataInstruction

# Type Alias: ParsedOpenPositionWithMetadataInstruction\<TProgram, TAccountMetas\>

> **ParsedOpenPositionWithMetadataInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.associatedTokenProgram

> **associatedTokenProgram**: `TAccountMetas`\[`10`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`0`\]

### accounts.metadataProgram

> **metadataProgram**: `TAccountMetas`\[`11`\]

### accounts.metadataUpdateAuth

> **metadataUpdateAuth**: `TAccountMetas`\[`12`\]

### accounts.owner

> **owner**: `TAccountMetas`\[`1`\]

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionMetadataAccount

> **positionMetadataAccount**: `TAccountMetas`\[`4`\]

### accounts.positionMint

> **positionMint**: `TAccountMetas`\[`3`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`5`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`9`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`8`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`7`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`6`\]

### data

> **data**: [`OpenPositionWithMetadataInstructionData`](OpenPositionWithMetadataInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPositionWithMetadata.d.ts:75
