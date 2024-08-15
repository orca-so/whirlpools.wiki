[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CloseBundledPositionInput

# Type Alias: CloseBundledPositionInput\<TAccountBundledPosition, TAccountPositionBundle, TAccountPositionBundleTokenAccount, TAccountPositionBundleAuthority, TAccountReceiver\>

> **CloseBundledPositionInput**\<`TAccountBundledPosition`, `TAccountPositionBundle`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleAuthority`, `TAccountReceiver`\>: `object`

## Type Parameters

• **TAccountBundledPosition** *extends* `string` = `string`

• **TAccountPositionBundle** *extends* `string` = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` = `string`

• **TAccountPositionBundleAuthority** *extends* `string` = `string`

• **TAccountReceiver** *extends* `string` = `string`

## Type declaration

### bundleIndex

> **bundleIndex**: [`CloseBundledPositionInstructionDataArgs`](CloseBundledPositionInstructionDataArgs.md)\[`"bundleIndex"`\]

### bundledPosition

> **bundledPosition**: `Address`\<`TAccountBundledPosition`\>

### positionBundle

> **positionBundle**: `Address`\<`TAccountPositionBundle`\>

### positionBundleAuthority

> **positionBundleAuthority**: `TransactionSigner`\<`TAccountPositionBundleAuthority`\>

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `Address`\<`TAccountPositionBundleTokenAccount`\>

### receiver

> **receiver**: `Address`\<`TAccountReceiver`\>

## Defined in

ts-sdk/client/dist/generated/instructions/closeBundledPosition.d.ts:21
