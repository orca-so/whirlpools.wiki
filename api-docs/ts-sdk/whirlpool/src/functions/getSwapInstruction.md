[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getSwapInstruction

# Function: getSwapInstruction()

> **getSwapInstruction**\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>(`input`): [`SwapInstruction`](../type-aliases/SwapInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>

## Type Parameters

• **TAccountTokenProgram** *extends* `string`

• **TAccountTokenAuthority** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountTokenOwnerAccountA** *extends* `string`

• **TAccountTokenVaultA** *extends* `string`

• **TAccountTokenOwnerAccountB** *extends* `string`

• **TAccountTokenVaultB** *extends* `string`

• **TAccountTickArray0** *extends* `string`

• **TAccountTickArray1** *extends* `string`

• **TAccountTickArray2** *extends* `string`

• **TAccountOracle** *extends* `string`

## Parameters

• **input**: [`SwapInput`](../type-aliases/SwapInput.md)\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>

## Returns

[`SwapInstruction`](../type-aliases/SwapInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpool`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTickArray0`, `TAccountTickArray1`, `TAccountTickArray2`, `TAccountOracle`\>

## Defined in

ts-sdk/client/dist/generated/instructions/swap.d.ts:72
