[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetConfigExtensionAuthorityInstruction

# Function: parseSetConfigExtensionAuthorityInstruction()

> **parseSetConfigExtensionAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetConfigExtensionAuthorityInstruction`](../type-aliases/ParsedSetConfigExtensionAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetConfigExtensionAuthorityInstruction`](../type-aliases/ParsedSetConfigExtensionAuthorityInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setConfigExtensionAuthority.d.ts:34
