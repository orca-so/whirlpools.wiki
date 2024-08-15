[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseTwoHopSwapV2Instruction

# Function: parseTwoHopSwapV2Instruction()

> **parseTwoHopSwapV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedTwoHopSwapV2Instruction`](../type-aliases/ParsedTwoHopSwapV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedTwoHopSwapV2Instruction`](../type-aliases/ParsedTwoHopSwapV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwapV2.d.ts:155
