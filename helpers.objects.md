# Namespace: objects

[helpers](../wiki/helpers).objects

## Variables

### SPLITCHAR

 `Const` **SPLITCHAR**: ``"/"``

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Desc`**

[description]

## Functions

### convertData

**convertData**<`T`\>(`data`, `props`): `T`[]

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

___

### copy

**copy**<`T`\>(`value`): `T`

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

___

### deepAssign

**deepAssign**(`target`, `source`): `any`

Function for deeply assigning

**`Export`**

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `source` | `any` |

#### Returns

`any`

___

### deepClone

**deepClone**<`T`\>(`obj`): `T`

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

___

### deepEqual

**deepEqual**(`a`, `b`): `boolean`

Compares deep a and b.

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `any` |
| `b` | `any` |

#### Returns

`boolean`

___

### deflattenObject

**deflattenObject**(`_flattenObject`, `options`): `any`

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

___

### flattenObject

**flattenObject**(`data`, `options?`): `Map`<`string`, `any`\>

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

___

### flattenObjectType

**flattenObjectType**(`data`, `options?`): `Map`<`string`, `string`\>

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

___

### getType

**getType**(`obj`): `string`

Helper to get the Type of an Object.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The Object |

#### Returns

`string`

___

### isFloat

**isFloat**(`value`): `boolean`

Checks whether the Value is a Float

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Value to be checked |

#### Returns

`boolean`

Result

___

### isInt

**isInt**(`value`): `boolean`

Checks whether the Value is an Integer

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Value to be checked |

#### Returns

`boolean`

Result

___

### isObject

**isObject**(`value`): `boolean`

Checks whether the Value is an Object

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Data to Test |

#### Returns

`boolean`

Flag showing whether the Presented Data is an Object

___

### isObjectOrArray

**isObjectOrArray**(`value`): `boolean`

Checks whether the Value is an Object

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `any` | Data to Test |

#### Returns

`boolean`

Flag showing whether the Presented Data is an Object

___

### keepPropertiesOfObject

**keepPropertiesOfObject**(`obj`, `properties`): `any`

Function to adapt the Object and only return a specific amount of elements.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `obj` | `any` | The Object itself |
| `properties` | `Object` | a list of properties/pathes to keep |

#### Returns

`any`

___

### objectToMap

**objectToMap**(`_obj`): `Map`<`string`, `any`\>

Function Converts a Object to a Map.

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_obj` | `any` | The Object which should be converted. |

#### Returns

`Map`<`string`, `any`\>

___

### recursiveForEach

**recursiveForEach**(`obj`, `prefix?`, `dataCallback`, `_SPLITCHAR?`, `_callOnlyOnValues?`, `_maxDepth?`, `_parent?`, `_level?`): `any`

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

___

### rgetattr

**rgetattr**<`T`\>(`_data`, `_path`, `_default?`, `_SPLITCHAR?`): `T` \| ``null``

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

___

### rqueryAttr

**rqueryAttr**<`T`\>(`data`, `query`): { `data`: `T` ; `path`: `string`  }[]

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

___

### rsetattr

**rsetattr**(`_data`, `_path`, `_value`, `_SPLITCHAR?`): `void`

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
