[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializeConfigExtensionInstructionAsync

# Function: getInitializeConfigExtensionInstructionAsync()

> **getInitializeConfigExtensionInstructionAsync**\<`TAccountConfig`, `TAccountConfigExtension`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>(`input`): `Promise`\<[`InitializeConfigExtensionInstruction`](../type-aliases/InitializeConfigExtensionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountConfig`, `TAccountConfigExtension`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>\>

## Type Parameters

• **TAccountConfig** *extends* `string`

• **TAccountConfigExtension** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountFeeAuthority** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

## Parameters

• **input**: [`InitializeConfigExtensionAsyncInput`](../type-aliases/InitializeConfigExtensionAsyncInput.md)\<`TAccountConfig`, `TAccountConfigExtension`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>

## Returns

`Promise`\<[`InitializeConfigExtensionInstruction`](../type-aliases/InitializeConfigExtensionInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountConfig`, `TAccountConfigExtension`, `TAccountFunder`, `TAccountFeeAuthority`, `TAccountSystemProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeConfigExtension.d.ts:25
