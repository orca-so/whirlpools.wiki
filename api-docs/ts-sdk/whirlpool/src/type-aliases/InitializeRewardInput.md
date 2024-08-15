[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeRewardInput

# Type Alias: InitializeRewardInput\<TAccountRewardAuthority, TAccountFunder, TAccountWhirlpool, TAccountRewardMint, TAccountRewardVault, TAccountTokenProgram, TAccountSystemProgram, TAccountRent\>

> **InitializeRewardInput**\<`TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>: `object`

## Type Parameters

• **TAccountRewardAuthority** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardMint** *extends* `string` = `string`

• **TAccountRewardVault** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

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

> **rewardIndex**: [`InitializeRewardInstructionDataArgs`](InitializeRewardInstructionDataArgs.md)\[`"rewardIndex"`\]

### rewardMint

> **rewardMint**: `Address`\<`TAccountRewardMint`\>

### rewardVault

> **rewardVault**: `TransactionSigner`\<`TAccountRewardVault`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeReward.d.ts:24
