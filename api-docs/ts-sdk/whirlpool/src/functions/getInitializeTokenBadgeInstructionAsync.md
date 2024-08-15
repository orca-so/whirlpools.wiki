[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializeTokenBadgeInstructionAsync

# Function: getInitializeTokenBadgeInstructionAsync()

> **getInitializeTokenBadgeInstructionAsync**\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountFunder`, `TAccountSystemProgram`\>(`input`): `Promise`\<[`InitializeTokenBadgeInstruction`](../type-aliases/InitializeTokenBadgeInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountFunder`, `TAccountSystemProgram`\>\>

## Type Parameters

• **TAccountWhirlpoolsConfig** *extends* `string`

• **TAccountWhirlpoolsConfigExtension** *extends* `string`

• **TAccountTokenBadgeAuthority** *extends* `string`

• **TAccountTokenMint** *extends* `string`

• **TAccountTokenBadge** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

## Parameters

• **input**: [`InitializeTokenBadgeAsyncInput`](../type-aliases/InitializeTokenBadgeAsyncInput.md)\<`TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountFunder`, `TAccountSystemProgram`\>

## Returns

`Promise`\<[`InitializeTokenBadgeInstruction`](../type-aliases/InitializeTokenBadgeInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpoolsConfig`, `TAccountWhirlpoolsConfigExtension`, `TAccountTokenBadgeAuthority`, `TAccountTokenMint`, `TAccountTokenBadge`, `TAccountFunder`, `TAccountSystemProgram`\>\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeTokenBadge.d.ts:29
