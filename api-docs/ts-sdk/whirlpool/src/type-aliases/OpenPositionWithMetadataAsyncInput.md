[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / OpenPositionWithMetadataAsyncInput

# Type Alias: OpenPositionWithMetadataAsyncInput\<TAccountFunder, TAccountOwner, TAccountPosition, TAccountPositionMint, TAccountPositionMetadataAccount, TAccountPositionTokenAccount, TAccountWhirlpool, TAccountTokenProgram, TAccountSystemProgram, TAccountRent, TAccountAssociatedTokenProgram, TAccountMetadataProgram, TAccountMetadataUpdateAuth\>

> **OpenPositionWithMetadataAsyncInput**\<`TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionMetadataAccount`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`, `TAccountMetadataProgram`, `TAccountMetadataUpdateAuth`\>: `object`

## Type Parameters

• **TAccountFunder** *extends* `string` = `string`

• **TAccountOwner** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionMint** *extends* `string` = `string`

• **TAccountPositionMetadataAccount** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

• **TAccountAssociatedTokenProgram** *extends* `string` = `string`

• **TAccountMetadataProgram** *extends* `string` = `string`

• **TAccountMetadataUpdateAuth** *extends* `string` = `string`

## Type declaration

### associatedTokenProgram?

> `optional` **associatedTokenProgram**: `Address`\<`TAccountAssociatedTokenProgram`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### metadataBump

> **metadataBump**: [`OpenPositionWithMetadataInstructionDataArgs`](OpenPositionWithMetadataInstructionDataArgs.md)\[`"metadataBump"`\]

### metadataProgram?

> `optional` **metadataProgram**: `Address`\<`TAccountMetadataProgram`\>

### metadataUpdateAuth?

> `optional` **metadataUpdateAuth**: `Address`\<`TAccountMetadataUpdateAuth`\>

### owner

> **owner**: `Address`\<`TAccountOwner`\>

### position?

> `optional` **position**: `Address`\<`TAccountPosition`\>

### positionBump

> **positionBump**: [`OpenPositionWithMetadataInstructionDataArgs`](OpenPositionWithMetadataInstructionDataArgs.md)\[`"positionBump"`\]

### positionMetadataAccount

> **positionMetadataAccount**: `Address`\<`TAccountPositionMetadataAccount`\>

### positionMint

> **positionMint**: `TransactionSigner`\<`TAccountPositionMint`\>

### positionTokenAccount?

> `optional` **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickLowerIndex

> **tickLowerIndex**: [`OpenPositionWithMetadataInstructionDataArgs`](OpenPositionWithMetadataInstructionDataArgs.md)\[`"tickLowerIndex"`\]

### tickUpperIndex

> **tickUpperIndex**: [`OpenPositionWithMetadataInstructionDataArgs`](OpenPositionWithMetadataInstructionDataArgs.md)\[`"tickUpperIndex"`\]

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPositionWithMetadata.d.ts:35
