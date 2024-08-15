[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetRewardEmissionsV2Instruction

# Function: parseSetRewardEmissionsV2Instruction()

> **parseSetRewardEmissionsV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetRewardEmissionsV2Instruction`](../type-aliases/ParsedSetRewardEmissionsV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetRewardEmissionsV2Instruction`](../type-aliases/ParsedSetRewardEmissionsV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsV2.d.ts:38
