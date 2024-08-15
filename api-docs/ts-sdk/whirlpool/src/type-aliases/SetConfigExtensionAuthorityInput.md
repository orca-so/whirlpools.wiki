[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetConfigExtensionAuthorityInput

# Type Alias: SetConfigExtensionAuthorityInput\<TAccountWhirlpoolsConfig, TAccountWhirlpoolsConfigExtension, TAccountConfigExtensionAuthority, TAccountNewConfigExtensionAuthority\>

> **SetConfigExtensionAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountConfigExtensionAuthority`, `TAccountNewConfigExtensionAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string` = `string`

• **TAccountConfigExtensionAuthority** *extends* `string` = `string`

• **TAccountNewConfigExtensionAuthority** *extends* `string` = `string`

## Type declaration

### configExtensionAuthority

> **configExtensionAuthority**: `TransactionSigner`\<`TAccountConfigExtensionAuthority`\>

### newConfigExtensionAuthority

> **newConfigExtensionAuthority**: `Address`\<`TAccountNewConfigExtensionAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `Address`\<`TAccountWhirlpoolsConfigExtension`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setConfigExtensionAuthority.d.ts:17
