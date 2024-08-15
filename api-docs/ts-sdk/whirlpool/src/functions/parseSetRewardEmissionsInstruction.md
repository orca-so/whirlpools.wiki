[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetRewardEmissionsInstruction

# Function: parseSetRewardEmissionsInstruction()

> **parseSetRewardEmissionsInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetRewardEmissionsInstruction`](../type-aliases/ParsedSetRewardEmissionsInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetRewardEmissionsInstruction`](../type-aliases/ParsedSetRewardEmissionsInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissions.d.ts:38
