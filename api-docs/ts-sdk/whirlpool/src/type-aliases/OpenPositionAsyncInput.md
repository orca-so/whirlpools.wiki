[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / OpenPositionAsyncInput

# Type Alias: OpenPositionAsyncInput\<TAccountFunder, TAccountOwner, TAccountPosition, TAccountPositionMint, TAccountPositionTokenAccount, TAccountWhirlpool, TAccountTokenProgram, TAccountSystemProgram, TAccountRent, TAccountAssociatedTokenProgram\>

> **OpenPositionAsyncInput**\<`TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>: `object`

## Type Parameters

• **TAccountFunder** *extends* `string` = `string`

• **TAccountOwner** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionMint** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

• **TAccountAssociatedTokenProgram** *extends* `string` = `string`

## Type declaration

### associatedTokenProgram?

> `optional` **associatedTokenProgram**: `Address`\<`TAccountAssociatedTokenProgram`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### owner

> **owner**: `Address`\<`TAccountOwner`\>

### position?

> `optional` **position**: `Address`\<`TAccountPosition`\>

### positionBump

> **positionBump**: [`OpenPositionInstructionDataArgs`](OpenPositionInstructionDataArgs.md)\[`"positionBump"`\]

### positionMint

> **positionMint**: `TransactionSigner`\<`TAccountPositionMint`\>

### positionTokenAccount?

> `optional` **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickLowerIndex

> **tickLowerIndex**: [`OpenPositionInstructionDataArgs`](OpenPositionInstructionDataArgs.md)\[`"tickLowerIndex"`\]

### tickUpperIndex

> **tickUpperIndex**: [`OpenPositionInstructionDataArgs`](OpenPositionInstructionDataArgs.md)\[`"tickUpperIndex"`\]

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPosition.d.ts:30
