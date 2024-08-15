[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializePositionBundleInstructionAsync

# Function: getInitializePositionBundleInstructionAsync()

> **getInitializePositionBundleInstructionAsync**\<`TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>(`input`): `Promise`\<[`InitializePositionBundleInstruction`](../type-aliases/InitializePositionBundleInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>\>

## Type Parameters

• **TAccountPositionBundle** *extends* `string`

• **TAccountPositionBundleMint** *extends* `string`

• **TAccountPositionBundleTokenAccount** *extends* `string`

• **TAccountPositionBundleOwner** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

• **TAccountRent** *extends* `string`

• **TAccountAssociatedTokenProgram** *extends* `string`

## Parameters

• **input**: [`InitializePositionBundleAsyncInput`](../type-aliases/InitializePositionBundleAsyncInput.md)\<`TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>

## Returns

`Promise`\<[`InitializePositionBundleInstruction`](../type-aliases/InitializePositionBundleInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountPositionBundle`, `TAccountPositionBundleMint`, `TAccountPositionBundleTokenAccount`, `TAccountPositionBundleOwner`, `TAccountFunder`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`, `TAccountAssociatedTokenProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializePositionBundle.d.ts:33
