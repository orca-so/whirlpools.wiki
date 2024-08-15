[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetProtocolFeeRateInput

# Type Alias: SetProtocolFeeRateInput\<TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountFeeAuthority\>

> **SetProtocolFeeRateInput**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountFeeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

## Type declaration

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### protocolFeeRate

> **protocolFeeRate**: [`SetProtocolFeeRateInstructionDataArgs`](SetProtocolFeeRateInstructionDataArgs.md)\[`"protocolFeeRate"`\]

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setProtocolFeeRate.d.ts:19
