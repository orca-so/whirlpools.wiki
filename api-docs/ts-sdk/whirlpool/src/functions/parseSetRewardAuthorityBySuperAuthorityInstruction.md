[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetRewardAuthorityBySuperAuthorityInstruction

# Function: parseSetRewardAuthorityBySuperAuthorityInstruction()

> **parseSetRewardAuthorityBySuperAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetRewardAuthorityBySuperAuthorityInstruction`](../type-aliases/ParsedSetRewardAuthorityBySuperAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetRewardAuthorityBySuperAuthorityInstruction`](../type-aliases/ParsedSetRewardAuthorityBySuperAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthorityBySuperAuthority.d.ts:38
