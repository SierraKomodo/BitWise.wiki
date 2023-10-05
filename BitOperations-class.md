# The `BitOperations` class

(BitWise Unreleased)

## Introduction

The `BitOperations` class provides static methods for manipulation of bit fields, including converting between bit
fields and other formats. Bitmasks in all methods are assumed to be in decimal form.

## Class Synopsis

```php
BitOperations
{
    /* Constants */
    public const int EMPTY_BITFIELD = 0
    public const int ALL_BITFIELDS = ~0

    /* Methods */
    public static bitToMask(int $bit): int
    public static bitMaskToBits(int $field): array[int]
    public static bitsToMask(array[int] $bits): int
    public static shiftBitsRight(int $field, int $bits): int
    public static shiftBitsLeft(int $field, int $bits): int
    public static getBit(int $field, int $bit): int
    public static hasBit(int $field, int $bit): bool
    public static setBit(int $field, int $bit): int
    public static clearBit(int $field, int $bit): int
    public static flipBit(int $field, int $bit): int
    public static getFlags(int $field, int $mask): int
    public static hasAnyFlag(int $field, int $mask): bool
    public static hasAllFlags(int $field, int $mask): bool
    public static setFlags(int $field, int $mask): int
    public static clearFlags(int $field, int $mask): int
    public static flipFlags(int $field, int $mask): int
}
```

## Predefined Constants

<dl>
    <dt>BitOperations::EMPTY_BITFIELD</dt>
    <dd>Semantic constant for a 0 int intended for use as an empty bitfield.</dd>
    <dt>BitOperations::ALL_BITFIELDS</dt>
    <dd>Semantic constant for a ~0 int intended for use as a full bitfield.</dd>
</dl>

## Changelog

| Version        | Description                       |
|----------------|-----------------------------------|
| [v1.0.0](https://github.com/SierraKomodo/BitWise/releases/tag/v1.0.0) | `BitOperations::Class` introduced |
