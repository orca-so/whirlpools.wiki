[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedTwoHopSwapInstruction

# Type Alias: ParsedTwoHopSwapInstruction\<TProgram, TAccountMetas\>

> **ParsedTwoHopSwapInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.oracleOne

> **oracleOne**: `TAccountMetas`\[`18`\]

### accounts.oracleTwo

> **oracleTwo**: `TAccountMetas`\[`19`\]

### accounts.tickArrayOne0

> **tickArrayOne0**: `TAccountMetas`\[`12`\]

### accounts.tickArrayOne1

> **tickArrayOne1**: `TAccountMetas`\[`13`\]

### accounts.tickArrayOne2

> **tickArrayOne2**: `TAccountMetas`\[`14`\]

### accounts.tickArrayTwo0

> **tickArrayTwo0**: `TAccountMetas`\[`15`\]

### accounts.tickArrayTwo1

> **tickArrayTwo1**: `TAccountMetas`\[`16`\]

### accounts.tickArrayTwo2

> **tickArrayTwo2**: `TAccountMetas`\[`17`\]

### accounts.tokenAuthority

> **tokenAuthority**: `TAccountMetas`\[`1`\]

### accounts.tokenOwnerAccountOneA

> **tokenOwnerAccountOneA**: `TAccountMetas`\[`4`\]

### accounts.tokenOwnerAccountOneB

> **tokenOwnerAccountOneB**: `TAccountMetas`\[`6`\]

### accounts.tokenOwnerAccountTwoA

> **tokenOwnerAccountTwoA**: `TAccountMetas`\[`8`\]

### accounts.tokenOwnerAccountTwoB

> **tokenOwnerAccountTwoB**: `TAccountMetas`\[`10`\]

### accounts.tokenProgram

> **tokenProgram**: `TAccountMetas`\[`0`\]

### accounts.tokenVaultOneA

> **tokenVaultOneA**: `TAccountMetas`\[`5`\]

### accounts.tokenVaultOneB

> **tokenVaultOneB**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultTwoA

> **tokenVaultTwoA**: `TAccountMetas`\[`9`\]

### accounts.tokenVaultTwoB

> **tokenVaultTwoB**: `TAccountMetas`\[`11`\]

### accounts.whirlpoolOne

> **whirlpoolOne**: `TAccountMetas`\[`2`\]

### accounts.whirlpoolTwo

> **whirlpoolTwo**: `TAccountMetas`\[`3`\]

### data

> **data**: [`TwoHopSwapInstructionData`](TwoHopSwapInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwap.d.ts:108
