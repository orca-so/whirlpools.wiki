[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeFeeTierAsyncInput

# Type Alias: InitializeFeeTierAsyncInput\<TAccountConfig, TAccountFeeTier, TAccountFunder, TAccountFeeAuthority, TAccountSystemProgram\>

> **InitializeFeeTierAsyncInput**\<`TAccountConfig`, `TAccountFeeTier`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>: `object`

## Type Parameters

• **TAccountConfig** *extends* `string` = `string`

• **TAccountFeeTier** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountFeeAuthority** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

## Type declaration

### config

> **config**: `Address`\<`TAccountConfig`\>

### defaultFeeRate

> **defaultFeeRate**: [`InitializeFeeTierInstructionDataArgs`](InitializeFeeTierInstructionDataArgs.md)\[`"defaultFeeRate"`\]

### feeAuthority

> **feeAuthority**: `TransactionSigner`\<`TAccountFeeAuthority`\>

### feeTier?

> `optional` **feeTier**: `Address`\<`TAccountFeeTier`\>

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

### tickSpacing

> **tickSpacing**: [`InitializeFeeTierInstructionDataArgs`](InitializeFeeTierInstructionDataArgs.md)\[`"tickSpacing"`\]

## Defined in

ts-sdk/client/dist/generated/instructions/initializeFeeTier.d.ts:23
