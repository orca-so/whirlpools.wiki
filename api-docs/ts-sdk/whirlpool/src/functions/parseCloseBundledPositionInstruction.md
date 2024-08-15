[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseCloseBundledPositionInstruction

# Function: parseCloseBundledPositionInstruction()

> **parseCloseBundledPositionInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedCloseBundledPositionInstruction`](../type-aliases/ParsedCloseBundledPositionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedCloseBundledPositionInstruction`](../type-aliases/ParsedCloseBundledPositionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/closeBundledPosition.d.ts:41
