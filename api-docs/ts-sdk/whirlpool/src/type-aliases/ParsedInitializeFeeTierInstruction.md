[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeFeeTierInstruction

# Type Alias: ParsedInitializeFeeTierInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeFeeTierInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.config

> **config**: `TAccountMetas`\[`0`\]

### accounts.feeAuthority

> **feeAuthority**: `TAccountMetas`\[`3`\]

### accounts.feeTier

> **feeTier**: `TAccountMetas`\[`1`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`2`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`4`\]

### data

> **data**: [`InitializeFeeTierInstructionData`](InitializeFeeTierInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeFeeTier.d.ts:43
