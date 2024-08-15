[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SetFeeAuthorityInput

# Type Alias: SetFeeAuthorityInput\<TAccountWhirlpoolsConfig, TAccountFeeAuthority, TAccountNewFeeAuthority\>

> **SetFeeAuthorityInput**\<`TAccountWhirlpoolsConfig`, `TAccountFeeAuthority`, `TAccountNewFeeAuthority`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

• **TAccountNewFeeAuthority** *extends* `string` = `string`

## Type declaration

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### newFeeAuthority

> **newFeeAuthority**: `Address`\<`TAccountNewFeeAuthority`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setFeeAuthority.d.ts:16
