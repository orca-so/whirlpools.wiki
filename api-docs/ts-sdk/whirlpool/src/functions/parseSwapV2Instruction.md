[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSwapV2Instruction

# Function: parseSwapV2Instruction()

> **parseSwapV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSwapV2Instruction`](../type-aliases/ParsedSwapV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSwapV2Instruction`](../type-aliases/ParsedSwapV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swapV2.d.ts:111
