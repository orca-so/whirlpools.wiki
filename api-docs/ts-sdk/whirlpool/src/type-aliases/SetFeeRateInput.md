[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetFeeRateInput

# Type Alias: SetFeeRateInput\<TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountFeeAuthority\>

> **SetFeeRateInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountFeeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

## Type declaration

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### feeRate

> **feeRate**: [`SetFeeRateInstructionDataArgs`](SetFeeRateInstructionDataArgs.md)\[`"feeRate"`\]

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setFeeRate.d.ts:19
