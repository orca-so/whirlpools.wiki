[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / OpenPositionInstruction

# Type Alias: OpenPositionInstruction\<TProgram, TAccountFunder, TAccountOwner, TAccountPosition, TAccountPositionMint, TAccountPositionTokenAccount, TAccountWhirlpool, TAccountTokenProgram, TAccountSystemProgram, TAccountRent, TAccountAssociatedTokenProgram, TRemainingAccounts\>

> **OpenPositionInstruction**\<`TProgram`, `TAccountFunder`, `TAccountOwner`, `TAccountPosition`, `TAccountPositionMint`, `TAccountPositionTokenAccount`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountFunder` *extends* `string` ? `WritableSignerAccount`\<`TAccountFunder`\> & `IAccountSignerMeta`\<`TAccountFunder`\> : `TAccountFunder`, `TAccountOwner` *extends* `string` ? `ReadonlyAccount`\<`TAccountOwner`\> : `TAccountOwner`, `TAccountPosition` *extends* `string` ? `WritableAccount`\<`TAccountPosition`\> : `TAccountPosition`, `TAccountPositionMint` *extends* `string` ? `WritableSignerAccount`\<`TAccountPositionMint`\> & `IAccountSignerMeta`\<`TAccountPositionMint`\> : `TAccountPositionMint`, `TAccountPositionTokenAccount` *extends* `string` ? `WritableAccount`\<`TAccountPositionTokenAccount`\> : `TAccountPositionTokenAccount`, `TAccountWhirlpool` *extends* `string` ? `ReadonlyAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountTokenProgram` *extends* `string` ? `ReadonlyAccount`\<`TAccountTokenProgram`\> : `TAccountTokenProgram`, `TAccountSystemProgram` *extends* `string` ? `ReadonlyAccount`\<`TAccountSystemProgram`\> : `TAccountSystemProgram`, `TAccountRent` *extends* `string` ? `ReadonlyAccount`\<`TAccountRent`\> : `TAccountRent`, `TAccountAssociatedTokenProgram` *extends* `string` ? `ReadonlyAccount`\<`TAccountAssociatedTokenProgram`\> : `TAccountAssociatedTokenProgram`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountFunder** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountOwner** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPosition** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionMint** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionTokenAccount** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenProgram** *extends* `string` \| `IAccountMeta`\<`string`\> = `"TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA"`

• **TAccountSystemProgram** *extends* `string` \| `IAccountMeta`\<`string`\> = `"11111111111111111111111111111111"`

• **TAccountRent** *extends* `string` \| `IAccountMeta`\<`string`\> = `"SysvarRent111111111111111111111111111111111"`

• **TAccountAssociatedTokenProgram** *extends* `string` \| `IAccountMeta`\<`string`\> = `"ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL"`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/openPosition.d.ts:3
