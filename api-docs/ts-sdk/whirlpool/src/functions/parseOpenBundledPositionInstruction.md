[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseOpenBundledPositionInstruction

# Function: parseOpenBundledPositionInstruction()

> **parseOpenBundledPositionInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedOpenBundledPositionInstruction`](../type-aliases/ParsedOpenBundledPositionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedOpenBundledPositionInstruction`](../type-aliases/ParsedOpenBundledPositionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openBundledPosition.d.ts:56
