[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializePoolV2InstructionAsync

# Function: getInitializePoolV2InstructionAsync()

> **getInitializePoolV2InstructionAsync**\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenBadgeA`, `TAccountTokenBadgeB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountSystemProgram`, `TAccountRent`\>(`input`): `Promise`\<[`InitializePoolV2Instruction`](../type-aliases/InitializePoolV2Instruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenBadgeA`, `TAccountTokenBadgeB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountSystemProgram`, `TAccountRent`\>\>

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string`

• **TAccountTokenMintA** *extends* `string`

• **TAccountTokenMintB** *extends* `string`

• **TAccountTokenBadgeA** *extends* `string`

• **TAccountTokenBadgeB** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountTokenVaultA** *extends* `string`

• **TAccountTokenVaultB** *extends* `string`

• **TAccountFeeTier** *extends* `string`

• **TAccountTokenProgramA** *extends* `string`

• **TAccountTokenProgramB** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

• **TAccountRent** *extends* `string`

## Parameters

• **input**: [`InitializePoolV2AsyncInput`](../type-aliases/InitializePoolV2AsyncInput.md)\<`TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenBadgeA`, `TAccountTokenBadgeB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountSystemProgram`, `TAccountRent`\>

## Returns

`Promise`\<[`InitializePoolV2Instruction`](../type-aliases/InitializePoolV2Instruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenBadgeA`, `TAccountTokenBadgeB`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountTokenVaultA`, `TAccountTokenVaultB`, `TAccountFeeTier`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountSystemProgram`, `TAccountRent`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePoolV2.d.ts:50
