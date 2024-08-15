[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializePoolInstruction

# Function: getInitializePoolInstruction()

> **getInitializePoolInstruction**\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>(`input`): [`InitializePoolInstruction`](../type-aliases/InitializePoolInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string`

• **TAccountTokenMintA** *extends* `string`

• **TAccountTokenMintB** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountTokenVaultA** *extends* `string`

• **TAccountTokenVaultB** *extends* `string`

• **TAccountFeeTier** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

• **TAccountRent** *extends* `string`

## Parameters

• **input**: [`InitializePoolInput`](../type-aliases/InitializePoolInput.md)\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Returns

[`InitializePoolInstruction`](../type-aliases/InitializePoolInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePool.d.ts:64
