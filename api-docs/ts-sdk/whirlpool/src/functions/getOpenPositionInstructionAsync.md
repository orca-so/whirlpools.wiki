[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getOpenPositionInstructionAsync

# Function: getOpenPositionInstructionAsync()

> **getOpenPositionInstructionAsync**\<`TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>(`input`): `Promise`\<[`OpenPositionInstruction`](../type-aliases/OpenPositionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>\>

## Type Parameters

• **TAccountFunder** *extends* `string`

• **TAccountOwner** *extends* `string`

• **TAccountPosition** *extends* `string`

• **TAccountPositionMint** *extends* `string`

• **TAccountPositionTokenAccount** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

• **TAccountRent** *extends* `string`

• **TAccountAssociatedTokenProgram** *extends* `string`

## Parameters

• **input**: [`OpenPositionAsyncInput`](../type-aliases/OpenPositionAsyncInput.md)\<`TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>

## Returns

`Promise`\<[`OpenPositionInstruction`](../type-aliases/OpenPositionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/openPosition.d.ts:45
