# Namespace: objects

[helpers](../wiki/helpers).objects

## Table of contents

### Variables

- [SPLITCHAR](../wiki/helpers.objects#splitchar)

### Functions

- [convertData](../wiki/helpers.objects#convertdata)
- [copy](../wiki/helpers.objects#copy)
- [deepAssign](../wiki/helpers.objects#deepassign)
- [deepClone](../wiki/helpers.objects#deepclone)
- [deepEqual](../wiki/helpers.objects#deepequal)
- [deflattenObject](../wiki/helpers.objects#deflattenobject)
- [flattenObject](../wiki/helpers.objects#flattenobject)
- [flattenObjectType](../wiki/helpers.objects#flattenobjecttype)
- [getType](../wiki/helpers.objects#gettype)
- [isFloat](../wiki/helpers.objects#isfloat)
- [isInt](../wiki/helpers.objects#isint)
- [isObject](../wiki/helpers.objects#isobject)
- [isObjectOrArray](../wiki/helpers.objects#isobjectorarray)
- [keepPropertiesOfObject](../wiki/helpers.objects#keeppropertiesofobject)
- [objectToMap](../wiki/helpers.objects#objecttomap)
- [recursiveForEach](../wiki/helpers.objects#recursiveforeach)
- [rgetattr](../wiki/helpers.objects#rgetattr)
- [rqueryAttr](../wiki/helpers.objects#rqueryattr)
- [rsetattr](../wiki/helpers.objects#rsetattr)

## Variables

### SPLITCHAR

• `Const` **SPLITCHAR**: ``"/"``

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Desc`**

[description]

#### Defined in

[lib/helpers/objectMethods.ts:7](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L7)

## Functions

### convertData

▸ **convertData**<`T`\>(`data`, `props`): `T`[]

Helper to query data from an object.

props is defined as followed:
```typescript
props: {
    key: string;
    query: string;
}[]
```

**`Example`**

Example 1:

```javascript

 const data = { "deep": { "nested": "test" } };
 const result = convert_data(data, [
     {
         "key": "result",
         "query": "deep/nested",
     },
 ]);

 // ==> result = [{"result": "test"}]
```

**`Example`**

Example 2:

```javascript
data = {
    "array": [
    {
        "data1": 0,
        "data2": "a",
    },
    {
        "data1": 1,
        "data2": "a",
    },
    ],
    "not": { "nested": "hello" }
}

let result = convert_data(data, [
    {
        "key": "a",
        "query": "array/+/data1",
    },
    {
        "key": "b",
        "query": "array/+/data2",
    },
])

// ==> result = [{"a": 0, "b": "a"}, {"a": 1, "b": "a"}]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | The data |
| `props` | { `key`: `string` ; `query`: `string`  }[] | - |

#### Returns

`T`[]

Returns an array

#### Defined in

[lib/helpers/objectMethods.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L189)

___

### copy

▸ **copy**<`T`\>(`value`): `T`

Copys the Object. Creates a Deep-Copy
of the Function

**`Export`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` | The value which should be copied |

#### Returns

`T`

A Copy of the Value

#### Defined in

[lib/helpers/objectMethods.ts:327](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L327)

___

### deepAssign

▸ **deepAssign**(`target`, `source`): `any`

Function for deeply assigning

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `source` | `any` |

#### Returns

`any`

#### Defined in

[lib/helpers/objectMethods.ts:651](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L651)

___

### deepClone

▸ **deepClone**<`T`\>(`obj`): `T`

Function to deeply clone the given object.

**`Author`**

M.Karkowski

**`Export`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `obj` | `T` |

#### Returns

`T`

{T}

#### Defined in

[lib/helpers/objectMethods.ts:670](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L670)

___

### deepEqual

▸ **deepEqual**(`a`, `b`): `boolean`

Compares deep a and b.

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `any` |
| `b` | `any` |

#### Returns

`boolean`

#### Defined in

[lib/helpers/objectMethods.ts:712](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L712)

___

### deflattenObject

▸ **deflattenObject**(`_flattenObject`, `options`): `any`

Deflattens an Dict Based Object. The Object it self is represented
as Map, whereas the Key represents the path.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `_flattenObject` | `Map`<`string`, `any`\> |
| `options` | `Object` |
| `options.prefix?` | `string` |
| `options.splitchar?` | `string` |

#### Returns

`any`

{*}

#### Defined in

[lib/helpers/objectMethods.ts:615](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L615)

___

### flattenObject

▸ **flattenObject**(`data`, `options?`): `Map`<`string`, `any`\>

Flattens an Object to a Map.

For Instance:

     data = {a : { b : { c : 1, d: "hallo"}}}

     // Normal Call
     res = flatteObject(data)
     => res = {"a.b.c":1,"a.b.d":"hallo"}

     // With a Selected prefix 'additional.name'
     res = flatteObject(data,{prefix:'additional.name'})
     => res = {"additional.name.a.b.c":1,"additional.name.a.b.d":"hallo"}

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | The Data that should be converted |
| `options` | `Object` | - |
| `options.maxDepth?` | `number` | - |
| `options.onlyPathToSimpleValue?` | `boolean` | - |
| `options.prefix?` | `string` | - |
| `options.splitchar?` | `string` | - |

#### Returns

`Map`<`string`, `any`\>

The flatten Object

#### Defined in

[lib/helpers/objectMethods.ts:412](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L412)

___

### flattenObjectType

▸ **flattenObjectType**(`data`, `options?`): `Map`<`string`, `string`\>

Exports the used Types of an Object. The result is the
a Map, where the key represents the path and the value
represents the type of the element (stored in the path)

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | The Data to check |
| `options?` | `Object` |  |
| `options.maxDepth?` | `number` | - |
| `options.onlyPathToSimpleValue?` | `boolean` | - |
| `options.prefix?` | `string` | - |
| `options.splitchar?` | `string` | - |

#### Returns

`Map`<`string`, `string`\>

{Map<string, string>} key = path; value = type of element;

#### Defined in

[lib/helpers/objectMethods.ts:568](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L568)

___

### getType

▸ **getType**(`obj`): `string`

Helper to get the Type of an Object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The Object |

#### Returns

`string`

#### Defined in

[lib/helpers/objectMethods.ts:700](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L700)

___

### isFloat

▸ **isFloat**(`value`): `boolean`

Checks whether the Value is a Float

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Value to be checked |

#### Returns

`boolean`

Result

#### Defined in

[lib/helpers/objectMethods.ts:315](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L315)

___

### isInt

▸ **isInt**(`value`): `boolean`

Checks whether the Value is an Integer

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Value to be checked |

#### Returns

`boolean`

Result

#### Defined in

[lib/helpers/objectMethods.ts:304](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L304)

___

### isObject

▸ **isObject**(`value`): `boolean`

Checks whether the Value is an Object

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Data to Test |

#### Returns

`boolean`

Flag showing whether the Presented Data is an Object

#### Defined in

[lib/helpers/objectMethods.ts:370](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L370)

___

### isObjectOrArray

▸ **isObjectOrArray**(`value`): `boolean`

Checks whether the Value is an Object

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Data to Test |

#### Returns

`boolean`

Flag showing whether the Presented Data is an Object

#### Defined in

[lib/helpers/objectMethods.ts:387](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L387)

___

### keepPropertiesOfObject

▸ **keepPropertiesOfObject**(`obj`, `properties`): `any`

Function to adapt the Object and only return a specific amount of elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The Object itself |
| `properties` | `Object` | a list of properties/pathes to keep |

#### Returns

`any`

#### Defined in

[lib/helpers/objectMethods.ts:777](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L777)

___

### objectToMap

▸ **objectToMap**(`_obj`): `Map`<`string`, `any`\>

Function Converts a Object to a Map.

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_obj` | `any` | The Object which should be converted. |

#### Returns

`Map`<`string`, `any`\>

#### Defined in

[lib/helpers/objectMethods.ts:347](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L347)

___

### recursiveForEach

▸ **recursiveForEach**(`obj`, `prefix?`, `dataCallback`, `_SPLITCHAR?`, `_callOnlyOnValues?`, `_maxDepth?`, `_parent?`, `_level?`): `any`

Function, that will iterate over an object.
It will call the callback on every element.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `obj` | `any` | `undefined` | The Object to iterate |
| `prefix?` | `string` | `""` | A prefix for the Path. |
| `dataCallback` | (`path`: `string`, `data`: `any`, `parent?`: `string`, `level?`: `number`) => `void` | `undefined` | Callback, that will be called. |
| `_SPLITCHAR?` | `string` | `SPLITCHAR` | The Splitchar to use, to generate the path |
| `_callOnlyOnValues?` | `boolean` | `true` | A Flag, to start the |
| `_maxDepth?` | `number` | `Infinity` | Determine the max Depth, after which the Iteration will be stopped. |
| `_parent?` | `string` | `""` | For Recursive call only |
| `_level?` | `number` | `0` | For Recursive call only |

#### Returns

`any`

{*}

#### Defined in

[lib/helpers/objectMethods.ts:470](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L470)

___

### rgetattr

▸ **rgetattr**<`T`\>(`_data`, `_path`, `_default?`, `_SPLITCHAR?`): `T` \| ``null``

Function to recurvely get an Attribute of the Object.

**`Export`**

**`Example`**

```ts
data = [{a:1},{a:2}]; rgetattr(data, "0/a") -> 0; rgetattr(data,"hallo", "default") -> "default"
```

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_data` | `any` | `undefined` | Data, where the item should be received |
| `_path` | `string` | `undefined` | The path to extract |
| `_default?` | `any` | `_sentinel` | Default Object, if nothing else is provided |
| `_SPLITCHAR` | `string` | `SPLITCHAR` | - |

#### Returns

`T` \| ``null``

The extracted data.

#### Defined in

[lib/helpers/objectMethods.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L27)

___

### rqueryAttr

▸ **rqueryAttr**<`T`\>(`data`, `query`): { `data`: `T` ; `path`: `string`  }[]

Helper to query data from an object.

**`Example`**

```ts
data = [{a:1},{a:2}]; rqueryAttr(data, "+/a") -> [{path: "0/a", data: 0},{path: "1/a", data: 1}]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `any` | The data |
| `query` | `string` | The query to use. |

#### Returns

{ `data`: `T` ; `path`: `string`  }[]

Returns an array

#### Defined in

[lib/helpers/objectMethods.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L77)

___

### rsetattr

▸ **rsetattr**(`_data`, `_path`, `_value`, `_SPLITCHAR?`): `void`

Function to Set recursely a Attribute of an Object

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_data` | `any` | `undefined` | The Object, where the data should be stored |
| `_path` | `string` | `undefined` | The Path of the Attribute. All are seprated by a the splitchar. (Defaults to'.' => For Instance 'a/b/0/a/c') |
| `_value` | `any` | `undefined` | The Value which should be Stored in the Attribute. |
| `_SPLITCHAR?` | `string` | `SPLITCHAR` | The Splitchar to use. Defaults to "/" |

#### Returns

`void`

#### Defined in

[lib/helpers/objectMethods.ts:254](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/objectMethods.ts#L254)
