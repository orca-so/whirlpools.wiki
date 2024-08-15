[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetFeeAuthorityInstruction

# Type Alias: SetFeeAuthorityInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountFeeAuthority, TAccountNewFeeAuthority, TRemainingAccounts\>

> **SetFeeAuthorityInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountFeeAuthority`, `TAccountNewFeeAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountFeeAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountFeeAuthority`\> & `IAccountSignerMeta`\<`TAccountFeeAuthority`\> : `TAccountFeeAuthority`, `TAccountNewFeeAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewFeeAuthority`\> : `TAccountNewFeeAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountFeeAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewFeeAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setFeeAuthority.d.ts:3
