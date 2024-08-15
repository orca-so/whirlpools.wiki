[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetCollectProtocolFeesAuthorityInstruction

# Type Alias: SetCollectProtocolFeesAuthorityInstruction\<TProgram, TAccountWhirlpoolsConfig, TAccountCollectProtocolFeesAuthority, TAccountNewCollectProtocolFeesAuthority, TRemainingAccounts\>

> **SetCollectProtocolFeesAuthorityInstruction**\<`TProgram`, `TAccountWhirlpoolsConfig`, `TAccountCollectProtocolFeesAuthority`, `TAccountNewCollectProtocolFeesAuthority`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpoolsConfig` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpoolsConfig`\> : `TAccountWhirlpoolsConfig`, `TAccountCollectProtocolFeesAuthority` *extends* `string` ? `ReadonlySignerAccount`\<`TAccountCollectProtocolFeesAuthority`\> & `IAccountSignerMeta`\<`TAccountCollectProtocolFeesAuthority`\> : `TAccountCollectProtocolFeesAuthority`, `TAccountNewCollectProtocolFeesAuthority` *extends* `string` ? `ReadonlyAccount`\<`TAccountNewCollectProtocolFeesAuthority`\> : `TAccountNewCollectProtocolFeesAuthority`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpoolsConfig** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountCollectProtocolFeesAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountNewCollectProtocolFeesAuthority** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/setCollectProtocolFeesAuthority.d.ts:3
