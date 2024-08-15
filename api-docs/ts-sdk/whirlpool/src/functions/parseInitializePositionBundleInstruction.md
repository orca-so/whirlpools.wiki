[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializePositionBundleInstruction

# Function: parseInitializePositionBundleInstruction()

> **parseInitializePositionBundleInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializePositionBundleInstruction`](../type-aliases/ParsedInitializePositionBundleInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializePositionBundleInstruction`](../type-aliases/ParsedInitializePositionBundleInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundle.d.ts:61
