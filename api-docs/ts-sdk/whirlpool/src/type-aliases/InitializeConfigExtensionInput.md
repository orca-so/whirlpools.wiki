[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeConfigExtensionInput

# Type Alias: InitializeConfigExtensionInput\<TAccountConfig, TAccountConfigExtension, TAccountFunder, TAccountFeeAuthority, TAccountSystemProgram\>

> **InitializeConfigExtensionInput**\<`TAccountConfig`, `TAccountConfigExtension`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>: `object`

## Type Parameters

• **TAccountConfig** *extends* `string` = `string`

• **TAccountConfigExtension** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

## Type declaration

### config

> **config**: `Address`\<`TAccountConfig`\>

### configExtension

> **configExtension**: `Address`\<`TAccountConfigExtension`\>

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfigExtension.d.ts:26
