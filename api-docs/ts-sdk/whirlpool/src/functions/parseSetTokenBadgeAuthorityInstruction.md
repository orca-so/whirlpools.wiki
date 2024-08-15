[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetTokenBadgeAuthorityInstruction

# Function: parseSetTokenBadgeAuthorityInstruction()

> **parseSetTokenBadgeAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetTokenBadgeAuthorityInstruction`](../type-aliases/ParsedSetTokenBadgeAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetTokenBadgeAuthorityInstruction`](../type-aliases/ParsedSetTokenBadgeAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setTokenBadgeAuthority.d.ts:34
