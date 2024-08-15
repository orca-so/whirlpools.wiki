[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseCollectProtocolFeesV2Instruction

# Function: parseCollectProtocolFeesV2Instruction()

> **parseCollectProtocolFeesV2Instruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedCollectProtocolFeesV2Instruction`](../type-aliases/ParsedCollectProtocolFeesV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedCollectProtocolFeesV2Instruction`](../type-aliases/ParsedCollectProtocolFeesV2Instruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFeesV2.d.ts:63
