# Namespace: arrays

[helpers](../wiki/helpers).arrays

## Table of contents

### Functions

- [arraysEqual](../wiki/helpers.arrays#arraysequal)
- [avgOfArray](../wiki/helpers.arrays#avgofarray)
- [countElements](../wiki/helpers.arrays#countelements)
- [dynamicSort](../wiki/helpers.arrays#dynamicsort)
- [elementInArray](../wiki/helpers.arrays#elementinarray)
- [extractListElement](../wiki/helpers.arrays#extractlistelement)
- [flattenDeep](../wiki/helpers.arrays#flattendeep)
- [getElement](../wiki/helpers.arrays#getelement)
- [limitedPush](../wiki/helpers.arrays#limitedpush)
- [maxOfArray](../wiki/helpers.arrays#maxofarray)
- [minOfArray](../wiki/helpers.arrays#minofarray)
- [toSet](../wiki/helpers.arrays#toset)
- [zipArrays](../wiki/helpers.arrays#ziparrays)

## Functions

### arraysEqual

▸ **arraysEqual**(`a`, `b`, `considerOrder?`): `boolean`

Function that will compare two arrays, if they are equal.

# Example:

```javascript
const a = [1,2,3,4,5]
arraysEqual(a, [1,2,3,4]) // => false;
arraysEqual(a, [1,2,3,4,5]) // => true;
arraysEqual(a, [1,2,3,5,4], false) // => true;
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `a` | `any`[] | `undefined` | Array Element A |
| `b` | `any`[] | `undefined` | Array Element B |
| `considerOrder` | `boolean` | `true` | Flag to enable/disable Order checking |

#### Returns

`boolean`

#### Defined in

[lib/helpers/arrayMethods.ts:135](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L135)

___

### avgOfArray

▸ **avgOfArray**(`arr`, `path`, `defaultValue?`): `number`

Helper to determine the average of an array

# Example 1:

```javascript
const a = [1,2,3,4]
// default behavior:
avgOfArray(a,"") // => 2.5
// if no data present at the path the default value is used:
avgOfArray(a,"a",1) // => 1
```

# Example 2:

```javascript
const a = [{value:1},{value:2},{value:3},{value:4}]
// default behavior:
avgOfArray(a,"value") // => 2.5
// if no data present at the path the default value is used:
avgOfArray(a,"a",1) // => 1
```

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `arr` | `any`[] | `undefined` | The array |
| `path` | `string` | `undefined` | The path to the data. |
| `defaultValue?` | `number` | `0` | if no data present at the path the default value is used. |

#### Returns

`number`

{number}

#### Defined in

[lib/helpers/arrayMethods.ts:324](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L324)

___

### countElements

▸ **countElements**<`T`\>(`array`): `Map`<`T`, `number`\>

Function to count the Number of Element in an Array. A Dict with the Elements
as string will be returned.

# Example:

```javascript
const a = [1,2,3,4,5,5,5]
countElements(a) // => Map<{1:1, 2:1,3:1,4:1,5:3}>;
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | The Array |

#### Returns

`Map`<`T`, `number`\>

#### Defined in

[lib/helpers/arrayMethods.ts:207](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L207)

___

### dynamicSort

▸ **dynamicSort**(`_property`, `reverse?`): `any`

Sorts a List based on the given property
Usage :
```javascript
 a = [{a : 1, b: 2}, {a : 2, b: 1}];
 b = a.sort(dynamicSort('b'))
 b => [{a : 2, b: 1}, {a : 1, b: 2}]
```

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `_property` | `string` | `undefined` | Property Name / Path to Sort the List |
| `reverse` | `boolean` | `false` | - |

#### Returns

`any`

#### Defined in

[lib/helpers/arrayMethods.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L20)

___

### elementInArray

▸ **elementInArray**<`T`\>(`objToTest`, `array`, `path`): `number`

Function, to Test whether the Element is present in the Array

# Example 1:

```javascript
const list = [{"id":1, "data":"a"},{"id":2, "data":"b"},{"id":3, "data":"c"}]
elementInArray("b", list, "data") // => true
elementInArray(5, list, "data") // => false
elementInArray("b", list, "property_not_in_data") // => false
```

# Example 2:

```javascript
const list = [{"id":1, "data":["a"]},{"id":2, "data":["b"]},{"id":3, "data":["c"]}]
elementInArray("b", list, "data/0") // => true
elementInArray("d", list, "data/0") // => false
elementInArray("b", list, "data")   // => false <- Path doesnt contain 'b'
elementInArray("b", list, "data/1") // => false <- Path wrong, no elements there
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `objToTest` | `T` | The Object to Test |
| `array` | `T`[] | The array to consider |
| `path` | `string` | The path, under which the element will be found |

#### Returns

`number`

#### Defined in

[lib/helpers/arrayMethods.ts:259](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L259)

___

### extractListElement

▸ **extractListElement**(`list`, `path`): `any`[]

Extracts the Data of the given List

# Example:

```javascript
const list = [{"id":1, "data":"a"},{"id":2, "data":"b"}]
const res = extractListElement(list, "data") // => ["a","b"]
```

**`Export`**

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `list` | `any`[] | List, where data should be extracted |
| `path` | `string` | path pointing to the Data in the List |

#### Returns

`any`[]

List only containing the Elements.

#### Defined in

[lib/helpers/arrayMethods.ts:56](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L56)

___

### flattenDeep

▸ **flattenDeep**<`T`\>(`arrayToFlatten`): `T`[]

Function, which will Flatten the Array.

# Example:

```javascript
const a = [1,[2,[3,[4,[5]]]]]
flattenDeep(a) // => [1,2,3,4,5]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `arrayToFlatten` | `any` | The Array |

#### Returns

`T`[]

#### Defined in

[lib/helpers/arrayMethods.ts:228](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L228)

___

### getElement

▸ **getElement**<`T`\>(`list`, `operand`, `path?`): `T` \| ``null``

Extracts the first Element if Possible, which includes the Operand

# Example

```javascript
const a = [{path:'hallo'}, {path:'hallo2'}]
const res = getElement(a, 'hallo2', 'path') // => {path:'hallo2'}
```

**`Export`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `list` | `T`[] | `undefined` | The list which is considered |
| `operand` | `any` | `undefined` | The Element which should looked for |
| `path?` | `string` | `""` | The where the Element should be found |

#### Returns

`T` \| ``null``

#### Defined in

[lib/helpers/arrayMethods.ts:104](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L104)

___

### limitedPush

▸ **limitedPush**<`T`\>(`array`, `element`, `maxElements`): `void`

Function which will limit the Amount of Element stored in the Array during
pushing a new Element. If the Maximum is exited the Elementes will be removed
with the FIFO Principal.

# Example 1:

In this example the limit will be reached.

```javascript
const a = [1,2,3,4,5]
limitedPush(a, 6,5) // => [2,3,4,5,6];
```
# Example 2:

The limit wont be excided

```javascript
const a = [1,2,3,4,5]
limitedPush(a, 6, 10) // => [1,2,3,4,5,6];
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `array` | `T`[] | The considered Array |
| `element` | `T` | The Element which should be added |
| `maxElements` | `number` | The Max. Amount of Elements, which are allowed to store. |

#### Returns

`void`

#### Defined in

[lib/helpers/arrayMethods.ts:183](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L183)

___

### maxOfArray

▸ **maxOfArray**(`arr`, `path`, `defaultValue?`): `Object`

Helper to determine the maximum of an array

# Example 1:

```javascript
const a = [1,2,3,4]
// default behavior:
maxOfArray(a,"") // => 4
// if no data present at the path the default value is used:
maxOfArray(a,"a",1) // => 1
```

# Example 2:

```javascript
const a = [{value:1},{value:2},{value:3},{value:4}]
// default behavior:
maxOfArray(a,"value") // => 4
// if no data present at the path the default value is used:
maxOfArray(a,"a",1) // => 1
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `arr` | `any`[] | `undefined` | The array |
| `path` | `string` | `undefined` | The path to the data. |
| `defaultValue?` | `number` | `0` | if no data present at the path the default value is used. |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `max` | `number` |

#### Defined in

[lib/helpers/arrayMethods.ts:417](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L417)

___

### minOfArray

▸ **minOfArray**<`T`\>(`arr`, `path`, `defaultValue?`): `Object`

Helper to determine the minimum of an array

# Example 1:

```javascript
const a = [1,2,3,4]
// default behavior:
minOfArray(a,"") // => 1
// if no data present at the path the default value is used:
minOfArray(a,"a",1) // => 1
```

# Example 2:

```javascript
const a = [{value:1},{value:2},{value:3},{value:4}]
// default behavior:
minOfArray(a,"value") // => 1
// if no data present at the path the default value is used:
minOfArray(a,"a",1) // => 1
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `arr` | `T`[] | `undefined` | The array |
| `path` | `string` \| keyof `T` | `undefined` | The path to the data. |
| `defaultValue?` | `number` | `0` | if no data present at the path the default value is used. |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `min` | `number` |

#### Defined in

[lib/helpers/arrayMethods.ts:365](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L365)

___

### toSet

▸ **toSet**<`T`\>(`list`): `Set`<`T`\>

Converts a List to Set.

**`Export`**

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `list` | `T`[] | The list as input |

#### Returns

`Set`<`T`\>

The Set

#### Defined in

[lib/helpers/arrayMethods.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L77)

___

### zipArrays

▸ **zipArrays**<`T`, `K`\>(`arr1`, `arr2`): [`T`, `K`][]

Function to ZIP to Arrays.

# Example 1:

```javascript
const a = [1,2,3,4]
const b = ["a","b","c","d"]
zipArrays(a,b) // => [(1,"a"), (2, "b"), ...]
```

#### Type parameters

| Name |
| :------ |
| `T` |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `arr1` | `T`[] |
| `arr2` | `K`[] |

#### Returns

[`T`, `K`][]

#### Defined in

[lib/helpers/arrayMethods.ts:283](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/arrayMethods.ts#L283)
