[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardAuthorityBySuperAuthorityInput

# Type Alias: SetRewardAuthorityBySuperAuthorityInput\<TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountRewardEmissionsSuperAuthority, TAccountNewRewardAuthority\>

> **SetRewardAuthorityBySuperAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountRewardEmissionsSuperAuthority** *extends* `string` = `string`

• **TAccountNewRewardAuthority** *extends* `string` = `string`

## Type declaration

### newRewardAuthority

> **newRewardAuthority**: `Address`\<`TAccountNewRewardAuthority`\>

### rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `TransactionSigner`\<`TAccountRewardEmissionsSuperAuthority`\>

### rewardIndex

> **rewardIndex**: [`SetRewardAuthorityBySuperAuthorityInstructionDataArgs`](SetRewardAuthorityBySuperAuthorityInstructionDataArgs.md)\[`"rewardIndex"`\]

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardAuthorityBySuperAuthority.d.ts:20
