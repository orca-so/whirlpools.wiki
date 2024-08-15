[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / InitializeConfigInput

# Type Alias: InitializeConfigInput\<TAccountConfig, TAccountFunder, TAccountSystemProgram\>

> **InitializeConfigInput**\<`TAccountConfig`, `TAccountFunder`, `TAccountSystemProgram`\>: `object`

## Type Parameters

• **TAccountConfig** *extends* `string` = `string`

• **TAccountFunder** *extends* `string` = `string`

• **TAccountSystemProgram** *extends* `string` = `string`

## Type declaration

### collectProtocolFeesAuthority

> **collectProtocolFeesAuthority**: [`InitializeConfigInstructionDataArgs`](InitializeConfigInstructionDataArgs.md)\[`"collectProtocolFeesAuthority"`\]

### config

> **config**: `TransactionSigner`\<`TAccountConfig`\>

### defaultProtocolFeeRate

> **defaultProtocolFeeRate**: [`InitializeConfigInstructionDataArgs`](InitializeConfigInstructionDataArgs.md)\[`"defaultProtocolFeeRate"`\]

### feeAuthority

> **feeAuthority**: [`InitializeConfigInstructionDataArgs`](InitializeConfigInstructionDataArgs.md)\[`"feeAuthority"`\]

### funder

> **funder**: `TransactionSigner`\<`TAccountFunder`\>

### rewardEmissionsSuperAuthority

> **rewardEmissionsSuperAuthority**: [`InitializeConfigInstructionDataArgs`](InitializeConfigInstructionDataArgs.md)\[`"rewardEmissionsSuperAuthority"`\]

### systemProgram?

> `optional` **systemProgram**: `Address`\<`TAccountSystemProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfig.d.ts:25
