[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseInitializePositionBundleWithMetadataInstruction

# Function: parseInitializePositionBundleWithMetadataInstruction()

> **parseInitializePositionBundleWithMetadataInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedInitializePositionBundleWithMetadataInstruction`](../type-aliases/ParsedInitializePositionBundleWithMetadataInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedInitializePositionBundleWithMetadataInstruction`](../type-aliases/ParsedInitializePositionBundleWithMetadataInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundleWithMetadata.d.ts:73
