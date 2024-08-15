[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedDecreaseLiquidityV2Instruction

# Type Alias: ParsedDecreaseLiquidityV2Instruction\<TProgram, TAccountMetas\>

> **ParsedDecreaseLiquidityV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`3`\]

### accounts.position

> **position**: `TAccountMetas`\[`5`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`4`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`6`\]

### accounts.tickArrayLower

> **tickArrayLower**: `TAccountMetas`\[`13`\]

### accounts.tickArrayUpper

> **tickArrayUpper**: `TAccountMetas`\[`14`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`7`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`8`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`9`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`10`\]

### accounts.tokenProgramA

> **tokenProgramA**: `TAccountMetas`\[`1`\]

### accounts.tokenProgramB

> **tokenProgramB**: `TAccountMetas`\[`2`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`11`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`12`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`DecreaseLiquidityV2InstructionData`](DecreaseLiquidityV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/decreaseLiquidityV2.d.ts:60
