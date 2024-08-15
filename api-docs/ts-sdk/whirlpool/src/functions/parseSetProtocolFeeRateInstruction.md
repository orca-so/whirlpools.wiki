[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetProtocolFeeRateInstruction

# Function: parseSetProtocolFeeRateInstruction()

> **parseSetProtocolFeeRateInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetProtocolFeeRateInstruction`](../type-aliases/ParsedSetProtocolFeeRateInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetProtocolFeeRateInstruction`](../type-aliases/ParsedSetProtocolFeeRateInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setProtocolFeeRate.d.ts:35
