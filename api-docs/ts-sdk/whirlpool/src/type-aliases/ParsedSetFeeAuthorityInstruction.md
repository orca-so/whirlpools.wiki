[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetFeeAuthorityInstruction

# Type Alias: ParsedSetFeeAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetFeeAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.feeAuthority

> **feeAuthority**: `TAccountMetas`\[`1`\]

### accounts.newFeeAuthority

> **newFeeAuthority**: `TAccountMetas`\[`2`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetFeeAuthorityInstructionData`](SetFeeAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setFeeAuthority.d.ts:22
