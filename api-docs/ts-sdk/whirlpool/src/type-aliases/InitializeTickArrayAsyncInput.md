[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeTickArrayAsyncInput

# Type Alias: InitializeTickArrayAsyncInput\<TAccountWhirlpool, TAccountFunder, TAccountTickArray, TAccountSystemProgram\>

> **InitializeTickArrayAsyncInput**\<`TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>: `object`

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

### tickArray?

> `optional` **tickArray**: `Address`\<`TAccountTickArray`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTickArray.d.ts:20
