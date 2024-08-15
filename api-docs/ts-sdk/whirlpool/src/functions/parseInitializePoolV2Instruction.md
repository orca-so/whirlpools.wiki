[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializePoolV2Instruction

# Function: parseInitializePoolV2Instruction()

> **parseInitializePoolV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializePoolV2Instruction`](../type-aliases/ParsedInitializePoolV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializePoolV2Instruction`](../type-aliases/ParsedInitializePoolV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePoolV2.d.ts:90
