[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getTwoHopSwapInstructionAsync

# Function: getTwoHopSwapInstructionAsync()

> **getTwoHopSwapInstructionAsync**\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenOwnerAccountOneA`, `TAccountTokenVaultOneA`, `TAccountTokenOwnerAccountOneB`, `TAccountTokenVaultOneB`, `TAccountTokenOwnerAccountTwoA`, `TAccountTokenVaultTwoA`, `TAccountTokenOwnerAccountTwoB`, `TAccountTokenVaultTwoB`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`\>(`input`): `Promise`\<[`TwoHopSwapInstruction`](../type-aliases/TwoHopSwapInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenOwnerAccountOneA`, `TAccountTokenVaultOneA`, `TAccountTokenOwnerAccountOneB`, `TAccountTokenVaultOneB`, `TAccountTokenOwnerAccountTwoA`, `TAccountTokenVaultTwoA`, `TAccountTokenOwnerAccountTwoB`, `TAccountTokenVaultTwoB`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`\>\>

## Type Parameters

• **TAccountTokenProgram** *extends* `string`

• **TAccountTokenAuthority** *extends* `string`

• **TAccountWhirlpoolOne** *extends* `string`

• **TAccountWhirlpoolTwo** *extends* `string`

• **TAccountTokenOwnerAccountOneA** *extends* `string`

• **TAccountTokenVaultOneA** *extends* `string`

• **TAccountTokenOwnerAccountOneB** *extends* `string`

• **TAccountTokenVaultOneB** *extends* `string`

• **TAccountTokenOwnerAccountTwoA** *extends* `string`

• **TAccountTokenVaultTwoA** *extends* `string`

• **TAccountTokenOwnerAccountTwoB** *extends* `string`

• **TAccountTokenVaultTwoB** *extends* `string`

• **TAccountTickArrayOne0** *extends* `string`

• **TAccountTickArrayOne1** *extends* `string`

• **TAccountTickArrayOne2** *extends* `string`

• **TAccountTickArrayTwo0** *extends* `string`

• **TAccountTickArrayTwo1** *extends* `string`

• **TAccountTickArrayTwo2** *extends* `string`

• **TAccountOracleOne** *extends* `string`

• **TAccountOracleTwo** *extends* `string`

## Parameters

• **input**: [`TwoHopSwapAsyncInput`](../type-aliases/TwoHopSwapAsyncInput.md)\<`TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenOwnerAccountOneA`, `TAccountTokenVaultOneA`, `TAccountTokenOwnerAccountOneB`, `TAccountTokenVaultOneB`, `TAccountTokenOwnerAccountTwoA`, `TAccountTokenVaultTwoA`, `TAccountTokenOwnerAccountTwoB`, `TAccountTokenVaultTwoB`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`\>

## Returns

`Promise`\<[`TwoHopSwapInstruction`](../type-aliases/TwoHopSwapInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountTokenProgram`, `TAccountTokenAuthority`, `TAccountWhirlpoolOne`, `TAccountWhirlpoolTwo`, `TAccountTokenOwnerAccountOneA`, `TAccountTokenVaultOneA`, `TAccountTokenOwnerAccountOneB`, `TAccountTokenVaultOneB`, `TAccountTokenOwnerAccountTwoA`, `TAccountTokenVaultTwoA`, `TAccountTokenOwnerAccountTwoB`, `TAccountTokenVaultTwoB`, `TAccountTickArrayOne0`, `TAccountTickArrayOne1`, `TAccountTickArrayOne2`, `TAccountTickArrayTwo0`, `TAccountTickArrayTwo1`, `TAccountTickArrayTwo2`, `TAccountOracleOne`, `TAccountOracleTwo`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/twoHopSwap.d.ts:77
