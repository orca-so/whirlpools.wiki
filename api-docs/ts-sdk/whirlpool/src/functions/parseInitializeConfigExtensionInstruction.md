[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializeConfigExtensionInstruction

# Function: parseInitializeConfigExtensionInstruction()

> **parseInitializeConfigExtensionInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializeConfigExtensionInstruction`](../type-aliases/ParsedInitializeConfigExtensionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializeConfigExtensionInstruction`](../type-aliases/ParsedInitializeConfigExtensionInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfigExtension.d.ts:45
