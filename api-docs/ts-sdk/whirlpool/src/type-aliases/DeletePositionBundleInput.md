[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / DeletePositionBundleInput

# Type Alias: DeletePositionBundleInput\<TAccountPositionBundle, TAccountPositionBundleMint, TAccountPositionBundleTokenAccount, TAccountPositionBundleOwner, TAccountReceiver, TAccountTokenProgram\>

> **DeletePositionBundleInput**\<`TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountReceiver`, `TAccountTokenProgram`\>: `object`

## Type Parameters

• **TAccountPositionBundle** *extends* `string` = `string`

• **TAccountPositionBundleMint** *extends* `string` = `string`

• **TAccountPositionBundleTokenAccount** *extends* `string` = `string`

• **TAccountPositionBundleOwner** *extends* `string` = `string`

• **TAccountReceiver** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

## Type declaration

### positionBundle

> **positionBundle**: `Address`\<`TAccountPositionBundle`\>

### positionBundleMint

> **positionBundleMint**: `Address`\<`TAccountPositionBundleMint`\>

### positionBundleOwner

> **positionBundleOwner**: `TransactionSigner`\<`TAccountPositionBundleOwner`\>

### positionBundleTokenAccount

> **positionBundleTokenAccount**: `Address`\<`TAccountPositionBundleTokenAccount`\>

### receiver

> **receiver**: `Address`\<`TAccountReceiver`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/deletePositionBundle.d.ts:19
