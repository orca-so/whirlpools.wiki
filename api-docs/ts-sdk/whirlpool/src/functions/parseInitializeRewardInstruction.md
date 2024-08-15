[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeRewardInstruction

# Function: parseInitializeRewardInstruction()

> **parseInitializeRewardInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeRewardInstruction`](../type-aliases/ParsedInitializeRewardInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeRewardInstruction`](../type-aliases/ParsedInitializeRewardInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeReward.d.ts:50
