[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializePositionBundleAsyncInput

# Type Alias: InitializePositionBundleAsyncInput\<TAccountPositionBundle, TAccountPositionBundleMint, TAccountPositionBundleTokenAccount, TAccountPositionBundleOwner, TAccountFunder, TAccountTokenProgram, TAccountSystemProgram, TAccountRent, TAccountAssociatedTokenProgram\>

> **InitializePositionBundleAsyncInput**\<`TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>: `object`

## Type Parameters

• **TAccountPositionBundle** *extends* `string` = `string`

• **TAccountPositionBundleMint** *extends* `string` = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` = `string`

• **TAccountPositionBundleOwner** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

• **TAccountAssociatedTokenProgram** *extends* `string` = `string`

## Type declaration

### associatedTokenProgram?

> `optional` **associatedTokenProgram**: `Address`\<`TAccountAssociatedTokenProgram`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### positionBundle?

> `optional` **positionBundle**: `Address`\<`TAccountPositionBundle`\>

### positionBundleMint

> **positionBundleMint**: `TransactionSigner`\<`TAccountPositionBundleMint`\>

### positionBundleOwner

> **positionBundleOwner**: `Address`\<`TAccountPositionBundleOwner`\>

### positionBundleTokenAccount?

> `optional` **positionBundleTokenAccount**: `Address`\<`TAccountPositionBundleTokenAccount`\>

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundle.d.ts:22
