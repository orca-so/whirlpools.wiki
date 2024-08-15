[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetConfigExtensionAuthorityInstruction

# Type Alias: SetConfigExtensionAuthorityInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountWhirlpoolsConfigExtension, TAccountConfigExtensionAuthority, TAccountNewConfigExtensionAuthority, TRemainingAccounts\>

> **SetConfigExtensionAuthorityInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountConfigExtensionAuthority`, `TAccountNewConfigExtensionAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `ReadonlyAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpoolsConfigExtension`\> : `TAccountWhirlpoolsConfigExtension`, `TAccountConfigExtensionAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountConfigExtensionAuthority`\> & `IAccountSignerMeta`\<`TAccountConfigExtensionAuthority`\> : `TAccountConfigExtensionAuthority`, `TAccountNewConfigExtensionAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewConfigExtensionAuthority`\> : `TAccountNewConfigExtensionAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountConfigExtensionAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewConfigExtensionAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setConfigExtensionAuthority.d.ts:3
