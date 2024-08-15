[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetDefaultFeeRateInput

# Type Alias: SetDefaultFeeRateInput\<TAccountWhirlpoolsConfig, TAccountFeeTier, TAccountFeeAuthority\>

> **SetDefaultFeeRateInput**\<`TAccountWhirlpoolsConfig`, `TAccountFeeTier`, `TAccountFeeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountFeeTier** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

## Type declaration

### defaultFeeRate

> **defaultFeeRate**: [`SetDefaultFeeRateInstructionDataArgs`](SetDefaultFeeRateInstructionDataArgs.md)\[`"defaultFeeRate"`\]

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### feeTier

> **feeTier**: `Address`\<`TAccountFeeTier`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultFeeRate.d.ts:19
