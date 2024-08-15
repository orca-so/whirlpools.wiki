[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializePoolV2AsyncInput

# Type Alias: InitializePoolV2AsyncInput\<TAccountWhirlpoolsConfig, TAccountTokenMintA, TAccountTokenMintB, TAccountTokenBadgeA, TAccountTokenBadgeB, TAccountFunder, TAccountWhirlpool, TAccountTokenVaultA, TAccountTokenVaultB, TAccountFeeTier, TAccountTokenProgramA, TAccountTokenProgramB, TAccountSystemProgram, TAccountRent\>

> **InitializePoolV2AsyncInput**\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenBadgeA`, `TAccountTokenBadgeB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountSystemProgram`, `TAccountRent`\>: `object`

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

• **TAccountTokenBadgeA** *extends* `string` = `string`

• **TAccountTokenBadgeB** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountFeeTier** *extends* `string` = `string`

• **TAccountTokenProgramA** *extends* `string` = `string`

• **TAccountTokenProgramB** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

• **TAccountRent** *extends* `string` = `string`

## Type declaration

### feeTier

> **feeTier**: `Address`\<`TAccountFeeTier`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### initialSqrtPrice

> **initialSqrtPrice**: [`InitializePoolV2InstructionDataArgs`](InitializePoolV2InstructionDataArgs.md)\[`"initialSqrtPrice"`\]

### rent?

> `optional` **rent**: `Address`\<`TAccountRent`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickSpacing

> **tickSpacing**: [`InitializePoolV2InstructionDataArgs`](InitializePoolV2InstructionDataArgs.md)\[`"tickSpacing"`\]

### tokenBadgeA?

> `optional` **tokenBadgeA**: `Address`\<`TAccountTokenBadgeA`\>

### tokenBadgeB?

> `optional` **tokenBadgeB**: `Address`\<`TAccountTokenBadgeB`\>

### tokenMintA

> **tokenMintA**: `Address`\<`TAccountTokenMintA`\>

### tokenMintB

> **tokenMintB**: `Address`\<`TAccountTokenMintB`\>

### tokenProgramA

> **tokenProgramA**: `Address`\<`TAccountTokenProgramA`\>

### tokenProgramB

> **tokenProgramB**: `Address`\<`TAccountTokenProgramB`\>

### tokenVaultA

> **tokenVaultA**: `TransactionSigner`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `TransactionSigner`\<`TAccountTokenVaultB`\>

### whirlpool?

> `optional` **whirlpool**: `Address`\<`TAccountWhirlpool`\>

### whirlpoolsConfig

> **whirlpoolsConfig**: `Address`\<`TAccountWhirlpoolsConfig`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePoolV2.d.ts:32
