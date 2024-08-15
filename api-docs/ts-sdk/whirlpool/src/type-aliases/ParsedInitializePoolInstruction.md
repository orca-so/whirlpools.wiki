[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializePoolInstruction

# Type Alias: ParsedInitializePoolInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializePoolInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.feeTier

> **feeTier**: `TAccountMetas`\[`7`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`3`\]

### accounts.rent

> **rent**: `TAccountMetas`\[`10`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`9`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`1`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`2`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`8`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`5`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`4`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`InitializePoolInstructionData`](InitializePoolInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePool.d.ts:65
