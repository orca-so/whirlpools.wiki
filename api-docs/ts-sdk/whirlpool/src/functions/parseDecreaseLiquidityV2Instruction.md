[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseDecreaseLiquidityV2Instruction

# Function: parseDecreaseLiquidityV2Instruction()

> **parseDecreaseLiquidityV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedDecreaseLiquidityV2Instruction`](../type-aliases/ParsedDecreaseLiquidityV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedDecreaseLiquidityV2Instruction`](../type-aliases/ParsedDecreaseLiquidityV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/decreaseLiquidityV2.d.ts:81
