[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardAuthorityBySuperAuthorityInstruction

# Type Alias: SetRewardAuthorityBySuperAuthorityInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountRewardEmissionsSuperAuthority, TAccountNewRewardAuthority, TRemainingAccounts\>

> **SetRewardAuthorityBySuperAuthorityInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `ReadonlyAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountWhirlpool` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountRewardEmissionsSuperAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountRewardEmissionsSuperAuthority`\> & `IAccountSignerMeta`\<`TAccountRewardEmissionsSuperAuthority`\> : `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewRewardAuthority`\> : `TAccountNewRewardAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountRewardEmissionsSuperAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewRewardAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthorityBySuperAuthority.d.ts:3
