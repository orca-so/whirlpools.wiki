[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCollectProtocolFeesV2Instruction

# Type Alias: ParsedCollectProtocolFeesV2Instruction\<TProgram, TAccountMetas\>

> **ParsedCollectProtocolFeesV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TAccountMetas`\[`2`\]

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`11`\]

### accounts.tokenDestinationA

> **tokenDestinationA**: `TAccountMetas`\[`7`\]

### accounts.tokenDestinationB

> **tokenDestinationB**: `TAccountMetas`\[`8`\]

### accounts.tokenMintA

> **tokenMintA**: `TAccountMetas`\[`3`\]

### accounts.tokenMintB

> **tokenMintB**: `TAccountMetas`\[`4`\]

### accounts.tokenProgramA

> **tokenProgramA**: `TAccountMetas`\[`9`\]

### accounts.tokenProgramB

> **tokenProgramB**: `TAccountMetas`\[`10`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`5`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`6`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`CollectProtocolFeesV2InstructionData`](CollectProtocolFeesV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFeesV2.d.ts:45
