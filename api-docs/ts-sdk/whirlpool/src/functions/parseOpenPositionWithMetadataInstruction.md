[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseOpenPositionWithMetadataInstruction

# Function: parseOpenPositionWithMetadataInstruction()

> **parseOpenPositionWithMetadataInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedOpenPositionWithMetadataInstruction`](../type-aliases/ParsedOpenPositionWithMetadataInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedOpenPositionWithMetadataInstruction`](../type-aliases/ParsedOpenPositionWithMetadataInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPositionWithMetadata.d.ts:94
