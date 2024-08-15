[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseUpdateFeesAndRewardsInstruction

# Function: parseUpdateFeesAndRewardsInstruction()

> **parseUpdateFeesAndRewardsInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedUpdateFeesAndRewardsInstruction`](../type-aliases/ParsedUpdateFeesAndRewardsInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedUpdateFeesAndRewardsInstruction`](../type-aliases/ParsedUpdateFeesAndRewardsInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/updateFeesAndRewards.d.ts:34
