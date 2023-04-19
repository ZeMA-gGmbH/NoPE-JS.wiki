# Class: PriorityList<T\>

[helpers](../wiki/helpers).[lists](../wiki/helpers.lists).PriorityList

A Priority List. All Items are sorted by a Priority Number.

**`Export`**

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/helpers.lists.PriorityList#constructor)

### Accessors

- [length](../wiki/helpers.lists.PriorityList#length)

### Methods

- [highest](../wiki/helpers.lists.PriorityList#highest)
- [list](../wiki/helpers.lists.PriorityList#list)
- [lowest](../wiki/helpers.lists.PriorityList#lowest)
- [push](../wiki/helpers.lists.PriorityList#push)

## Constructors

### constructor

• **new PriorityList**<`T`\>()

#### Type parameters

| Name |
| :------ |
| `T` |

## Accessors

### length

• `get` **length**(): `number`

Returns the Length of the Priority list

**`Memberof`**

PriorityList

#### Returns

`number`

#### Defined in

[lib/helpers/lists.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L86)

## Methods

### highest

▸ **highest**(`remove?`): `T`

Returns the Element with the lowest priority

**`Memberof`**

PriorityList

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `remove?` | `boolean` | `true` | Flag to remove the item. Defaults to true. Otherwise it remains in the list. |

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:51](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L51)

___

### list

▸ **list**(): `T`[]

Function to returns a sorted List containing only the Value

**`Memberof`**

PriorityList

#### Returns

`T`[]

Sorted List containing the Values.

#### Defined in

[lib/helpers/lists.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L20)

___

### lowest

▸ **lowest**(`remove?`): `T`

Returns the Element with the highest priority

**`Memberof`**

PriorityList

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `remove?` | `boolean` | `true` | Flag to remove the item. Defaults to true. Otherwise it remains in the list. |

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L65)

___

### push

▸ **push**(`_priority`, `_data`): `void`

Adds Data to the Priority List

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_priority` | `number` | lower => lower priority |
| `_data` | `T` | data which are stored |

#### Returns

`void`

#### Defined in

[lib/helpers/lists.ts:38](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L38)
