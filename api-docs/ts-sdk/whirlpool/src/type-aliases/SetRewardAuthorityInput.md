[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardAuthorityInput

# Type Alias: SetRewardAuthorityInput\<TAccountWhirlpool, TAccountRewardAuthority, TAccountNewRewardAuthority\>

> **SetRewardAuthorityInput**\<`TAccountWhirlpool`, `TAccountRewardAuthority`, `TAccountNewRewardAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardAuthority** *extends* `string` = `string`

• **TAccountNewRewardAuthority** *extends* `string` = `string`

## Type declaration

### newRewardAuthority

> **newRewardAuthority**: `Address`\<`TAccountNewRewardAuthority`\>

### rewardAuthority

> **rewardAuthority**: `TransactionSigner`\<`TAccountRewardAuthority`\>

### rewardIndex

> **rewardIndex**: [`SetRewardAuthorityInstructionDataArgs`](SetRewardAuthorityInstructionDataArgs.md)\[`"rewardIndex"`\]

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthority.d.ts:19
