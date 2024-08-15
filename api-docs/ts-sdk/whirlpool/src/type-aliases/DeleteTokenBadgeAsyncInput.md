[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / DeleteTokenBadgeAsyncInput

# Type Alias: DeleteTokenBadgeAsyncInput\<TAccountWhirlpoolsConfig, TAccountWhirlpoolsConfigExtension, TAccountTokenBadgeAuthority, TAccountTokenMint, TAccountTokenBadge, TAccountReceiver\>

> **DeleteTokenBadgeAsyncInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountReceiver`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string` = `string`

• **TAccountTokenBadgeAuthority** *extends* `string` = `string`

• **TAccountTokenMint** *extends* `string` = `string`

• **TAccountTokenBadge** *extends* `string` = `string`

• **TAccountReceiver** *extends* `string` = `string`

## Type declaration

### receiver

> **receiver**: `Address`\<`TAccountReceiver`\>

### tokenBadge?

> `optional` **tokenBadge**: `Address`\<`TAccountTokenBadge`\>

### tokenBadgeAuthority

> **tokenBadgeAuthority**: `TransactionSigner`\<`TAccountTokenBadgeAuthority`\>

### tokenMint

> **tokenMint**: `Address`\<`TAccountTokenMint`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

### whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `Address`\<`TAccountWhirlpoolsConfigExtension`\>

## Defined in

ts-sdk/client/dist/generated/instructions/deleteTokenBadge.d.ts:19
