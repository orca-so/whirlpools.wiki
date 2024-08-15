[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CollectRewardV2Input

# Type Alias: CollectRewardV2Input\<TAccountWhirlpool, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountRewardOwnerAccount, TAccountRewardMint, TAccountRewardVault, TAccountRewardTokenProgram, TAccountMemoProgram\>

> **CollectRewardV2Input**\<`TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountRewardTokenProgram`, `TAccountMemoProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountRewardOwnerAccount** *extends* `string` = `string`

• **TAccountRewardMint** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

• **TAccountRewardTokenProgram** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

## Type declaration

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### position

> **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### remainingAccountsInfo

> **remainingAccountsInfo**: [`CollectRewardV2InstructionDataArgs`](CollectRewardV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### rewardIndex

> **rewardIndex**: [`CollectRewardV2InstructionDataArgs`](CollectRewardV2InstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardMint

> **rewardMint**: `Address`\<`TAccountRewardMint`\>

### rewardOwnerAccount

> **rewardOwnerAccount**: `Address`\<`TAccountRewardOwnerAccount`\>

### rewardTokenProgram

> **rewardTokenProgram**: `Address`\<`TAccountRewardTokenProgram`\>

### rewardVault

> **rewardVault**: `Address`\<`TAccountRewardVault`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectRewardV2.d.ts:28
