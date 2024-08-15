[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / UpdateFeesAndRewardsInstruction

# Type Alias: UpdateFeesAndRewardsInstruction\<TProgram, TAccountWhirlpool, TAccountPosition, TAccountTickArrayLower, TAccountTickArrayUpper, TRemainingAccounts\>

> **UpdateFeesAndRewardsInstruction**\<`TProgram`, `TAccountWhirlpool`, `TAccountPosition`, `TAccountTickArrayLower`, `TAccountTickArrayUpper`, `TRemainingAccounts`\>: `IInstruction`\<`TProgram`\> & `IInstructionWithData`\<`Uint8Array`\> & `IInstructionWithAccounts`\<[`TAccountWhirlpool` *extends* `string` ? `WritableAccount`\<`TAccountWhirlpool`\> : `TAccountWhirlpool`, `TAccountPosition` *extends* `string` ? `WritableAccount`\<`TAccountPosition`\> : `TAccountPosition`, `TAccountTickArrayLower` *extends* `string` ? `ReadonlyAccount`\<`TAccountTickArrayLower`\> : `TAccountTickArrayLower`, `TAccountTickArrayUpper` *extends* `string` ? `ReadonlyAccount`\<`TAccountTickArrayUpper`\> : `TAccountTickArrayUpper`, `...TRemainingAccounts`]\>

## Type Parameters

• **TProgram** *extends* `string` = *typeof* [`WHIRLPOOL_PROGRAM_ADDRESS`](../variables/WHIRLPOOL_PROGRAM_ADDRESS.md)

• **TAccountWhirlpool** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountPosition** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTickArrayLower** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TAccountTickArrayUpper** *extends* `string` \| `IAccountMeta`\<`string`\> = `string`

• **TRemainingAccounts** *extends* readonly `IAccountMeta`\<`string`\>[] = []

## Defined in

ts-sdk/client/dist/generated/instructions/updateFeesAndRewards.d.ts:3
