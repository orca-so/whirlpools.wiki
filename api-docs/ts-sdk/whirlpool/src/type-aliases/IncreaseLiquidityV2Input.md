[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / IncreaseLiquidityV2Input

# Type Alias: IncreaseLiquidityV2Input\<TAccountWhirlpool, TAccountTokenProgramA, TAccountTokenProgramB, TAccountMemoProgram, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountTokenMintA, TAccountTokenMintB, TAccountTokenOwnerAccountA, TAccountTokenOwnerAccountB, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTickArrayLower, TAccountTickArrayUpper\>

> **IncreaseLiquidityV2Input**\<`TAccountWhirlpool`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenProgramA** *extends* `string` = `string`

• **TAccountTokenProgramB** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

• **TAccountTokenOwnerAccountA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountB** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTickArrayLower** *extends* `string` = `string`

• **TAccountTickArrayUpper** *extends* `string` = `string`

## Type declaration

### liquidityAmount

> **liquidityAmount**: [`IncreaseLiquidityV2InstructionDataArgs`](IncreaseLiquidityV2InstructionDataArgs.md)\[`"liquidityAmount"`\]

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### position

> **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### remainingAccountsInfo

> **remainingAccountsInfo**: [`IncreaseLiquidityV2InstructionDataArgs`](IncreaseLiquidityV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### tickArrayLower

> **tickArrayLower**: `Address`\<`TAccountTickArrayLower`\>

### tickArrayUpper

> **tickArrayUpper**: `Address`\<`TAccountTickArrayUpper`\>

### tokenMaxA

> **tokenMaxA**: [`IncreaseLiquidityV2InstructionDataArgs`](IncreaseLiquidityV2InstructionDataArgs.md)\[`"tokenMaxA"`\]

### tokenMaxB

> **tokenMaxB**: [`IncreaseLiquidityV2InstructionDataArgs`](IncreaseLiquidityV2InstructionDataArgs.md)\[`"tokenMaxB"`\]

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

ts-sdk/client/dist/generated/instructions/increaseLiquidityV2.d.ts:38
