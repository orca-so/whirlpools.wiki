[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SwapAsyncInput

# Type Alias: SwapAsyncInput\<TAccountTokenProgram, TAccountTokenAuthority, TAccountWhirlpool, TAccountTokenOwnerAccountA, TAccountTokenVaultA, TAccountTokenOwnerAccountB, TAccountTokenVaultB, TAccountTickArray0, TAccountTickArray1, TAccountTickArray2, TAccountOracle\>

> **SwapAsyncInput**\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>: `object`

## Type Parameters

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountTokenAuthority** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenOwnerAccountA** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountB** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTickArray0** *extends* `string` = `string`

• **TAccountTickArray1** *extends* `string` = `string`

• **TAccountTickArray2** *extends* `string` = `string`

• **TAccountOracle** *extends* `string` = `string`

## Type declaration

### aToB

> **aToB**: [`SwapInstructionDataArgs`](SwapInstructionDataArgs.md)\[`"aToB"`\]

### amount

> **amount**: [`SwapInstructionDataArgs`](SwapInstructionDataArgs.md)\[`"amount"`\]

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: [`SwapInstructionDataArgs`](SwapInstructionDataArgs.md)\[`"amountSpecifiedIsInput"`\]

### oracle?

> `optional` **oracle**: `Address`\<`TAccountOracle`\>

### otherAmountThreshold

> **otherAmountThreshold**: [`SwapInstructionDataArgs`](SwapInstructionDataArgs.md)\[`"otherAmountThreshold"`\]

### sqrtPriceLimit

> **sqrtPriceLimit**: [`SwapInstructionDataArgs`](SwapInstructionDataArgs.md)\[`"sqrtPriceLimit"`\]

### tickArray0

> **tickArray0**: `Address`\<`TAccountTickArray0`\>

### tickArray1

> **tickArray1**: `Address`\<`TAccountTickArray1`\>

### tickArray2

> **tickArray2**: `Address`\<`TAccountTickArray2`\>

### tokenAuthority

> **tokenAuthority**: `TransactionSigner`\<`TAccountTokenAuthority`\>

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `Address`\<`TAccountTokenOwnerAccountA`\>

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `Address`\<`TAccountTokenOwnerAccountB`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### tokenVaultA

> **tokenVaultA**: `Address`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `Address`\<`TAccountTokenVaultB`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swap.d.ts:35
