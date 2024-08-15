[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getSwapV2InstructionAsync

# Function: getSwapV2InstructionAsync()

> **getSwapV2InstructionAsync**\<`TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>(`input`): `Promise`\<[`SwapV2Instruction`](../type-aliases/SwapV2Instruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>\>

## Type Parameters

• **TAccountTokenProgramA** *extends* `string`

• **TAccountTokenProgramB** *extends* `string`

• **TAccountMemoProgram** *extends* `string`

• **TAccountTokenAuthority** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountTokenMintA** *extends* `string`

• **TAccountTokenMintB** *extends* `string`

• **TAccountTokenOwnerAccountA** *extends* `string`

• **TAccountTokenVaultA** *extends* `string`

• **TAccountTokenOwnerAccountB** *extends* `string`

• **TAccountTokenVaultB** *extends* `string`

• **TAccountTickArray0** *extends* `string`

• **TAccountTickArray1** *extends* `string`

• **TAccountTickArray2** *extends* `string`

• **TAccountOracle** *extends* `string`

## Parameters

• **input**: [`SwapV2AsyncInput`](../type-aliases/SwapV2AsyncInput.md)\<`TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>

## Returns

`Promise`\<[`SwapV2Instruction`](../type-aliases/SwapV2Instruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/swapV2.d.ts:65
