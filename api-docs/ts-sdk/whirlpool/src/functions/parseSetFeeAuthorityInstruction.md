[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetFeeAuthorityInstruction

# Function: parseSetFeeAuthorityInstruction()

> **parseSetFeeAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetFeeAuthorityInstruction`](../type-aliases/ParsedSetFeeAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetFeeAuthorityInstruction`](../type-aliases/ParsedSetFeeAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setFeeAuthority.d.ts:31
