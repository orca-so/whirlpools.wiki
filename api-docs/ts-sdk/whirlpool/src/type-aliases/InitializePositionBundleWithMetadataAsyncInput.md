[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializePositionBundleWithMetadataAsyncInput

# Type Alias: InitializePositionBundleWithMetadataAsyncInput\<TAccountPositionBundle, TAccountPositionBundleMint, TAccountPositionBundleMetadata, TAccountPositionBundleTokenAccount, TAccountPositionBundleOwner, TAccountFunder, TAccountMetadataUpdateAuth, TAccountTokenProgram, TAccountSystemProgram, TAccountRent, TAccountAssociatedTokenProgram, TAccountMetadataProgram\>

> **InitializePositionBundleWithMetadataAsyncInput**\<`TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleMetadata`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountMetadataUpdateAuth`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`, `TAccountMetadataProgram`\>: `object`

## Type Parameters

• **TAccountPositionBundle** *extends* `string` = `string`

• **TAccountPositionBundleMint** *extends* `string` = `string`

• **TAccountPositionBundleMetadata** *extends* `string` = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` = `string`

• **TAccountPositionBundleOwner** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountMetadataUpdateAuth** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

• **TAccountAssociatedTokenProgram** *extends* `string` = `string`

• **TAccountMetadataProgram** *extends* `string` = `string`

## Type declaration

### associatedTokenProgram?

> `optional` **associatedTokenProgram**: `Address`\<`TAccountAssociatedTokenProgram`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### metadataProgram?

> `optional` **metadataProgram**: `Address`\<`TAccountMetadataProgram`\>

### metadataUpdateAuth?

> `optional` **metadataUpdateAuth**: `Address`\<`TAccountMetadataUpdateAuth`\>

### positionBundle?

> `optional` **positionBundle**: `Address`\<`TAccountPositionBundle`\>

### positionBundleMetadata

> **positionBundleMetadata**: `Address`\<`TAccountPositionBundleMetadata`\>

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

ts-sdk/client/dist/generated/instructions/initializePositionBundleWithMetadata.d.ts:25
