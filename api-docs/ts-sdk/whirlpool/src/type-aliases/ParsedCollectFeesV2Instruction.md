[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCollectFeesV2Instruction

# Type Alias: ParsedCollectFeesV2Instruction\<TProgram, TAccountMetas\>

> **ParsedCollectFeesV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`12`\]

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`1`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`3`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`4`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`5`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`6`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`8`\]

### accounts.tokenProgramA

> **tokenProgramA**: `TAccountMetas`\[`10`\]

### accounts.tokenProgramB

> **tokenProgramB**: `TAccountMetas`\[`11`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`9`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`CollectFeesV2InstructionData`](CollectFeesV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectFeesV2.d.ts:47
