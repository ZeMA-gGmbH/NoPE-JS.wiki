# Interface: IMergeData<T, K\>

[types](../wiki/types).[nope](../wiki/types.nope).IMergeData

**`Author`**

Martin Karkowski

**`Email`**

m.karkowski@zema.de

**`Create`**

date 2021-11-23 12:31:01

**`Modify`**

date 2021-11-23 12:31:01

**`Desc`**

[description]

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |
| `K` | `any` |

## Hierarchy

- **`IMergeData`**

  ↳ [`IMapBasedMergeData`](../wiki/types.nope.IMapBasedMergeData)

## Table of contents

### Properties

- [data](../wiki/types.nope.IMergeData#data)
- [onChange](../wiki/types.nope.IMergeData#onchange)
- [originalData](../wiki/types.nope.IMergeData#originaldata)

### Methods

- [dispose](../wiki/types.nope.IMergeData#dispose)
- [update](../wiki/types.nope.IMergeData#update)

## Properties

### data

• **data**: [`INopeObservable`](../wiki/observables.INopeObservable)<`T`[], `T`[], `T`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

The simplified data. A simple List, containing only the Values for all Keys.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L22)

___

### onChange

• **onChange**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<{ `added`: `T`[] ; `removed`: `T`[]  }, { `added`: `T`[] ; `removed`: `T`[]  }, { `added`: `T`[] ; `removed`: `T`[]  }, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Event Emitter, which is called on changes, with the removed and Added Items.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:15](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L15)

___

### originalData

• **originalData**: `K`

The Original Data.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L32)

## Methods

### dispose

▸ **dispose**(): `void`

Removes all subscriptions.

**`Author`**

M.Karkowski

**`Memberof`**

IMergeData

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L40)

___

### update

▸ **update**(`data?`): `void`

Function, which must be called on data updates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data?` | `K` | The updated Data. |

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L27)
