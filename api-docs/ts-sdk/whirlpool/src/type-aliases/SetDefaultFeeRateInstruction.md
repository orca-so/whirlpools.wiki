[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetDefaultFeeRateInstruction

# Type Alias: SetDefaultFeeRateInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountFeeTier, TAccountFeeAuthority, TRemainingAccounts\>

> **SetDefaultFeeRateInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountFeeTier`, `TAccountFeeAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `ReadonlyAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountFeeTier` *extends* `string` ? `WritableAccount`\<`TAccountFeeTier`\> : `TAccountFeeTier`, `TAccountFeeAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountFeeAuthority`\> & `IAccountSignerMeta`\<`TAccountFeeAuthority`\> : `TAccountFeeAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountFeeTier** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountFeeAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultFeeRate.d.ts:3
