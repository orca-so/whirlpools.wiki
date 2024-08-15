[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardEmissionsInstruction

# Type Alias: SetRewardEmissionsInstruction\<TProgram, TAccountWhirlpool, TAccountRewardAuthority, TAccountRewardVault, TRemainingAccounts\>

> **SetRewardEmissionsInstruction**\<`TProgram`, `TAccountWhirlpool`, `TAccountRewardAuthority`, `TAccountRewardVault`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpool` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountRewardAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountRewardAuthority`\> & `IAccountSignerMeta`\<`TAccountRewardAuthority`\> : `TAccountRewardAuthority`, `TAccountRewardVault` *extends* `string` ? `ReadonlyAccount`\<`TAccountRewardVault`\> : `TAccountRewardVault`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountRewardAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountRewardVault** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissions.d.ts:3
