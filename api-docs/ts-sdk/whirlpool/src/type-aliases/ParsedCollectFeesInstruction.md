[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedCollectFeesInstruction

# Type Alias: ParsedCollectFeesInstruction\<TProgram, TAccountMetas\>

> **ParsedCollectFeesInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.position

> **position**: `TAccountMetas`\[`2`\]

### accounts.positionAuthority

> **positionAuthority**: `TAccountMetas`\[`1`\]

### accounts.positionTokenAccount

> **positionTokenAccount**: `TAccountMetas`\[`3`\]

### accounts.tokenOwnerAccountA

> **tokenOwnerAccountA**: `TAccountMetas`\[`4`\]

### accounts.tokenOwnerAccountB

> **tokenOwnerAccountB**: `TAccountMetas`\[`6`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`8`\]

### accounts.tokenVaultA

> **tokenVaultA**: `TAccountMetas`\[`5`\]

### accounts.tokenVaultB

> **tokenVaultB**: `TAccountMetas`\[`7`\]

### accounts.whirlpool

> **whirlpool**: `TAccountMetas`\[`0`\]

### data

> **data**: [`CollectFeesInstructionData`](CollectFeesInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectFees.d.ts:34
