[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedInitializeConfigExtensionInstruction

# Type Alias: ParsedInitializeConfigExtensionInstruction\<TProgram, TAccountMetas\>

> **ParsedInitializeConfigExtensionInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.config

> **config**: `TAccountMetas`\[`0`\]

### accounts.configExtension

> **configExtension**: `TAccountMetas`\[`1`\]

### accounts.feeAuthority

> **feeAuthority**: `TAccountMetas`\[`3`\]

### accounts.funder

> **funder**: `TAccountMetas`\[`2`\]

### accounts.systemProgram

> **systemProgram**: `TAccountMetas`\[`4`\]

### data

> **data**: [`InitializeConfigExtensionInstructionData`](InitializeConfigExtensionInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfigExtension.d.ts:34
