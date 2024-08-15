[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetDefaultProtocolFeeRateInput

# Type Alias: SetDefaultProtocolFeeRateInput\<TAccountWhirlpoolsConfig, TAccountFeeAuthority\>

> **SetDefaultProtocolFeeRateInput**\<`TAccountWhirlpoolsConfig`, `TAccountFeeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

## Type declaration

### defaultProtocolFeeRate

> **defaultProtocolFeeRate**: [`SetDefaultProtocolFeeRateInstructionDataArgs`](SetDefaultProtocolFeeRateInstructionDataArgs.md)\[`"defaultProtocolFeeRate"`\]

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultProtocolFeeRate.d.ts:18
