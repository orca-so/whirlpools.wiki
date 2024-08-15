[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeRewardV2Input

# Type Alias: InitializeRewardV2Input\<TAccountRewardAuthority, TAccountFunder, TAccountWhirlpool, TAccountRewardMint, TAccountRewardTokenBadge, TAccountRewardVault, TAccountRewardTokenProgram, TAccountSystemProgram, TAccountRent\>

> **InitializeRewardV2Input**\<`TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardTokenBadge`, `TAccountRewardVault`, `TAccountRewardTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>: `object`

## Type Parameters

• **TAccountRewardAuthority** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardMint** *extends* `string` = `string`

• **TAccountRewardTokenBadge** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

• **TAccountRewardTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

## Type declaration

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### rewardAuthority

> **rewardAuthority**: `TransactionSigner`\<`TAccountRewardAuthority`\>

### rewardIndex

> **rewardIndex**: [`InitializeRewardV2InstructionDataArgs`](InitializeRewardV2InstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardMint

> **rewardMint**: `Address`\<`TAccountRewardMint`\>

### rewardTokenBadge

> **rewardTokenBadge**: `Address`\<`TAccountRewardTokenBadge`\>

### rewardTokenProgram

> **rewardTokenProgram**: `Address`\<`TAccountRewardTokenProgram`\>

### rewardVault

> **rewardVault**: `TransactionSigner`\<`TAccountRewardVault`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeRewardV2.d.ts:25
