[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializePoolAsyncInput

# Type Alias: InitializePoolAsyncInput\<TAccountWhirlpoolsConfig, TAccountTokenMintA, TAccountTokenMintB, TAccountFunder, TAccountWhirlpool, TAccountTokenVaultA, TAccountTokenVaultB, TAccountFeeTier, TAccountTokenProgram, TAccountSystemProgram, TAccountRent\>

> **InitializePoolAsyncInput**\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountFeeTier** *extends* `string` = `string`

• **TAccountTokenProgram** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

## Type declaration

### feeTier

> **feeTier**: `Address`\<`TAccountFeeTier`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### initialSqrtPrice

> **initialSqrtPrice**: [`InitializePoolInstructionDataArgs`](InitializePoolInstructionDataArgs.md)\[`"initialSqrtPrice"`\]

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickSpacing

> **tickSpacing**: [`InitializePoolInstructionDataArgs`](InitializePoolInstructionDataArgs.md)\[`"tickSpacing"`\]

### tokenMintA

> **tokenMintA**: `Address`\<`TAccountTokenMintA`\>

### tokenMintB

> **tokenMintB**: `Address`\<`TAccountTokenMintB`\>

### tokenProgram?

> `optional` **tokenProgram**: `Address`\<`TAccountTokenProgram`\>

### tokenVaultA

> **tokenVaultA**: `TransactionSigner`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `TransactionSigner`\<`TAccountTokenVaultB`\>

### whirlpool?

> `optional` **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolBump

> **whirlpoolBump**: [`InitializePoolInstructionDataArgs`](InitializePoolInstructionDataArgs.md)\[`"whirlpoolBump"`\]

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePool.d.ts:31
