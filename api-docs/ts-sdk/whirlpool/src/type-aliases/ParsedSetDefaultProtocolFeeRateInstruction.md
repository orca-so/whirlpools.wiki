[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetDefaultProtocolFeeRateInstruction

# Type Alias: ParsedSetDefaultProtocolFeeRateInstruction\<TProgram, TAccountMetas\>

> **ParsedSetDefaultProtocolFeeRateInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.feeAuthority

> **feeAuthority**: `TAccountMetas`\[`1`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetDefaultProtocolFeeRateInstructionData`](SetDefaultProtocolFeeRateInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setDefaultProtocolFeeRate.d.ts:24
