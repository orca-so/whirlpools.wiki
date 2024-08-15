[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeFeeTierInstruction

# Function: parseInitializeFeeTierInstruction()

> **parseInitializeFeeTierInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeFeeTierInstruction`](../type-aliases/ParsedInitializeFeeTierInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeFeeTierInstruction`](../type-aliases/ParsedInitializeFeeTierInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeFeeTier.d.ts:54
