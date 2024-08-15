[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / TwoHopSwapAsyncInput

# Type Alias: TwoHopSwapAsyncInput\<TAccountTokenProgram, TAccountTokenAuthority, TAccountWhirlpoolOne, TAccountWhirlpoolTwo, TAccountTokenOwnerAccountOneA, TAccountTokenVaultOneA, TAccountTokenOwnerAccountOneB, TAccountTokenVaultOneB, TAccountTokenOwnerAccountTwoA, TAccountTokenVaultTwoA, TAccountTokenOwnerAccountTwoB, TAccountTokenVaultTwoB, TAccountTickArrayOne0, TAccountTickArrayOne1, TAccountTickArrayOne2, TAccountTickArrayTwo0, TAccountTickArrayTwo1, TAccountTickArrayTwo2, TAccountOracleOne, TAccountOracleTwo\>

> **TwoHopSwapAsyncInput**\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenOwnerAccountOneA`, `TAccountTokenVaultOneA`, `TAccountTokenOwnerAccountOneB`, `TAccountTokenVaultOneB`, `TAccountTokenOwnerAccountTwoA`, `TAccountTokenVaultTwoA`, `TAccountTokenOwnerAccountTwoB`, `TAccountTokenVaultTwoB`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`\>: `object`

## Type Parameters

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountTokenAuthority** *extends* `string` = `string`

• **TAccountWhirlpoolOne** *extends* `string` = `string`

• **TAccountWhirlpoolTwo** *extends* `string` = `string`

• **TAccountTokenOwnerAccountOneA** *extends* `string` = `string`

• **TAccountTokenVaultOneA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountOneB** *extends* `string` = `string`

• **TAccountTokenVaultOneB** *extends* `string` = `string`

• **TAccountTokenOwnerAccountTwoA** *extends* `string` = `string`

• **TAccountTokenVaultTwoA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountTwoB** *extends* `string` = `string`

• **TAccountTokenVaultTwoB** *extends* `string` = `string`

• **TAccountTickArrayOne0** *extends* `string` = `string`

• **TAccountTickArrayOne1** *extends* `string` = `string`

• **TAccountTickArrayOne2** *extends* `string` = `string`

• **TAccountTickArrayTwo0** *extends* `string` = `string`

• **TAccountTickArrayTwo1** *extends* `string` = `string`

• **TAccountTickArrayTwo2** *extends* `string` = `string`

• **TAccountOracleOne** *extends* `string` = `string`

• **TAccountOracleTwo** *extends* `string` = `string`

## Type declaration

### aToBOne

> **aToBOne**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"aToBOne"`\]

### aToBTwo

> **aToBTwo**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"aToBTwo"`\]

### amount

> **amount**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"amount"`\]

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"amountSpecifiedIsInput"`\]

### oracleOne?

> `optional` **oracleOne**: `Address`\<`TAccountOracleOne`\>

### oracleTwo?

> `optional` **oracleTwo**: `Address`\<`TAccountOracleTwo`\>

### otherAmountThreshold

> **otherAmountThreshold**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"otherAmountThreshold"`\]

### sqrtPriceLimitOne

> **sqrtPriceLimitOne**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"sqrtPriceLimitOne"`\]

### sqrtPriceLimitTwo

> **sqrtPriceLimitTwo**: [`TwoHopSwapInstructionDataArgs`](TwoHopSwapInstructionDataArgs.md)\[`"sqrtPriceLimitTwo"`\]

### tickArrayOne0

> **tickArrayOne0**: `Address`\<`TAccountTickArrayOne0`\>

### tickArrayOne1

> **tickArrayOne1**: `Address`\<`TAccountTickArrayOne1`\>

### tickArrayOne2

> **tickArrayOne2**: `Address`\<`TAccountTickArrayOne2`\>

### tickArrayTwo0

> **tickArrayTwo0**: `Address`\<`TAccountTickArrayTwo0`\>

### tickArrayTwo1

> **tickArrayTwo1**: `Address`\<`TAccountTickArrayTwo1`\>

### tickArrayTwo2

> **tickArrayTwo2**: `Address`\<`TAccountTickArrayTwo2`\>

### tokenAuthority

> **tokenAuthority**: `TransactionSigner`\<`TAccountTokenAuthority`\>

### tokenOwnerAccountOneA

> **tokenOwnerAccountOneA**: `Address`\<`TAccountTokenOwnerAccountOneA`\>

### tokenOwnerAccountOneB

> **tokenOwnerAccountOneB**: `Address`\<`TAccountTokenOwnerAccountOneB`\>

### tokenOwnerAccountTwoA

> **tokenOwnerAccountTwoA**: `Address`\<`TAccountTokenOwnerAccountTwoA`\>

### tokenOwnerAccountTwoB

> **tokenOwnerAccountTwoB**: `Address`\<`TAccountTokenOwnerAccountTwoB`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### tokenVaultOneA

> **tokenVaultOneA**: `Address`\<`TAccountTokenVaultOneA`\>

### tokenVaultOneB

> **tokenVaultOneB**: `Address`\<`TAccountTokenVaultOneB`\>

### tokenVaultTwoA

> **tokenVaultTwoA**: `Address`\<`TAccountTokenVaultTwoA`\>

### tokenVaultTwoB

> **tokenVaultTwoB**: `Address`\<`TAccountTokenVaultTwoB`\>

### whirlpoolOne

> **whirlpoolOne**: `Address`\<`TAccountWhirlpoolOne`\>

### whirlpoolTwo

> **whirlpoolTwo**: `Address`\<`TAccountWhirlpoolTwo`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwap.d.ts:48
