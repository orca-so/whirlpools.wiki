[**@orca-so/whirlpools-monorepo**](../../../../README.md) • **Docs**

***

[@orca-so/whirlpools-monorepo](../../../../modules.md) / [legacy-sdk/whirlpool/src](../README.md) / PriceMath

# Class: PriceMath

A collection of utility functions to convert between price, tickIndex and sqrtPrice.

## Constructors

### new PriceMath()

> **new PriceMath**(): [`PriceMath`](PriceMath.md)

#### Returns

[`PriceMath`](PriceMath.md)

## Methods

### getSlippageBoundForSqrtPrice()

> `static` **getSlippageBoundForSqrtPrice**(`sqrtPriceX64`, `slippage`): `object`

Calculate the sqrtPriceX64 & tick index slippage price boundary for a given price and slippage.
Note: This function loses precision

#### Parameters

• **sqrtPriceX64**: `BN`

the sqrtPriceX64 to apply the slippage on

• **slippage**: `Percentage`

the slippage to apply onto the sqrtPriceX64

#### Returns

`object`

the sqrtPriceX64 & tick index slippage price boundary

##### lowerBound

> **lowerBound**: [`BN`, `number`]

##### upperBound

> **upperBound**: [`BN`, `number`]

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:194](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L194)

***

### invertPrice()

> `static` **invertPrice**(`price`, `decimalsA`, `decimalsB`): `Decimal`

Utility to invert the price Pb/Pa to Pa/Pb
NOTE: precision is lost in this conversion

#### Parameters

• **price**: `Decimal`

Pb / Pa

• **decimalsA**: `number`

Decimals of original token A (i.e. token A in the given Pb / Pa price)

• **decimalsB**: `number`

Decimals of original token B (i.e. token B in the given Pb / Pa price)

#### Returns

`Decimal`

inverted price, i.e. Pa / Pb

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:163](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L163)

***

### invertSqrtPriceX64()

> `static` **invertSqrtPriceX64**(`sqrtPriceX64`): `BN`

Utility to invert the sqrtPriceX64 from X64 repr. of sqrt(Pb/Pa) to X64 repr. of sqrt(Pa/Pb)
NOTE: precision is lost in this conversion

#### Parameters

• **sqrtPriceX64**: `BN`

X64 representation of sqrt(Pb / Pa)

#### Returns

`BN`

inverted sqrtPriceX64, i.e. X64 representation of sqrt(Pa / Pb)

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:180](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L180)

***

### priceToInitializableTickIndex()

> `static` **priceToInitializableTickIndex**(`price`, `decimalsA`, `decimalsB`, `tickSpacing`): `number`

#### Parameters

• **price**: `Decimal`

• **decimalsA**: `number`

• **decimalsB**: `number`

• **tickSpacing**: `number`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:142](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L142)

***

### priceToSqrtPriceX64()

> `static` **priceToSqrtPriceX64**(`price`, `decimalsA`, `decimalsB`): `BN`

#### Parameters

• **price**: `Decimal`

• **decimalsA**: `number`

• **decimalsB**: `number`

#### Returns

`BN`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:24](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L24)

***

### priceToTickIndex()

> `static` **priceToTickIndex**(`price`, `decimalsA`, `decimalsB`): `number`

#### Parameters

• **price**: `Decimal`

• **decimalsA**: `number`

• **decimalsB**: `number`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:132](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L132)

***

### sqrtPriceX64ToPrice()

> `static` **sqrtPriceX64ToPrice**(`sqrtPriceX64`, `decimalsA`, `decimalsB`): `Decimal`

#### Parameters

• **sqrtPriceX64**: `BN`

• **decimalsA**: `number`

• **decimalsB**: `number`

#### Returns

`Decimal`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:34](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L34)

***

### sqrtPriceX64ToTickIndex()

> `static` **sqrtPriceX64ToTickIndex**(`sqrtPriceX64`): `number`

#### Parameters

• **sqrtPriceX64**: `BN`

#### Returns

`number`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:61](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L61)

***

### tickIndexToPrice()

> `static` **tickIndexToPrice**(`tickIndex`, `decimalsA`, `decimalsB`): `Decimal`

#### Parameters

• **tickIndex**: `number`

• **decimalsA**: `number`

• **decimalsB**: `number`

#### Returns

`Decimal`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:120](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L120)

***

### tickIndexToSqrtPriceX64()

> `static` **tickIndexToSqrtPriceX64**(`tickIndex`): `BN`

#### Parameters

• **tickIndex**: `number`

#### Returns

`BN`

#### Defined in

[legacy-sdk/whirlpool/src/utils/public/price-math.ts:48](https://github.com/orca-so/whirlpools/blob/1a856f2d4ff509e7229092848c60283a5b498ba7/legacy-sdk/whirlpool/src/utils/public/price-math.ts#L48)
