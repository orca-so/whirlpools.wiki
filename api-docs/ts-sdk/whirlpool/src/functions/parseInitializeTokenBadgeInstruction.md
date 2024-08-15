[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeTokenBadgeInstruction

# Function: parseInitializeTokenBadgeInstruction()

> **parseInitializeTokenBadgeInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeTokenBadgeInstruction`](../type-aliases/ParsedInitializeTokenBadgeInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeTokenBadgeInstruction`](../type-aliases/ParsedInitializeTokenBadgeInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTokenBadge.d.ts:53
