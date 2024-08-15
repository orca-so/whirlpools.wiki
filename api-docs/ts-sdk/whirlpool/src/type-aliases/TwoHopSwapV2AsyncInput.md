[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / TwoHopSwapV2AsyncInput

# Type Alias: TwoHopSwapV2AsyncInput\<TAccountWhirlpoolOne, TAccountWhirlpoolTwo, TAccountTokenMintInput, TAccountTokenMintIntermediate, TAccountTokenMintOutput, TAccountTokenProgramInput, TAccountTokenProgramIntermediate, TAccountTokenProgramOutput, TAccountTokenOwnerAccountInput, TAccountTokenVaultOneInput, TAccountTokenVaultOneIntermediate, TAccountTokenVaultTwoIntermediate, TAccountTokenVaultTwoOutput, TAccountTokenOwnerAccountOutput, TAccountTokenAuthority, TAccountTickArrayOne0, TAccountTickArrayOne1, TAccountTickArrayOne2, TAccountTickArrayTwo0, TAccountTickArrayTwo1, TAccountTickArrayTwo2, TAccountOracleOne, TAccountOracleTwo, TAccountMemoProgram\>

> **TwoHopSwapV2AsyncInput**\<`TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenMintInput`, `TAccountTokenMintIntermediate`, `TAccountTokenMintOutput`, `TAccountTokenProgramInput`, `TAccountTokenProgramIntermediate`, `TAccountTokenProgramOutput`, `TAccountTokenOwnerAccountInput`, `TAccountTokenVaultOneInput`, `TAccountTokenVaultOneIntermediate`, `TAccountTokenVaultTwoIntermediate`, `TAccountTokenVaultTwoOutput`, `TAccountTokenOwnerAccountOutput`, `TAccountTokenAuthority`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`, `TAccountMemoProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpoolOne** *extends* `string` = `string`

• **TAccountWhirlpoolTwo** *extends* `string` = `string`

• **TAccountTokenMintInput** *extends* `string` = `string`

• **TAccountTokenMintIntermediate** *extends* `string` = `string`

• **TAccountTokenMintOutput** *extends* `string` = `string`

• **TAccountTokenProgramInput** *extends* `string` = `string`

• **TAccountTokenProgramIntermediate** *extends* `string` = `string`

• **TAccountTokenProgramOutput** *extends* `string` = `string`

• **TAccountTokenOwnerAccountInput** *extends* `string` = `string`

• **TAccountTokenVaultOneInput** *extends* `string` = `string`

• **TAccountTokenVaultOneIntermediate** *extends* `string` = `string`

• **TAccountTokenVaultTwoIntermediate** *extends* `string` = `string`

• **TAccountTokenVaultTwoOutput** *extends* `string` = `string`

• **TAccountTokenOwnerAccountOutput** *extends* `string` = `string`

• **TAccountTokenAuthority** *extends* `string` = `string`

• **TAccountTickArrayOne0** *extends* `string` = `string`

• **TAccountTickArrayOne1** *extends* `string` = `string`

• **TAccountTickArrayOne2** *extends* `string` = `string`

• **TAccountTickArrayTwo0** *extends* `string` = `string`

• **TAccountTickArrayTwo1** *extends* `string` = `string`

• **TAccountTickArrayTwo2** *extends* `string` = `string`

• **TAccountOracleOne** *extends* `string` = `string`

• **TAccountOracleTwo** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

## Type declaration

### aToBOne

> **aToBOne**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"aToBOne"`\]

### aToBTwo

> **aToBTwo**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"aToBTwo"`\]

### amount

> **amount**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"amount"`\]

### amountSpecifiedIsInput

> **amountSpecifiedIsInput**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"amountSpecifiedIsInput"`\]

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### oracleOne?

> `optional` **oracleOne**: `Address`\<`TAccountOracleOne`\>

### oracleTwo?

> `optional` **oracleTwo**: `Address`\<`TAccountOracleTwo`\>

### otherAmountThreshold

> **otherAmountThreshold**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"otherAmountThreshold"`\]

### remainingAccountsInfo

> **remainingAccountsInfo**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### sqrtPriceLimitOne

> **sqrtPriceLimitOne**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"sqrtPriceLimitOne"`\]

### sqrtPriceLimitTwo

> **sqrtPriceLimitTwo**: [`TwoHopSwapV2InstructionDataArgs`](TwoHopSwapV2InstructionDataArgs.md)\[`"sqrtPriceLimitTwo"`\]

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

### tokenMintInput

> **tokenMintInput**: `Address`\<`TAccountTokenMintInput`\>

### tokenMintIntermediate

> **tokenMintIntermediate**: `Address`\<`TAccountTokenMintIntermediate`\>

### tokenMintOutput

> **tokenMintOutput**: `Address`\<`TAccountTokenMintOutput`\>

### tokenOwnerAccountInput

> **tokenOwnerAccountInput**: `Address`\<`TAccountTokenOwnerAccountInput`\>

### tokenOwnerAccountOutput

> **tokenOwnerAccountOutput**: `Address`\<`TAccountTokenOwnerAccountOutput`\>

### tokenProgramInput

> **tokenProgramInput**: `Address`\<`TAccountTokenProgramInput`\>

### tokenProgramIntermediate

> **tokenProgramIntermediate**: `Address`\<`TAccountTokenProgramIntermediate`\>

### tokenProgramOutput

> **tokenProgramOutput**: `Address`\<`TAccountTokenProgramOutput`\>

### tokenVaultOneInput

> **tokenVaultOneInput**: `Address`\<`TAccountTokenVaultOneInput`\>

### tokenVaultOneIntermediate

> **tokenVaultOneIntermediate**: `Address`\<`TAccountTokenVaultOneIntermediate`\>

### tokenVaultTwoIntermediate

> **tokenVaultTwoIntermediate**: `Address`\<`TAccountTokenVaultTwoIntermediate`\>

### tokenVaultTwoOutput

> **tokenVaultTwoOutput**: `Address`\<`TAccountTokenVaultTwoOutput`\>

### whirlpoolOne

> **whirlpoolOne**: `Address`\<`TAccountWhirlpoolOne`\>

### whirlpoolTwo

> **whirlpoolTwo**: `Address`\<`TAccountWhirlpoolTwo`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwapV2.d.ts:55
