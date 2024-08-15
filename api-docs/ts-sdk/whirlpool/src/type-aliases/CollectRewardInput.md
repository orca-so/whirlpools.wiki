[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CollectRewardInput

# Type Alias: CollectRewardInput\<TAccountWhirlpool, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountRewardOwnerAccount, TAccountRewardVault, TAccountTokenProgram\>

> **CollectRewardInput**\<`TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardVault`, `TAccountTokenProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountRewardOwnerAccount** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

## Type declaration

### position

> **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### rewardIndex

> **rewardIndex**: [`CollectRewardInstructionDataArgs`](CollectRewardInstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardOwnerAccount

> **rewardOwnerAccount**: `Address`\<`TAccountRewardOwnerAccount`\>

### rewardVault

> **rewardVault**: `Address`\<`TAccountRewardVault`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectReward.d.ts:23
