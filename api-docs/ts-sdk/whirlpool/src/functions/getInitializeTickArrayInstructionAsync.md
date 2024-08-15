[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializeTickArrayInstructionAsync

# Function: getInitializeTickArrayInstructionAsync()

> **getInitializeTickArrayInstructionAsync**\<`TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>(`input`): `Promise`\<[`InitializeTickArrayInstruction`](../type-aliases/InitializeTickArrayInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>\>

## Type Parameters

• **TAccountWhirlpool** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountTickArray** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

## Parameters

• **input**: [`InitializeTickArrayAsyncInput`](../type-aliases/InitializeTickArrayAsyncInput.md)\<`TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>

## Returns

`Promise`\<[`InitializeTickArrayInstruction`](../type-aliases/InitializeTickArrayInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpool`, `TAccountFunder`, `TAccountTickArray`, `TAccountSystemProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTickArray.d.ts:27
