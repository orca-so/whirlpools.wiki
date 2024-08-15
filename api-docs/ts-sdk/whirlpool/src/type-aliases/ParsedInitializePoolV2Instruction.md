[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializePoolV2Instruction

# Type Alias: ParsedInitializePoolV2Instruction\<TProgram, TAccountMetas\>

> **ParsedInitializePoolV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.feeTier

> **feeTier**: `TAccountMetas`\[`9`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`5`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`13`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`12`\]

### accounts.tokenBadgeA

> **tokenBadgeA**: `TAccountMetas`\[`3`\]

### accounts.tokenBadgeB

> **tokenBadgeB**: `TAccountMetas`\[`4`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`1`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`2`\]

### accounts.tokenProgramA

> **tokenProgramA**: `TAccountMetas`\[`10`\]

### accounts.tokenProgramB

> **tokenProgramB**: `TAccountMetas`\[`11`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`8`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`6`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`InitializePoolV2InstructionData`](InitializePoolV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePoolV2.d.ts:70
