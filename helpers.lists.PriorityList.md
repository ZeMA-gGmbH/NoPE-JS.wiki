# Class: PriorityList<T\>

[helpers](../wiki/helpers).[lists](../wiki/helpers.lists).PriorityList

A Priority List. All Items are sorted by a Priority Number.

**`Export`**

## Type parameters

| Name |
| :------ |
| `T` |

## Constructors

### constructor

**new PriorityList**<`T`\>()

#### Type parameters

| Name |
| :------ |
| `T` |

## Accessors

### length

`get` **length**(): `number`

Returns the Length of the Priority list

**`Memberof`**

PriorityList

#### Returns

`number`

## Methods

### highest

**highest**(`remove?`): `T`

Returns the Element with the lowest priority

**`Memberof`**

PriorityList

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `remove?` | `boolean` | `true` | Flag to remove the item. Defaults to true. Otherwise it remains in the list. |

#### Returns

`T`

___

### list

**list**(): `T`[]

Function to returns a sorted List containing only the Value

**`Memberof`**

PriorityList

#### Returns

`T`[]

Sorted List containing the Values.

___

### lowest

**lowest**(`remove?`): `T`

Returns the Element with the highest priority

**`Memberof`**

PriorityList

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `remove?` | `boolean` | `true` | Flag to remove the item. Defaults to true. Otherwise it remains in the list. |

#### Returns

`T`

___

### push

**push**(`_priority`, `_data`): `void`

Adds Data to the Priority List

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `_priority` | `number` | lower => lower priority |
| `_data` | `T` | data which are stored |

#### Returns

`void`
