[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetCollectProtocolFeesAuthorityInput

# Type Alias: SetCollectProtocolFeesAuthorityInput\<TAccountWhirlpoolsConfig, TAccountCollectProtocolFeesAuthority, TAccountNewCollectProtocolFeesAuthority\>

> **SetCollectProtocolFeesAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountCollectProtocolFeesAuthority`, `TAccountNewCollectProtocolFeesAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountCollectProtocolFeesAuthority** *extends* `string` = `string`

• **TAccountNewCollectProtocolFeesAuthority** *extends* `string` = `string`

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TransactionSigner`\<`TAccountCollectProtocolFeesAuthority`\>

### newCollectProtocolFeesAuthority

> **newCollectProtocolFeesAuthority**: `Address`\<`TAccountNewCollectProtocolFeesAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setCollectProtocolFeesAuthority.d.ts:16
