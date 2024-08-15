[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedTwoHopSwapV2Instruction

# Type Alias: ParsedTwoHopSwapV2Instruction\<TProgram, TAccountMetas\>

> **ParsedTwoHopSwapV2Instruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.memoProgram

> **memoProgram**: `TAccountMetas`\[`23`\]

### accounts.oracleOne

> **oracleOne**: `TAccountMetas`\[`21`\]

### accounts.oracleTwo

> **oracleTwo**: `TAccountMetas`\[`22`\]

### accounts.tickArrayOne0

> **tickArrayOne0**: `TAccountMetas`\[`15`\]

### accounts.tickArrayOne1

> **tickArrayOne1**: `TAccountMetas`\[`16`\]

### accounts.tickArrayOne2

> **tickArrayOne2**: `TAccountMetas`\[`17`\]

### accounts.tickArrayTwo0

> **tickArrayTwo0**: `TAccountMetas`\[`18`\]

### accounts.tickArrayTwo1

> **tickArrayTwo1**: `TAccountMetas`\[`19`\]

### accounts.tickArrayTwo2

> **tickArrayTwo2**: `TAccountMetas`\[`20`\]

### accounts.tokenAuthority

> **tokenAuthority**: `TAccountMetas`\[`14`\]

### accounts.tokenMintInput

> **tokenMintInput**: `TAccountMetas`\[`2`\]

### accounts.tokenMintIntermediate

> **tokenMintIntermediate**: `TAccountMetas`\[`3`\]

### accounts.tokenMintOutput

> **tokenMintOutput**: `TAccountMetas`\[`4`\]

### accounts.tokenOwnerAccountInput

> **tokenOwnerAccountInput**: `TAccountMetas`\[`8`\]

### accounts.tokenOwnerAccountOutput

> **tokenOwnerAccountOutput**: `TAccountMetas`\[`13`\]

### accounts.tokenProgramInput

> **tokenProgramInput**: `TAccountMetas`\[`5`\]

### accounts.tokenProgramIntermediate

> **tokenProgramIntermediate**: `TAccountMetas`\[`6`\]

### accounts.tokenProgramOutput

> **tokenProgramOutput**: `TAccountMetas`\[`7`\]

### accounts.tokenVaultOneInput

> **tokenVaultOneInput**: `TAccountMetas`\[`9`\]

### accounts.tokenVaultOneIntermediate

> **tokenVaultOneIntermediate**: `TAccountMetas`\[`10`\]

### accounts.tokenVaultTwoIntermediate

> **tokenVaultTwoIntermediate**: `TAccountMetas`\[`11`\]

### accounts.tokenVaultTwoOutput

> **tokenVaultTwoOutput**: `TAccountMetas`\[`12`\]

### accounts.whirlpoolOne

> **whirlpoolOne**: `TAccountMetas`\[`0`\]

### accounts.whirlpoolTwo

> **whirlpoolTwo**: `TAccountMetas`\[`1`\]

### data

> **data**: [`TwoHopSwapV2InstructionData`](TwoHopSwapV2InstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwapV2.d.ts:125
