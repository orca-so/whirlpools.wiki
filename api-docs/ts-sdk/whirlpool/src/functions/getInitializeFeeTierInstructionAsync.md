[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializeFeeTierInstructionAsync

# Function: getInitializeFeeTierInstructionAsync()

> **getInitializeFeeTierInstructionAsync**\<`TAccountConfig`, `TAccountFeeTier`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>(`input`): `Promise`\<[`InitializeFeeTierInstruction`](../type-aliases/InitializeFeeTierInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountConfig`, `TAccountFeeTier`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>\>

## Type Parameters

• **TAccountConfig** *extends* `string`

• **TAccountFeeTier** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountFeeAuthority** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

## Parameters

• **input**: [`InitializeFeeTierAsyncInput`](../type-aliases/InitializeFeeTierAsyncInput.md)\<`TAccountConfig`, `TAccountFeeTier`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>

## Returns

`Promise`\<[`InitializeFeeTierInstruction`](../type-aliases/InitializeFeeTierInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountConfig`, `TAccountFeeTier`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeFeeTier.d.ts:32
