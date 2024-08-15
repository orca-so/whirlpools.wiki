[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CollectProtocolFeesInput

# Type Alias: CollectProtocolFeesInput\<TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountCollectProtocolFeesAuthority, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTokenDestinationA, TAccountTokenDestinationB, TAccountTokenProgram\>

> **CollectProtocolFeesInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountCollectProtocolFeesAuthority`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTokenDestinationA`, `TAccountTokenDestinationB`, `TAccountTokenProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountCollectProtocolFeesAuthority** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTokenDestinationA** *extends* `string` = `string`

• **TAccountTokenDestinationB** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TransactionSigner`\<`TAccountCollectProtocolFeesAuthority`\>

### tokenDestinationA

> **tokenDestinationA**: `Address`\<`TAccountTokenDestinationA`\>

### tokenDestinationB

> **tokenDestinationB**: `Address`\<`TAccountTokenDestinationB`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### tokenVaultA

> **tokenVaultA**: `Address`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `Address`\<`TAccountTokenVaultB`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFees.d.ts:21
