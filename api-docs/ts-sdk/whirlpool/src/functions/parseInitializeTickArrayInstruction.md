[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeTickArrayInstruction

# Function: parseInitializeTickArrayInstruction()

> **parseInitializeTickArrayInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeTickArrayInstruction`](../type-aliases/ParsedInitializeTickArrayInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeTickArrayInstruction`](../type-aliases/ParsedInitializeTickArrayInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTickArray.d.ts:46
