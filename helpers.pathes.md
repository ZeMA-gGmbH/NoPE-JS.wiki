# Namespace: pathes

[helpers](../wiki/helpers).pathes

## Table of contents

### Interfaces

- [TPathCompareResult](../wiki/helpers.pathes.TPathCompareResult)

### Type Aliases

- [TcomparePatternAndPathFunc](../wiki/helpers.pathes#tcomparepatternandpathfunc)

### Variables

- [MULTI\_LEVEL\_WILDCARD](../wiki/helpers.pathes#multi_level_wildcard)
- [SEPARATOR](../wiki/helpers.pathes#separator)
- [SINGLE\_LEVEL\_WILDCARD](../wiki/helpers.pathes#single_level_wildcard)

### Functions

- [comparePatternAndPath](../wiki/helpers.pathes#comparepatternandpath)
- [containsWildcards](../wiki/helpers.pathes#containswildcards)
- [generateResult](../wiki/helpers.pathes#generateresult)
- [patternIsValid](../wiki/helpers.pathes#patternisvalid)

## Type Aliases

### TcomparePatternAndPathFunc

Ƭ **TcomparePatternAndPathFunc**: (`pattern`: `string`, `path`: `string`, `options?`: { `matchTopicsWithoutWildcards?`: `boolean`  }) => [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

#### Type declaration

▸ (`pattern`, `path`, `options?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

##### Parameters

| Name | Type |
| :------ | :------ |
| `pattern` | `string` |
| `path` | `string` |
| `options?` | `Object` |
| `options.matchTopicsWithoutWildcards?` | `boolean` |

##### Returns

[`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

#### Defined in

[lib/helpers/pathMatchingMethods.ts:109](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L109)

## Variables

### MULTI\_LEVEL\_WILDCARD

• `Const` **MULTI\_LEVEL\_WILDCARD**: ``"#"``

#### Defined in

[lib/helpers/pathMatchingMethods.ts:10](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L10)

___

### SEPARATOR

• `Const` **SEPARATOR**: ``"/"``

#### Defined in

[lib/helpers/pathMatchingMethods.ts:8](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L8)

___

### SINGLE\_LEVEL\_WILDCARD

• `Const` **SINGLE\_LEVEL\_WILDCARD**: ``"+"``

#### Defined in

[lib/helpers/pathMatchingMethods.ts:9](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L9)

## Functions

### comparePatternAndPath

▸ **comparePatternAndPath**(`pathPattern`, `contentPath`, `options?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

Matches the given path, with the pattern and determines, if the path might affect
the given pattern.

**`Example`**

```ts
path = "a/b/c"; pattern = "a/#"; => totalPath = "a/b/c"; diffPath = "b/c"
```

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `pathPattern` | `string` | The pattern to test |
| `contentPath` | `string` | The path to use as basis |
| `options` | `Object` | - |
| `options.matchTopicsWithoutWildcards?` | `boolean` | - |

#### Returns

[`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

#### Defined in

[lib/helpers/pathMatchingMethods.ts:157](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L157)

___

### containsWildcards

▸ **containsWildcards**(`str`): `boolean`

Determines, whether the given string contains a single level card or not.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `str` | `string` | String to check |

#### Returns

`boolean`

{boolean}

#### Defined in

[lib/helpers/pathMatchingMethods.ts:369](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L369)

___

### generateResult

▸ **generateResult**(`res?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

Helper to generate a Result.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `res?` | `Partial`<[`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)\> |

#### Returns

[`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

{TPathCompareResult}

#### Defined in

[lib/helpers/pathMatchingMethods.ts:125](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L125)

___

### patternIsValid

▸ **patternIsValid**(`str`): `boolean`

Function to test if a pattern is valid

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`boolean`

{boolean}

#### Defined in

[lib/helpers/pathMatchingMethods.ts:384](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L384)
