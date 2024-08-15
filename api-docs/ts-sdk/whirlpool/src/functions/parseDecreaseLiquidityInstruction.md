[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseDecreaseLiquidityInstruction

# Function: parseDecreaseLiquidityInstruction()

> **parseDecreaseLiquidityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedDecreaseLiquidityInstruction`](../type-aliases/ParsedDecreaseLiquidityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedDecreaseLiquidityInstruction`](../type-aliases/ParsedDecreaseLiquidityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/decreaseLiquidity.d.ts:65
