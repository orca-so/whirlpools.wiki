[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CloseBundledPositionInstruction

# Type Alias: CloseBundledPositionInstruction\<TProgram, TAccountBundledPosition, TAccountPositionBundle, TAccountPositionBundleTokenAccount, TAccountPositionBundleAuthority, TAccountReceiver, TRemainingAccounts\>

> **CloseBundledPositionInstruction**\<`TProgram`, `TAccountBundledPosition`, `TAccountPositionBundle`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleAuthority`, `TAccountReceiver`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountBundledPosition` *extends* `string` ? `WritableAccount`\<`TAccountBundledPosition`\> : `TAccountBundledPosition`, `TAccountPositionBundle` *extends* `string` ? `WritableAccount`\<`TAccountPositionBundle`\> : `TAccountPositionBundle`, `TAccountPositionBundleTokenAccount` *extends* `string` ? `ReadonlyAccount`\<`TAccountPositionBundleTokenAccount`\> : `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountPositionBundleAuthority`\> & `IAccountSignerMeta`\<`TAccountPositionBundleAuthority`\> : `TAccountPositionBundleAuthority`, `TAccountReceiver` *extends* `string` ? `WritableAccount`\<`TAccountReceiver`\> : `TAccountReceiver`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountBundledPosition** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundle** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPositionBundleAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountReceiver** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/closeBundledPosition.d.ts:3
