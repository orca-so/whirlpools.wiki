[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / DecreaseLiquidityInput

# Type Alias: DecreaseLiquidityInput\<TAccountWhirlpool, TAccountTokenProgram, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountTokenOwnerAccountA, TAccountTokenOwnerAccountB, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTickArrayLower, TAccountTickArrayUpper\>

> **DecreaseLiquidityInput**\<`TAccountWhirlpool`, `TAccountTokenProgram`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountTokenOwnerAccountA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`\>: `object`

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

> **liquidityAmount**: [`DecreaseLiquidityInstructionDataArgs`](DecreaseLiquidityInstructionDataArgs.md)\[`"liquidityAmount"`\]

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

### tokenMinA

> **tokenMinA**: [`DecreaseLiquidityInstructionDataArgs`](DecreaseLiquidityInstructionDataArgs.md)\[`"tokenMinA"`\]

### tokenMinB

> **tokenMinB**: [`DecreaseLiquidityInstructionDataArgs`](DecreaseLiquidityInstructionDataArgs.md)\[`"tokenMinB"`\]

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

ts-sdk/client/dist/generated/instructions/decreaseLiquidity.d.ts:31
