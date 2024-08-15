[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCollectProtocolFeesInstruction

# Type Alias: ParsedCollectProtocolFeesInstruction\<TProgram, TAccountMetas\>

> **ParsedCollectProtocolFeesInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TAccountMetas`\[`2`\]

### accounts.tokenDestinationA

> **tokenDestinationA**: `TAccountMetas`\[`5`\]

### accounts.tokenDestinationB

> **tokenDestinationB**: `TAccountMetas`\[`6`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`3`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`4`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`CollectProtocolFeesInstructionData`](CollectProtocolFeesInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFees.d.ts:32
