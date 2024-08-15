[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getInitializeRewardInstruction

# Function: getInitializeRewardInstruction()

> **getInitializeRewardInstruction**\<`TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>(`input`): [`InitializeRewardInstruction`](../type-aliases/InitializeRewardInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Type Parameters

• **TAccountRewardAuthority** *extends* `string`

• **TAccountFunder** *extends* `string`

• **TAccountWhirlpool** *extends* `string`

• **TAccountRewardMint** *extends* `string`

• **TAccountRewardVault** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

• **TAccountSystemProgram** *extends* `string`

• **TAccountRent** *extends* `string`

## Parameters

• **input**: [`InitializeRewardInput`](../type-aliases/InitializeRewardInput.md)\<`TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Returns

[`InitializeRewardInstruction`](../type-aliases/InitializeRewardInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountRewardAuthority`, `TAccountFunder`, `TAccountWhirlpool`, `TAccountRewardMint`, `TAccountRewardVault`, `TAccountTokenProgram`, `TAccountSystemProgram`, `TAccountRent`\>

## Defined in

ts-sdk/client/dist/generated/instructions/initializeReward.d.ts:35
