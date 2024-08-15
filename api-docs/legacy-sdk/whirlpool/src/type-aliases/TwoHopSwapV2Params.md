[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / TwoHopSwapV2Params

# Type Alias: TwoHopSwapV2Params

> **TwoHopSwapV2Params**: `TwoHopSwapInput` & `object`

Parameters to execute a two-hop swap on a Whirlpool.

## Type declaration

### oracleOne

> **oracleOne**: `PublicKey`

### oracleTwo

> **oracleTwo**: `PublicKey`

### tokenAuthority

> **tokenAuthority**: `PublicKey`

### tokenMintInput

> **tokenMintInput**: `PublicKey`

### tokenMintIntermediate

> **tokenMintIntermediate**: `PublicKey`

### tokenMintOutput

> **tokenMintOutput**: `PublicKey`

### tokenOwnerAccountInput

> **tokenOwnerAccountInput**: `PublicKey`

### tokenOwnerAccountOutput

> **tokenOwnerAccountOutput**: `PublicKey`

### tokenProgramInput

> **tokenProgramInput**: `PublicKey`

### tokenProgramIntermediate

> **tokenProgramIntermediate**: `PublicKey`

### tokenProgramOutput

> **tokenProgramOutput**: `PublicKey`

### tokenTransferHookAccountsInput?

> `optional` **tokenTransferHookAccountsInput**: `AccountMeta`[]

### tokenTransferHookAccountsIntermediate?

> `optional` **tokenTransferHookAccountsIntermediate**: `AccountMeta`[]

### tokenTransferHookAccountsOutput?

> `optional` **tokenTransferHookAccountsOutput**: `AccountMeta`[]

### tokenVaultOneInput

> **tokenVaultOneInput**: `PublicKey`

### tokenVaultOneIntermediate

> **tokenVaultOneIntermediate**: `PublicKey`

### tokenVaultTwoIntermediate

> **tokenVaultTwoIntermediate**: `PublicKey`

### tokenVaultTwoOutput

> **tokenVaultTwoOutput**: `PublicKey`

### whirlpoolOne

> **whirlpoolOne**: `PublicKey`

### whirlpoolTwo

> **whirlpoolTwo**: `PublicKey`

## Param

PublicKey for the whirlpool that the swap-one will occur on

## Param

PublicKey for the whirlpool that the swap-two will occur on

## Param

PublicKey for the input token mint.

## Param

PublicKey for the intermediate token mint.

## Param

PublicKey for the output token mint.

## Param

PublicKey for the input token owner account.

## Param

PublicKey for the output token owner account.

## Param

PublicKey for the input token vault of whirlpoolOne.

## Param

PublicKey for the intermediate token vault of whirlpoolOne.

## Param

PublicKey for the intermediate token vault of whirlpoolTwo.

## Param

PublicKey for the output token vault of whirlpoolTwo.

## Param

AccountMeta[] for the input token transfer hook accounts.

## Param

AccountMeta[] for the intermediate token transfer hook accounts.

## Param

AccountMeta[] for the output token transfer hook accounts.

## Param

PublicKey for the oracle account for this whirlpoolOne.

## Param

PublicKey for the oracle account for this whirlpoolTwo.

## Param

authority to withdraw tokens from the input token account

## Param

Parameters in TwoHopSwapInput

## Defined in

[legacy-sdk/whirlpool/src/instructions/v2/two-hop-swap-ix.ts:36](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/instructions/v2/two-hop-swap-ix.ts#L36)
