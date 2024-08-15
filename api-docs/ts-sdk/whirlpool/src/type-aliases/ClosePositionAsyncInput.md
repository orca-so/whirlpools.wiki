[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ClosePositionAsyncInput

# Type Alias: ClosePositionAsyncInput\<TAccountPositionAuthority, TAccountReceiver, TAccountPosition, TAccountPositionMint, TAccountPositionTokenAccount, TAccountTokenProgram\>

> **ClosePositionAsyncInput**\<`TAccountPositionAuthority`, `TAccountReceiver`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountTokenProgram`\>: `object`

## Type Parameters

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountReceiver** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionMint** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

## Type declaration

### position?

> `optional` **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionMint

> **positionMint**: `Address`\<`TAccountPositionMint`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### receiver

> **receiver**: `Address`\<`TAccountReceiver`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/closePosition.d.ts:19
