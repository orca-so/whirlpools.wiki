[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetTokenBadgeAuthorityInput

# Type Alias: SetTokenBadgeAuthorityInput\<TAccountWhirlpoolsConfig, TAccountWhirlpoolsConfigExtension, TAccountConfigExtensionAuthority, TAccountNewTokenBadgeAuthority\>

> **SetTokenBadgeAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountConfigExtensionAuthority`, `TAccountNewTokenBadgeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string` = `string`

• **TAccountConfigExtensionAuthority** *extends* `string` = `string`

• **TAccountNewTokenBadgeAuthority** *extends* `string` = `string`

## Type declaration

### configExtensionAuthority

> **configExtensionAuthority**: `TransactionSigner`\<`TAccountConfigExtensionAuthority`\>

### newTokenBadgeAuthority

> **newTokenBadgeAuthority**: `Address`\<`TAccountNewTokenBadgeAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `Address`\<`TAccountWhirlpoolsConfigExtension`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setTokenBadgeAuthority.d.ts:17
