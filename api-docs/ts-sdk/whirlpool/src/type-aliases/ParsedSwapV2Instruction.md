[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSwapV2Instruction

# Type Alias: ParsedSwapV2Instruction\<TProgram, TAccountMetas\>

> **ParsedSwapV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`2`\]

### accounts.oracle

> **oracle**: `TAccountMetas`\[`14`\]

### accounts.tickArray0

> **tickArray0**: `TAccountMetas`\[`11`\]

### accounts.tickArray1

> **tickArray1**: `TAccountMetas`\[`12`\]

### accounts.tickArray2

> **tickArray2**: `TAccountMetas`\[`13`\]

### accounts.tokenAuthority

> **tokenAuthority**: `TAccountMetas`\[`3`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`5`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`6`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`7`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`9`\]

### accounts.tokenProgramA

> **tokenProgramA**: `TAccountMetas`\[`0`\]

### accounts.tokenProgramB

> **tokenProgramB**: `TAccountMetas`\[`1`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`8`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`10`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`4`\]

### data

> **data**: [`SwapV2InstructionData`](SwapV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swapV2.d.ts:90
