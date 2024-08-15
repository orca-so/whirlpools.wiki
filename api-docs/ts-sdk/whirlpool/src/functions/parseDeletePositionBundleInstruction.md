[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseDeletePositionBundleInstruction

# Function: parseDeletePositionBundleInstruction()

> **parseDeletePositionBundleInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedDeletePositionBundleInstruction`](../type-aliases/ParsedDeletePositionBundleInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedDeletePositionBundleInstruction`](../type-aliases/ParsedDeletePositionBundleInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/deletePositionBundle.d.ts:40
