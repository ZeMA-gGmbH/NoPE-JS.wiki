# Interface: TPathCompareResult

[helpers](../wiki/helpers).[pathes](../wiki/helpers.pathes).TPathCompareResult

## Table of contents

### Properties

- [affected](../wiki/helpers.pathes.TPathCompareResult#affected)
- [affectedByChild](../wiki/helpers.pathes.TPathCompareResult#affectedbychild)
- [affectedByParent](../wiki/helpers.pathes.TPathCompareResult#affectedbyparent)
- [affectedOnSameLevel](../wiki/helpers.pathes.TPathCompareResult#affectedonsamelevel)
- [containsWildcards](../wiki/helpers.pathes.TPathCompareResult#containswildcards)
- [pathToExtractData](../wiki/helpers.pathes.TPathCompareResult#pathtoextractdata)
- [patternLengthComparedToPathLength](../wiki/helpers.pathes.TPathCompareResult#patternlengthcomparedtopathlength)
- [patternToExtractData](../wiki/helpers.pathes.TPathCompareResult#patterntoextractdata)

## Properties

### affected

• **affected**: `boolean`

Shows that there might be matcht. Just the combination of
affectedByChild | affectedOnSameLevel | affectedByChild

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:87](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L87)

___

### affectedByChild

• **affectedByChild**: `boolean`

True if the pattern is shorter / equals the pattern and matches.
This means, the path changes a child attribue of the data requested
by the path.

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L55)

___

### affectedByParent

• **affectedByParent**: `boolean`

Generally set to true if the pattern is longer then the
path, but they still match in the beginning. This means,
the parent might change the data requested with this pattern

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L66)

___

### affectedOnSameLevel

• **affectedOnSameLevel**: `boolean`

Generally set to true if the size pf the pattern matches then the
path. This means the data requested with this pattern if directly
changed by the path.

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L77)

___

### containsWildcards

• **containsWildcards**: `boolean`

Flag, indicating whether the pattern contains a pattern or is just
a regular path.

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L97)

___

### pathToExtractData

• **pathToExtractData**: `string` \| ``false``

The Path to access the data. If a pattern is required to extract the
data, this property is set to false and the property "patternToExtractData"
is filled with the pattern.

The PathToExtractData is allways false, if the path is smaller then the
pattern

**`Example`**

```ts
path = "a/b/c"; pattern = "a/#"; => pathToExtractData = "a/b/c"
```

**`Example`**

```ts
path = "a"; pattern = "a/b/#"; => pathToExtractData = false
```

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:28](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L28)

___

### patternLengthComparedToPathLength

• **patternLengthComparedToPathLength**: ``">"`` \| ``"="`` \| ``"<"``

A Flag showing, that the pattern contains more segments than

**`Author`**

M.Karkowski

**`Memberof`**

TPathCompareResult

#### Defined in

[lib/helpers/pathMatchingMethods.ts:106](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L106)

___

### patternToExtractData

• **patternToExtractData**: `string` \| ``false``

The Pattern to access the data. If no pattern is required to extract the
data, this property is set to false and the property "pathToExtractData"
is filled with the defined path. If the path is longer than the pattern,
than we need to extract the data.

**`Example`**

```ts
path = "a/b/c"; pattern = "a/#"; => patternToExtractData = "a/#"
```

**`Example`**

```ts
path = "a"; pattern = "a/b/#"; => patternToExtractData = "a/b/#"
```

**`Example`**

```ts
path = "a"; pattern = "a"; => patternToExtractData = false
```

**`Example`**

```ts
path = "a/b"; pattern = "a"; => patternToExtractData = false
```

**`Author`**

M.Karkowski

#### Defined in

[lib/helpers/pathMatchingMethods.ts:44](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/pathMatchingMethods.ts#L44)
