# Class: LimitedList<T\>

[helpers](../wiki/helpers).[lists](../wiki/helpers.lists).LimitedList

Limited List. This list at max contains a specific amount of elements.
After the max number of elements has been added, the first element added
will be removed.

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/helpers.lists.LimitedList#constructor)

### Properties

- [maxLength](../wiki/helpers.lists.LimitedList#maxlength)

### Accessors

- [currentPointer](../wiki/helpers.lists.LimitedList#currentpointer)
- [length](../wiki/helpers.lists.LimitedList#length)

### Methods

- [current](../wiki/helpers.lists.LimitedList#current)
- [first](../wiki/helpers.lists.LimitedList#first)
- [forEach](../wiki/helpers.lists.LimitedList#foreach)
- [last](../wiki/helpers.lists.LimitedList#last)
- [next](../wiki/helpers.lists.LimitedList#next)
- [pop](../wiki/helpers.lists.LimitedList#pop)
- [previous](../wiki/helpers.lists.LimitedList#previous)
- [push](../wiki/helpers.lists.LimitedList#push)

## Constructors

### constructor

• **new LimitedList**<`T`\>(`maxLength`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `maxLength` | `number` |

#### Defined in

[lib/helpers/lists.ts:114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L114)

## Properties

### maxLength

• **maxLength**: `number`

#### Defined in

[lib/helpers/lists.ts:114](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L114)

## Accessors

### currentPointer

• `get` **currentPointer**(): `number`

Gets the current pointer.

**`Memberof`**

LimitedList

#### Returns

`number`

#### Defined in

[lib/helpers/lists.ts:158](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L158)

___

### length

• `get` **length**(): `number`

Contains the Length of the list.

**`Memberof`**

LimitedList

#### Returns

`number`

#### Defined in

[lib/helpers/lists.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L148)

## Methods

### current

▸ **current**(): `T`

Returns the current item, the pointer is showing at.

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:211](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L211)

___

### first

▸ **first**(): `T`

Returns the Pointer to the first item.

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L176)

___

### forEach

▸ **forEach**(`callbackFn`, `thisArg?`): `void`

Helper to iterate over all items.

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackFn` | (`item`: `T`, `index`: `number`, `array`: `T`[]) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Defined in

[lib/helpers/lists.ts:253](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L253)

___

### last

▸ **last**(): `T`

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:162](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L162)

___

### next

▸ **next**(): `T`

#### Returns

`T`

#### Defined in

[lib/helpers/lists.ts:221](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L221)

___

### pop

▸ **pop**(`current?`): `T`

Pops the last element. If there is no element undefined is returned.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `current` | `boolean` | `false` |

#### Returns

`T`

The last element.

#### Defined in

[lib/helpers/lists.ts:235](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L235)

___

### previous

▸ **previous**(): `T`

Returns the last item. Adapts the pointer and the
current item is the last item.
example:
     l = limited.last()
     c = limited.current()

     l == c -> True

#### Returns

`T`

The last element.

#### Defined in

[lib/helpers/lists.ts:197](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L197)

___

### push

▸ **push**(`data`): `number`

Adds Data to the Stack. The Pointer is getting adapted.

**`Memberof`**

LimitedList

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `T` |

#### Returns

`number`

#### Defined in

[lib/helpers/lists.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/lists.ts#L126)
