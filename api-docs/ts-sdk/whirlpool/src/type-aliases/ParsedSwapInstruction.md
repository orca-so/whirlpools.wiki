[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSwapInstruction

# Type Alias: ParsedSwapInstruction\<TProgram, TAccountMetas\>

> **ParsedSwapInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.oracle

> **oracle**: `TAccountMetas`\[`10`\]

### accounts.tickArray0

> **tickArray0**: `TAccountMetas`\[`7`\]

### accounts.tickArray1

> **tickArray1**: `TAccountMetas`\[`8`\]

### accounts.tickArray2

> **tickArray2**: `TAccountMetas`\[`9`\]

### accounts.tokenAuthority

> **tokenAuthority**: `TAccountMetas`\[`1`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`3`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`5`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`0`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`4`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`2`\]

### data

> **data**: [`SwapInstructionData`](SwapInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swap.d.ts:73
