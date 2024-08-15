[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / DeletePositionBundleInstruction

# Type Alias: DeletePositionBundleInstruction\<TProgram, TAccountPositionBundle, TAccountPositionBundleMint, TAccountPositionBundleTokenAccount, TAccountPositionBundleOwner, TAccountReceiver, TAccountTokenProgram, TRemainingAccounts\>

> **DeletePositionBundleInstruction**\<`TProgram`, `TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountReceiver`, `TAccountTokenProgram`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountPositionBundle` *extends* `string` ? `WritableAccount`\<`TAccountPositionBundle`\> : `TAccountPositionBundle`, `TAccountPositionBundleMint` *extends* `string` ? `WritableAccount`\<`TAccountPositionBundleMint`\> : `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount` *extends* `string` ? `WritableAccount`\<`TAccountPositionBundleTokenAccount`\> : `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountPositionBundleOwner`\> & `IAccountSignerMeta`\<`TAccountPositionBundleOwner`\> : `TAccountPositionBundleOwner`, `TAccountReceiver` *extends* `string` ? `WritableAccount`\<`TAccountReceiver`\> : `TAccountReceiver`, `TAccountTokenProgram` *extends* `string` ? `ReadonlyAccount`\<`TAccountTokenProgram`\> : `TAccountTokenProgram`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountPositionBundle** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundleMint** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundleOwner** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountReceiver** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTokenProgram** *extends* `string` \| `IAccountMeta`\<`string`\> = `"TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA"`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/deletePositionBundle.d.ts:3
