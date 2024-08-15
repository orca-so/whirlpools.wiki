[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / UpdateFeesAndRewardsInput

# Type Alias: UpdateFeesAndRewardsInput\<TAccountWhirlpool, TAccountPosition, TAccountTickArrayLower, TAccountTickArrayUpper\>

> **UpdateFeesAndRewardsInput**\<`TAccountWhirlpool`, `TAccountPosition`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountTickArrayLower** *extends* `string` = `string`

• **TAccountTickArrayUpper** *extends* `string` = `string`

## Type declaration

### position

> **position**: `Address`\<`TAccountPosition`\>

### tickArrayLower

> **tickArrayLower**: `Address`\<`TAccountTickArrayLower`\>

### tickArrayUpper

> **tickArrayUpper**: `Address`\<`TAccountTickArrayUpper`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/updateFeesAndRewards.d.ts:17
