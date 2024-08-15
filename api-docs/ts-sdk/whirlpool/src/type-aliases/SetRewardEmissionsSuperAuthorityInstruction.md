[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardEmissionsSuperAuthorityInstruction

# Type Alias: SetRewardEmissionsSuperAuthorityInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountRewardEmissionsSuperAuthority, TAccountNewRewardEmissionsSuperAuthority, TRemainingAccounts\>

> **SetRewardEmissionsSuperAuthorityInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardEmissionsSuperAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountRewardEmissionsSuperAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountRewardEmissionsSuperAuthority`\> & `IAccountSignerMeta`\<`TAccountRewardEmissionsSuperAuthority`\> : `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardEmissionsSuperAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewRewardEmissionsSuperAuthority`\> : `TAccountNewRewardEmissionsSuperAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountRewardEmissionsSuperAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewRewardEmissionsSuperAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsSuperAuthority.d.ts:3
