[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializePositionBundleWithMetadataInstruction

# Type Alias: ParsedInitializePositionBundleWithMetadataInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializePositionBundleWithMetadataInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.associatedTokenProgram

> **associatedTokenProgram**: `TAccountMetas`\[`10`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`5`\]

### accounts.metadataProgram

> **metadataProgram**: `TAccountMetas`\[`11`\]

### accounts.metadataUpdateAuth

> **metadataUpdateAuth**: `TAccountMetas`\[`6`\]

### accounts.positionBundle

> **positionBundle**: `TAccountMetas`\[`0`\]

### accounts.positionBundleMetadata

> **positionBundleMetadata**: `TAccountMetas`\[`2`\]

### accounts.positionBundleMint

> **positionBundleMint**: `TAccountMetas`\[`1`\]

### accounts.positionBundleOwner

> **positionBundleOwner**: `TAccountMetas`\[`4`\]

### accounts.positionBundleTokenAccount

> **positionBundleTokenAccount**: `TAccountMetas`\[`3`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`9`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`8`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`7`\]

### data

> **data**: [`InitializePositionBundleWithMetadataInstructionData`](InitializePositionBundleWithMetadataInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundleWithMetadata.d.ts:55
