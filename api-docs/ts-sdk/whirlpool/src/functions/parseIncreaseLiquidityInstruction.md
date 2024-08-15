[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseIncreaseLiquidityInstruction

# Function: parseIncreaseLiquidityInstruction()

> **parseIncreaseLiquidityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedIncreaseLiquidityInstruction`](../type-aliases/ParsedIncreaseLiquidityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedIncreaseLiquidityInstruction`](../type-aliases/ParsedIncreaseLiquidityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/increaseLiquidity.d.ts:65
