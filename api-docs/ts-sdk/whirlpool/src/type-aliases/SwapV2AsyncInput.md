[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / SwapV2AsyncInput

# Type Alias: SwapV2AsyncInput\<TAccountTokenProgramA, TAccountTokenProgramB, TAccountMemoProgram, TAccountTokenAuthority, TAccountWhirlpool, TAccountTokenMintA, TAccountTokenMintB, TAccountTokenOwnerAccountA, TAccountTokenVaultA, TAccountTokenOwnerAccountB, TAccountTokenVaultB, TAccountTickArray0, TAccountTickArray1, TAccountTickArray2, TAccountOracle\>

> **SwapV2AsyncInput**\<`TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>: `object`

## Type Parameters

• **TAccountTokenProgramA** *extends* `string` = `string`

• **TAccountTokenProgramB** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

• **TAccountTokenAuthority** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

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

> **aToB**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"aToB"`\]

### amount

> **amount**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"amount"`\]

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"amountSpecifiedIsInput"`\]

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### oracle?

> `optional` **oracle**: `Address`\<`TAccountOracle`\>

### otherAmountThreshold

> **otherAmountThreshold**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"otherAmountThreshold"`\]

### remainingAccountsInfo

> **remainingAccountsInfo**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### sqrtPriceLimit

> **sqrtPriceLimit**: [`SwapV2InstructionDataArgs`](SwapV2InstructionDataArgs.md)\[`"sqrtPriceLimit"`\]

### tickArray0

> **tickArray0**: `Address`\<`TAccountTickArray0`\>

### tickArray1

> **tickArray1**: `Address`\<`TAccountTickArray1`\>

### tickArray2

> **tickArray2**: `Address`\<`TAccountTickArray2`\>

### tokenAuthority

> **tokenAuthority**: `TransactionSigner`\<`TAccountTokenAuthority`\>

### tokenMintA

> **tokenMintA**: `Address`\<`TAccountTokenMintA`\>

### tokenMintB

> **tokenMintB**: `Address`\<`TAccountTokenMintB`\>

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `Address`\<`TAccountTokenOwnerAccountA`\>

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `Address`\<`TAccountTokenOwnerAccountB`\>

### tokenProgramA

> **tokenProgramA**: `Address`\<`TAccountTokenProgramA`\>

### tokenProgramB

> **tokenProgramB**: `Address`\<`TAccountTokenProgramB`\>

### tokenVaultA

> **tokenVaultA**: `Address`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `Address`\<`TAccountTokenVaultB`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swapV2.d.ts:42
