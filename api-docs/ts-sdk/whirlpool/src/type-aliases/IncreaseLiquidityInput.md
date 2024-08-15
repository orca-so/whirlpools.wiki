[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / IncreaseLiquidityInput

# Type Alias: IncreaseLiquidityInput\<TAccountWhirlpool, TAccountTokenProgram, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountTokenOwnerAccountA, TAccountTokenOwnerAccountB, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTickArrayLower, TAccountTickArrayUpper\>

> **IncreaseLiquidityInput**\<`TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountTokenOwnerAccountA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountTokenOwnerAccountA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountB** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTickArrayLower** *extends* `string` = `string`

• **TAccountTickArrayUpper** *extends* `string` = `string`

## Type declaration

### liquidityAmount

> **liquidityAmount**: [`IncreaseLiquidityInstructionDataArgs`](IncreaseLiquidityInstructionDataArgs.md)\[`"liquidityAmount"`\]

### position

> **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### tickArrayLower

> **tickArrayLower**: `Address`\<`TAccountTickArrayLower`\>

### tickArrayUpper

> **tickArrayUpper**: `Address`\<`TAccountTickArrayUpper`\>

### tokenMaxA

> **tokenMaxA**: [`IncreaseLiquidityInstructionDataArgs`](IncreaseLiquidityInstructionDataArgs.md)\[`"tokenMaxA"`\]

### tokenMaxB

> **tokenMaxB**: [`IncreaseLiquidityInstructionDataArgs`](IncreaseLiquidityInstructionDataArgs.md)\[`"tokenMaxB"`\]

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

ts-sdk/client/dist/generated/instructions/increaseLiquidity.d.ts:31
