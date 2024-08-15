[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [ts-sdk/whirlpool/src](../README.md) / CollectFeesV2Input

# Type Alias: CollectFeesV2Input\<TAccountWhirlpool, TAccountPositionAuthority, TAccountPosition, TAccountPositionTokenAccount, TAccountTokenMintA, TAccountTokenMintB, TAccountTokenOwnerAccountA, TAccountTokenVaultA, TAccountTokenOwnerAccountB, TAccountTokenVaultB, TAccountTokenProgramA, TAccountTokenProgramB, TAccountMemoProgram\>

> **CollectFeesV2Input**\<`TAccountWhirlpool`, `TAccountPositionAuthority`, `TAccountPosition`, `TAccountPositionTokenAccount`, `TAccountTokenMintA`, `TAccountTokenMintB`, `TAccountTokenOwnerAccountA`, `TAccountTokenVaultA`, `TAccountTokenOwnerAccountB`, `TAccountTokenVaultB`, `TAccountTokenProgramA`, `TAccountTokenProgramB`, `TAccountMemoProgram`\>: `object`

## Type Parameters

• **TAccountWhirlpool** *extends* `string` = `string`

• **TAccountPositionAuthority** *extends* `string` = `string`

• **TAccountPosition** *extends* `string` = `string`

• **TAccountPositionTokenAccount** *extends* `string` = `string`

• **TAccountTokenMintA** *extends* `string` = `string`

• **TAccountTokenMintB** *extends* `string` = `string`

• **TAccountTokenOwnerAccountA** *extends* `string` = `string`

• **TAccountTokenVaultA** *extends* `string` = `string`

• **TAccountTokenOwnerAccountB** *extends* `string` = `string`

• **TAccountTokenVaultB** *extends* `string` = `string`

• **TAccountTokenProgramA** *extends* `string` = `string`

• **TAccountTokenProgramB** *extends* `string` = `string`

• **TAccountMemoProgram** *extends* `string` = `string`

## Type declaration

### memoProgram?

> `optional` **memoProgram**: `Address`\<`TAccountMemoProgram`\>

### position

> **position**: `Address`\<`TAccountPosition`\>

### positionAuthority

> **positionAuthority**: `TransactionSigner`\<`TAccountPositionAuthority`\>

### positionTokenAccount

> **positionTokenAccount**: `Address`\<`TAccountPositionTokenAccount`\>

### remainingAccountsInfo

> **remainingAccountsInfo**: [`CollectFeesV2InstructionDataArgs`](CollectFeesV2InstructionDataArgs.md)\[`"remainingAccountsInfo"`\]

### tokenMintA

> **tokenMintA**: `Address`\<`TAccountTokenMintA`\>

### tokenMintB

> **tokenMintB**: `Address`\<`TAccountTokenMintB`\>

### tokenOwnerAccountA

> **tokenOwnerAccountA**: `Address`\<`TAccountTokenOwnerAccountA`\>

### tokenOwnerAccountB

> **tokenOwnerAccountB**: `Address`\<`TAccountTokenOwnerAccountB`\>

### tokenProgramA

> **tokenProgramA**: `Address`\<`TAccountTokenProgramA`\>

### tokenProgramB

> **tokenProgramB**: `Address`\<`TAccountTokenProgramB`\>

### tokenVaultA

> **tokenVaultA**: `Address`\<`TAccountTokenVaultA`\>

### tokenVaultB

> **tokenVaultB**: `Address`\<`TAccountTokenVaultB`\>

### whirlpool

> **whirlpool**: `Address`\<`TAccountWhirlpool`\>

## Defined in

ts-sdk/client/dist/generated/instructions/collectFeesV2.d.ts:30
