[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseIncreaseLiquidityV2Instruction

# Function: parseIncreaseLiquidityV2Instruction()

> **parseIncreaseLiquidityV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedIncreaseLiquidityV2Instruction`](../type-aliases/ParsedIncreaseLiquidityV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedIncreaseLiquidityV2Instruction`](../type-aliases/ParsedIncreaseLiquidityV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/increaseLiquidityV2.d.ts:81
