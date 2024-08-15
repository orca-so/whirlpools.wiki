[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetCollectProtocolFeesAuthorityInstruction

# Type Alias: ParsedSetCollectProtocolFeesAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetCollectProtocolFeesAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TAccountMetas`\[`1`\]

### accounts.newCollectProtocolFeesAuthority

> **newCollectProtocolFeesAuthority**: `TAccountMetas`\[`2`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### data

> **data**: [`SetCollectProtocolFeesAuthorityInstructionData`](SetCollectProtocolFeesAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setCollectProtocolFeesAuthority.d.ts:22
