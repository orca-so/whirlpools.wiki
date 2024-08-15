[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getClosePositionInstructionAsync

# Function: getClosePositionInstructionAsync()

> **getClosePositionInstructionAsync**\<`TAccountPositionAuthority`, `TAccountReceiver`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountTokenProgram`\>(`input`): `Promise`\<[`ClosePositionInstruction`](../type-aliases/ClosePositionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountPositionAuthority`, `TAccountReceiver`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountTokenProgram`\>\>

## Type Parameters

• **TAccountPositionAuthority** *extends* `string`

• **TAccountReceiver** *extends* `string`

• **TAccountPosition** *extends* `string`

• **TAccountPositionMint** *extends* `string`

• **TAccountPositionTokenAccount** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

## Parameters

• **input**: [`ClosePositionAsyncInput`](../type-aliases/ClosePositionAsyncInput.md)\<`TAccountPositionAuthority`, `TAccountReceiver`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountTokenProgram`\>

## Returns

`Promise`\<[`ClosePositionInstruction`](../type-aliases/ClosePositionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountPositionAuthority`, `TAccountReceiver`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountTokenProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/closePosition.d.ts:27
