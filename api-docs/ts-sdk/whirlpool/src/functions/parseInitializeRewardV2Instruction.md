[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeRewardV2Instruction

# Function: parseInitializeRewardV2Instruction()

> **parseInitializeRewardV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeRewardV2Instruction`](../type-aliases/ParsedInitializeRewardV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeRewardV2Instruction`](../type-aliases/ParsedInitializeRewardV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeRewardV2.d.ts:53
