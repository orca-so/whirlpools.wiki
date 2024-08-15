[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseTwoHopSwapInstruction

# Function: parseTwoHopSwapInstruction()

> **parseTwoHopSwapInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedTwoHopSwapInstruction`](../type-aliases/ParsedTwoHopSwapInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedTwoHopSwapInstruction`](../type-aliases/ParsedTwoHopSwapInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwap.d.ts:134
