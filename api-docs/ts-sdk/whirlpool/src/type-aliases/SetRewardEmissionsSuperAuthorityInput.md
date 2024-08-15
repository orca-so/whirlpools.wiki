[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetRewardEmissionsSuperAuthorityInput

# Type Alias: SetRewardEmissionsSuperAuthorityInput\<TAccountWhirlpoolsConfig, TAccountRewardEmissionsSuperAuthority, TAccountNewRewardEmissionsSuperAuthority\>

> **SetRewardEmissionsSuperAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountRewardEmissionsSuperAuthority`, `TAccountNewRewardEmissionsSuperAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountRewardEmissionsSuperAuthority** *extends* `string` = `string`

• **TAccountNewRewardEmissionsSuperAuthority** *extends* `string` = `string`

## Type declaration

### newRewardEmissionsSuperAuthority

> **newRewardEmissionsSuperAuthority**: `Address`\<`TAccountNewRewardEmissionsSuperAuthority`\>

### rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: `TransactionSigner`\<`TAccountRewardEmissionsSuperAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setRewardEmissionsSuperAuthority.d.ts:16
