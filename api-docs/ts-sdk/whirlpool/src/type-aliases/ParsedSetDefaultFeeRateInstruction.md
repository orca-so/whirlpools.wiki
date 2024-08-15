[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetDefaultFeeRateInstruction

# Type Alias: ParsedSetDefaultFeeRateInstruction\<TProgram, TAccountMetas\>

> **ParsedSetDefaultFeeRateInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.feeAuthority

> **feeAuthority**: `TAccountMetas`\[`2`\]

### accounts.feeTier

> **feeTier**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetDefaultFeeRateInstructionData`](SetDefaultFeeRateInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultFeeRate.d.ts:26
