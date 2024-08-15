[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CollectProtocolFeesV2Input

# Type Alias: CollectProtocolFeesV2Input\<TAccountWhirlpoolsConfig, TAccountWhirlpool, TAccountCollectProtocolFeesAuthority, TAccountTokenMintA, TAccountTokenMintB, TAccountTokenVaultA, TAccountTokenVaultB, TAccountTokenDestinationA, TAccountTokenDestinationB, TAccountTokenProgramA, TAccountTokenProgramB, TAccountMemoProgram\>

> **CollectProtocolFeesV2Input**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpool`, `TAccountCollectProtocolFeesAuthority`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountTokenDestinationA`, `TAccountTokenDestinationB`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountCollectProtocolFeesAuthority** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTokenDestinationA** *extends* `string` = `string`

• **TAccountTokenDestinationB** *extends* `string` = `string`

• **TAccountTokenProgramA** *extends* `string` = `string`

• **TAccountTokenProgramB** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: `TransactionSigner`\<`TAccountCollectProtocolFeesAuthority`\>

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### remainingAccountsInfo

> **remainingAccountsInfo**: [`CollectProtocolFeesV2InstructionDataArgs`](CollectProtocolFeesV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### tokenDestinationA

> **tokenDestinationA**: `Address`\<`TAccountTokenDestinationA`\>

### tokenDestinationB

> **tokenDestinationB**: `Address`\<`TAccountTokenDestinationB`\>

### tokenMintA

> **tokenMintA**: `Address`\<`TAccountTokenMintA`\>

### tokenMintB

> **tokenMintB**: `Address`\<`TAccountTokenMintB`\>

### tokenProgramA

> **tokenProgramA**: `Address`\<`TAccountTokenProgramA`\>

### tokenProgramB

> **tokenProgramB**: `Address`\<`TAccountTokenProgramB`\>

### tokenVaultA

> **tokenVaultA**: `Address`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `Address`\<`TAccountTokenVaultB`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectProtocolFeesV2.d.ts:29
