[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedDecreaseLiquidityInstruction

# Type Alias: ParsedDecreaseLiquidityInstruction\<TProgram, TAccountMetas\>

> **ParsedDecreaseLiquidityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.position

> **position**: `TAccountMetas`\[`3`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`2`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`4`\]

### accounts.tickArrayLower

> **tickArrayLower**: `TAccountMetas`\[`9`\]

### accounts.tickArrayUpper

> **tickArrayUpper**: `TAccountMetas`\[`10`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`5`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`6`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`1`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`8`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`DecreaseLiquidityInstructionData`](DecreaseLiquidityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/decreaseLiquidity.d.ts:48
