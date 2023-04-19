# Interface: IMapBasedMergeData<OriginalKey, OriginalValue, ExtractedKey, ExtractedValue\>

[types](../wiki/types).[nope](../wiki/types.nope).IMapBasedMergeData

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
| `OriginalKey` | `OriginalKey` |
| `OriginalValue` | `OriginalValue` |
| `ExtractedKey` | `OriginalKey` |
| `ExtractedValue` | `OriginalValue` |

## Hierarchy

- [`IMergeData`](../wiki/types.nope.IMergeData)<`ExtractedValue`, `Map`<`OriginalKey`, `OriginalValue`\>\>

  ↳ **`IMapBasedMergeData`**

## Table of contents

### Properties

- [amountOf](../wiki/types.nope.IMapBasedMergeData#amountof)
- [conflicts](../wiki/types.nope.IMapBasedMergeData#conflicts)
- [data](../wiki/types.nope.IMapBasedMergeData#data)
- [extractedKey](../wiki/types.nope.IMapBasedMergeData#extractedkey)
- [extractedValue](../wiki/types.nope.IMapBasedMergeData#extractedvalue)
- [keyMapping](../wiki/types.nope.IMapBasedMergeData#keymapping)
- [keyMappingReverse](../wiki/types.nope.IMapBasedMergeData#keymappingreverse)
- [onChange](../wiki/types.nope.IMapBasedMergeData#onchange)
- [orgKeyToExtractedValue](../wiki/types.nope.IMapBasedMergeData#orgkeytoextractedvalue)
- [originalData](../wiki/types.nope.IMapBasedMergeData#originaldata)
- [simplified](../wiki/types.nope.IMapBasedMergeData#simplified)

### Methods

- [dispose](../wiki/types.nope.IMapBasedMergeData#dispose)
- [update](../wiki/types.nope.IMapBasedMergeData#update)

## Properties

### amountOf

• **amountOf**: `Map`<`ExtractedKey`, `number`\>

Adds a dinfition of the Amounts, of the elements.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:52](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L52)

___

### conflicts

• **conflicts**: `Map`<`ExtractedKey`, `Set`<`ExtractedValue`\>\>

Contains conflicts.
key = ExtractedKey;
value =  All determined different Values.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:78](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L78)

___

### data

• **data**: [`INopeObservable`](../wiki/observables.INopeObservable)<`ExtractedValue`[], `ExtractedValue`[], `ExtractedValue`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

The simplified data. A simple List, containing only the Values for all Keys.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[data](../wiki/types.nope.IMergeData#data)

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L22)

___

### extractedKey

• **extractedKey**: `ExtractedKey`[]

Contains the extracted Keys as Array.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:88](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L88)

___

### extractedValue

• **extractedValue**: `ExtractedValue`[]

Contains the extracted Values.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:93](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L93)

___

### keyMapping

• **keyMapping**: `Map`<`OriginalKey`, `Set`<`ExtractedKey`\>\>

Contains the Mapping of the original Key to the Extracted Key.
key = OriginalKey;
value = Set<ExtractedKey>;

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:64](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L64)

___

### keyMappingReverse

• **keyMappingReverse**: `Map`<`ExtractedKey`, `Set`<`OriginalKey`\>\>

Contains the Mapping of the `extracted Key` to the `original Key`.
key = ExtractedKey;
value = OriginalKey;

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L71)

___

### onChange

• **onChange**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<{ `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, { `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, { `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Event Emitter, which is called on changes, with the removed and Added Items.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[onChange](../wiki/types.nope.IMergeData#onchange)

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:15](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L15)

___

### orgKeyToExtractedValue

• **orgKeyToExtractedValue**: `Map`<`OriginalKey`, `Set`<`ExtractedValue`\>\>

Maps the Original Key to the Extracted value;

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L83)

___

### originalData

• **originalData**: `Map`<`OriginalKey`, `OriginalValue`\>

The Original Data.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[originalData](../wiki/types.nope.IMergeData#originaldata)

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L32)

___

### simplified

• **simplified**: `Map`<`ExtractedKey`, `ExtractedValue`\>

Simplifed Data Access.

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:57](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L57)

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

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[dispose](../wiki/types.nope.IMergeData#dispose)

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:40](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L40)

___

### update

▸ **update**(`data?`): `void`

Function, which must be called on data updates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data?` | `Map`<`OriginalKey`, `OriginalValue`\> | The updated Data. |

#### Returns

`void`

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[update](../wiki/types.nope.IMergeData#update)

#### Defined in

[lib/types/nope/nopeHelpers.interface.ts:27](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeHelpers.interface.ts#L27)
