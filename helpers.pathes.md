# Namespace: pathes

[helpers](../wiki/helpers).pathes

## Interfaces

- [TPathCompareResult](../wiki/helpers.pathes.TPathCompareResult)

## Type Aliases

### TcomparePatternAndPathFunc

 **TcomparePatternAndPathFunc**: (`pattern`: `string`, `path`: `string`, `options?`: { `matchTopicsWithoutWildcards?`: `boolean`  }) => [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

#### Type declaration

(`pattern`, `path`, `options?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

##### Parameters

| Name | Type |
| :------ | :------ |
| `pattern` | `string` |
| `path` | `string` |
| `options?` | `Object` |
| `options.matchTopicsWithoutWildcards?` | `boolean` |

##### Returns

[`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

## Variables

### MULTI\_LEVEL\_WILDCARD

 `Const` **MULTI\_LEVEL\_WILDCARD**: ``"#"``

___

### SEPARATOR

 `Const` **SEPARATOR**: ``"/"``

___

### SINGLE\_LEVEL\_WILDCARD

 `Const` **SINGLE\_LEVEL\_WILDCARD**: ``"+"``

## Functions

### comparePatternAndPath

**comparePatternAndPath**(`pathPattern`, `contentPath`, `options?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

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

___

### containsWildcards

**containsWildcards**(`str`): `boolean`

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

___

### generateResult

**generateResult**(`res?`): [`TPathCompareResult`](../wiki/helpers.pathes.TPathCompareResult)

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

___

### patternIsValid

**patternIsValid**(`str`): `boolean`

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
