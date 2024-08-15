[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / ParsedSetTokenBadgeAuthorityInstruction

# Type Alias: ParsedSetTokenBadgeAuthorityInstruction\<TProgram, TAccountMetas\>

> **ParsedSetTokenBadgeAuthorityInstruction**\<`TProgram`, `TAccountMetas`\>: `object`

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountMetas** *extends* readonly `IAccountMeta`[] = readonly `IAccountMeta`[]

## Type declaration

### accounts

> **accounts**: `object`

### accounts.configExtensionAuthority

> **configExtensionAuthority**: `TAccountMetas`\[`2`\]

### accounts.newTokenBadgeAuthority

> **newTokenBadgeAuthority**: `TAccountMetas`\[`3`\]

### accounts.whirlpoolsConfig

> **whirlpoolsConfig**: `TAccountMetas`\[`0`\]

### accounts.whirlpoolsConfigExtension

> **whirlpoolsConfigExtension**: `TAccountMetas`\[`1`\]

### data

> **data**: [`SetTokenBadgeAuthorityInstructionData`](SetTokenBadgeAuthorityInstructionData.md)

### programAddress

> **programAddress**: `Address`\<`TProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/setTokenBadgeAuthority.d.ts:24
