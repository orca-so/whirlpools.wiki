[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / parseSetDefaultProtocolFeeRateInstruction

# Function: parseSetDefaultProtocolFeeRateInstruction()

> **parseSetDefaultProtocolFeeRateInstruction**\<`TProgram`, `TAccountMetas`\>(`instruction`): [`ParsedSetDefaultProtocolFeeRateInstruction`](../type-aliases/ParsedSetDefaultProtocolFeeRateInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Type Parameters

• **TProgram** *extends* `string`

• **TAccountMetas** *extends* readonly `IAccountMeta`\<`string`\>[]

## Parameters

• **instruction**: `IInstruction`\<`TProgram`, readonly (`IAccountMeta`\<`string`\> \| `IAccountLookupMeta`\<`string`, `string`\>)[]\> & `IInstructionWithAccounts`\<`TAccountMetas`\> & `IInstructionWithData`\<`Uint8Array`\>

## Returns

[`ParsedSetDefaultProtocolFeeRateInstruction`](../type-aliases/ParsedSetDefaultProtocolFeeRateInstruction.md)\<`TProgram`, `TAccountMetas`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultProtocolFeeRate.d.ts:32
