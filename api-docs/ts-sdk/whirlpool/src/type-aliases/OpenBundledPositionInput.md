[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / OpenBundledPositionInput

# Type Alias: OpenBundledPositionInput\<TAccountBundledPosition, TAccountPositionBundle, TAccountPositionBundleTokenAccount, TAccountPositionBundleAuthority, TAccountWhirlpool, TAccountFunder, TAccountSystemProgram, TAccountRent\>

> **OpenBundledPositionInput**\<`TAccountBundledPosition`, `TAccountPositionBundle`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleAuthority`, `TAccountWhirlpool`, `TAccountFunder`, `TAccountSystemProgram`, `TAccountRent`\>: `object`

## Type Parameters

• **TAccountBundledPosition** *extends* `string` = `string`

• **TAccountPositionBundle** *extends* `string` = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` = `string`

• **TAccountPositionBundleAuthority** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

## Type declaration

### bundleIndex

> **bundleIndex**: [`OpenBundledPositionInstructionDataArgs`](OpenBundledPositionInstructionDataArgs.md)\[`"bundleIndex"`\]

### bundledPosition

> **bundledPosition**: `Address`\<`TAccountBundledPosition`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### positionBundle

> **positionBundle**: `Address`\<`TAccountPositionBundle`\>

### positionBundleAuthority

> **positionBundleAuthority**: `TransactionSigner`\<`TAccountPositionBundleAuthority`\>

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `Address`\<`TAccountPositionBundleTokenAccount`\>

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickLowerIndex

> **tickLowerIndex**: [`OpenBundledPositionInstructionDataArgs`](OpenBundledPositionInstructionDataArgs.md)\[`"tickLowerIndex"`\]

### tickUpperIndex

> **tickUpperIndex**: [`OpenBundledPositionInstructionDataArgs`](OpenBundledPositionInstructionDataArgs.md)\[`"tickUpperIndex"`\]

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/openBundledPosition.d.ts:28
