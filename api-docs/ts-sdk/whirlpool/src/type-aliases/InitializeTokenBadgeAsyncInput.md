[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeTokenBadgeAsyncInput

# Type Alias: InitializeTokenBadgeAsyncInput\<TAccountWhirlpoolsConfig, TAccountWhirlpoolsConfigExtension, TAccountTokenBadgeAuthority, TAccountTokenMint, TAccountTokenBadge, TAccountFunder, TAccountSystemProgram\>

> **InitializeTokenBadgeAsyncInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountFunder`, `TAccountSystemProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string` = `string`

• **TAccountTokenBadgeAuthority** *extends* `string` = `string`

• **TAccountTokenMint** *extends* `string` = `string`

• **TAccountTokenBadge** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

## Type declaration

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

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

ts-sdk/client/dist/generated/instructions/initializeTokenBadge.d.ts:20
