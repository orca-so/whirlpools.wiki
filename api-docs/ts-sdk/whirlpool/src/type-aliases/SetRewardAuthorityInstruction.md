[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardAuthorityInstruction

# Type Alias: SetRewardAuthorityInstruction\<TProgram, TAccountWhirlpool, TAccountRewardAuthority, TAccountNewRewardAuthority, TRemainingAccounts\>

> **SetRewardAuthorityInstruction**\<`TProgram`, `TAccountWhirlpool`, `TAccountRewardAuthority`, `TAccountNewRewardAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpool` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountRewardAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountRewardAuthority`\> & `IAccountSignerMeta`\<`TAccountRewardAuthority`\> : `TAccountRewardAuthority`, `TAccountNewRewardAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewRewardAuthority`\> : `TAccountNewRewardAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountRewardAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewRewardAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthority.d.ts:3
