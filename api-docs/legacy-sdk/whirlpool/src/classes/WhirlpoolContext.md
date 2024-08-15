[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / WhirlpoolContext

# Class: WhirlpoolContext

Context for storing environment classes and objects for usage throughout the SDK

## Constructors

### new WhirlpoolContext()

> **new WhirlpoolContext**(`provider`, `wallet`, `program`, `fetcher`, `lookupTableFetcher`?, `opts`?): [`WhirlpoolContext`](WhirlpoolContext.md)

#### Parameters

• **provider**: `AnchorProvider`

• **wallet**: `Wallet`

• **program**: `Program`\<`Idl`\>

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

• **lookupTableFetcher?**: `LookupTableFetcher`

• **opts?**: [`WhirlpoolContextOpts`](../type-aliases/WhirlpoolContextOpts.md) = `{}`

#### Returns

[`WhirlpoolContext`](WhirlpoolContext.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:126](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L126)

## Properties

### accountResolverOpts

> `readonly` **accountResolverOpts**: [`AccountResolverOptions`](../type-aliases/AccountResolverOptions.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:60](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L60)

***

### connection

> `readonly` **connection**: `Connection`

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:52](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L52)

***

### fetcher

> `readonly` **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:56](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L56)

***

### lookupTableFetcher

> `readonly` **lookupTableFetcher**: `undefined` \| `LookupTableFetcher`

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:57](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L57)

***

### opts

> `readonly` **opts**: [`WhirlpoolContextOpts`](../type-aliases/WhirlpoolContextOpts.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:58](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L58)

***

### program

> `readonly` **program**: `Program`\<`Whirlpool`\>

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:54](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L54)

***

### provider

> `readonly` **provider**: `AnchorProvider`

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:55](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L55)

***

### txBuilderOpts

> `readonly` **txBuilderOpts**: `undefined` \| `TransactionBuilderOptions`

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:59](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L59)

***

### wallet

> `readonly` **wallet**: `Wallet`

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:53](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L53)

## Methods

### from()

> `static` **from**(`connection`, `wallet`, `_programId`, `fetcher`, `lookupTableFetcher`?, `opts`?): [`WhirlpoolContext`](WhirlpoolContext.md)

#### Parameters

• **connection**: `Connection`

• **wallet**: `Wallet`

• **\_programId**: `PublicKey`

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md) = `...`

• **lookupTableFetcher?**: `LookupTableFetcher`

• **opts?**: [`WhirlpoolContextOpts`](../type-aliases/WhirlpoolContextOpts.md) = `{}`

#### Returns

[`WhirlpoolContext`](WhirlpoolContext.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:62](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L62)

***

### fromWorkspace()

> `static` **fromWorkspace**(`provider`, `program`, `fetcher`, `lookupTableFetcher`?, `opts`?): [`WhirlpoolContext`](WhirlpoolContext.md)

#### Parameters

• **provider**: `AnchorProvider`

• **program**: `Program`\<`Idl`\>

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md) = `...`

• **lookupTableFetcher?**: `LookupTableFetcher`

• **opts?**: [`WhirlpoolContextOpts`](../type-aliases/WhirlpoolContextOpts.md) = `{}`

#### Returns

[`WhirlpoolContext`](WhirlpoolContext.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:87](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L87)

***

### withProvider()

> `static` **withProvider**(`provider`, `_programId`, `fetcher`, `lookupTableFetcher`?, `opts`?): [`WhirlpoolContext`](WhirlpoolContext.md)

#### Parameters

• **provider**: `AnchorProvider`

• **\_programId**: `PublicKey`

• **fetcher**: [`WhirlpoolAccountFetcherInterface`](../interfaces/WhirlpoolAccountFetcherInterface.md) = `...`

• **lookupTableFetcher?**: `LookupTableFetcher`

• **opts?**: [`WhirlpoolContextOpts`](../type-aliases/WhirlpoolContextOpts.md) = `{}`

#### Returns

[`WhirlpoolContext`](WhirlpoolContext.md)

#### Defined in

[legacy-sdk/whirlpool/src/context.ts:106](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/context.ts#L106)
