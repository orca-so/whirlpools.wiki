[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / getCollectRewardInstruction

# Function: getCollectRewardInstruction()

> **getCollectRewardInstruction**\<`TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardVault`, `TAccountTokenProgram`\>(`input`): [`CollectRewardInstruction`](../type-aliases/CollectRewardInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardVault`, `TAccountTokenProgram`\>

## Type Parameters

• **TAccountWhirlpool** *extends* `string`

• **TAccountPositionAuthority** *extends* `string`

• **TAccountPosition** *extends* `string`

• **TAccountPositionTokenAccount** *extends* `string`

• **TAccountRewardOwnerAccount** *extends* `string`

• **TAccountRewardVault** *extends* `string`

• **TAccountTokenProgram** *extends* `string`

## Parameters

• **input**: [`CollectRewardInput`](../type-aliases/CollectRewardInput.md)\<`TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardVault`, `TAccountTokenProgram`\>

## Returns

[`CollectRewardInstruction`](../type-aliases/CollectRewardInstruction.md)\<*typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md), `TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountRewardOwnerAccount`, `TAccountRewardVault`, `TAccountTokenProgram`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectReward.d.ts:33
