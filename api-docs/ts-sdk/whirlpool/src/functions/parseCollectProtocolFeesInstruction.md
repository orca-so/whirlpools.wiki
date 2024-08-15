[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseCollectProtocolFeesInstruction

# Function: parseCollectProtocolFeesInstruction()

> **parseCollectProtocolFeesInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedCollectProtocolFeesInstruction`](../type-aliases/ParsedCollectProtocolFeesInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedCollectProtocolFeesInstruction`](../type-aliases/ParsedCollectProtocolFeesInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFees.d.ts:46
