[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializePoolInstructionAsync

# Function: getInitializePoolInstructionAsync()

> **getInitializePoolInstructionAsync**\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>(`input`): `Promise`\<[`InitializePoolInstruction`](../type-aliases/InitializePoolInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>\>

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

• **input**: [`InitializePoolAsyncInput`](../type-aliases/InitializePoolAsyncInput.md)\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Returns

`Promise`\<[`InitializePoolInstruction`](../type-aliases/InitializePoolInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePool.d.ts:47
