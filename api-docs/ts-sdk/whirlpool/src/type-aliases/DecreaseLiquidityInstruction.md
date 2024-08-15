[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / DecreaseLiquidityInstruction

# Type Alias: DecreaseLiquidityInstruction\<TProgram, TAccountWhirlpool, TAccountTokenProgram, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountTokenOwnerAccountA, TAccountTokenOwnerAccountB, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTickArrayLower, TAccountTickArrayUpper, TRemainingAccounts\>

> **DecreaseLiquidityInstruction**\<`TProgram`, `TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountTokenOwnerAccountA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpool` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountTokenProgram` *extends* `string` ? `ReadonlyAccount`\<`TAccountTokenProgram`\> : `TAccountTokenProgram`, `TAccountPositionAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountPositionAuthority`\> & `IAccountSignerMeta`\<`TAccountPositionAuthority`\> : `TAccountPositionAuthority`, `TAccountPosition` *extends* `string` ? `WritableAccount`\<`TAccountPosition`\> : `TAccountPosition`, `TAccountPositionTokenAccount` *extends* `string` ? `ReadonlyAccount`\<`TAccountPositionTokenAccount`\> : `TAccountPositionTokenAccount`, `TAccountTokenOwnerAccountA` *extends* `string` ? `WritableAccount`\<`TAccountTokenOwnerAccountA`\> : `TAccountTokenOwnerAccountA`, `TAccountTokenOwnerAccountB` *extends* `string` ? `WritableAccount`\<`TAccountTokenOwnerAccountB`\> : `TAccountTokenOwnerAccountB`, `TAccountTokenVaultA` *extends* `string` ? `WritableAccount`\<`TAccountTokenVaultA`\> : `TAccountTokenVaultA`, `TAccountTokenVaultB` *extends* `string` ? `WritableAccount`\<`TAccountTokenVaultB`\> : `TAccountTokenVaultB`, `TAccountTickArrayLower` *extends* `string` ? `WritableAccount`\<`TAccountTickArrayLower`\> : `TAccountTickArrayLower`, `TAccountTickArrayUpper` *extends* `string` ? `WritableAccount`\<`TAccountTickArrayUpper`\> : `TAccountTickArrayUpper`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenProgram** *extends* `string` \| `IAccountMeta`\<`string`\> = `"TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA"`

• **TAccountPositionAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPosition** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionTokenAccount** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenOwnerAccountA** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenOwnerAccountB** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenVaultA** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenVaultB** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTickArrayLower** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTickArrayUpper** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/decreaseLiquidity.d.ts:3
