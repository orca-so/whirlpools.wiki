[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeTickArrayInput

# Type Alias: InitializeTickArrayInput\<TAccountWhirlpool, TAccountFunder, TAccountTickArray, TAccountSystemProgram\>

> **InitializeTickArrayInput**\<`TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountTickArray** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

## Type declaration

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### startTickIndex

> **startTickIndex**: [`InitializeTickArrayInstructionDataArgs`](InitializeTickArrayInstructionDataArgs.md)\[`"startTickIndex"`\]

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickArray

> **tickArray**: `Address`\<`TAccountTickArray`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTickArray.d.ts:28
