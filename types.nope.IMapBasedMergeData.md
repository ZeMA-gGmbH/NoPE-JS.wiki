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

## Properties

### amountOf

 **amountOf**: `Map`<`ExtractedKey`, `number`\>

Adds a dinfition of the Amounts, of the elements.

___

### conflicts

 **conflicts**: `Map`<`ExtractedKey`, `Set`<`ExtractedValue`\>\>

Contains conflicts.
key = ExtractedKey;
value =  All determined different Values.

___

### data

 **data**: [`INopeObservable`](../wiki/observables.INopeObservable)<`ExtractedValue`[], `ExtractedValue`[], `ExtractedValue`[], [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

The simplified data. A simple List, containing only the Values for all Keys.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[data](../wiki/types.nope.IMergeData#data)

___

### extractedKey

 **extractedKey**: `ExtractedKey`[]

Contains the extracted Keys as Array.

___

### extractedValue

 **extractedValue**: `ExtractedValue`[]

Contains the extracted Values.

___

### keyMapping

 **keyMapping**: `Map`<`OriginalKey`, `Set`<`ExtractedKey`\>\>

Contains the Mapping of the original Key to the Extracted Key.
key = OriginalKey;
value = Set<ExtractedKey>;

___

### keyMappingReverse

 **keyMappingReverse**: `Map`<`ExtractedKey`, `Set`<`OriginalKey`\>\>

Contains the Mapping of the `extracted Key` to the `original Key`.
key = ExtractedKey;
value = OriginalKey;

___

### onChange

 **onChange**: [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<{ `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, { `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, { `added`: `ExtractedValue`[] ; `removed`: `ExtractedValue`[]  }, [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)\>

Event Emitter, which is called on changes, with the removed and Added Items.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[onChange](../wiki/types.nope.IMergeData#onchange)

___

### orgKeyToExtractedValue

 **orgKeyToExtractedValue**: `Map`<`OriginalKey`, `Set`<`ExtractedValue`\>\>

Maps the Original Key to the Extracted value;

___

### originalData

 **originalData**: `Map`<`OriginalKey`, `OriginalValue`\>

The Original Data.

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[originalData](../wiki/types.nope.IMergeData#originaldata)

___

### simplified

 **simplified**: `Map`<`ExtractedKey`, `ExtractedValue`\>

Simplifed Data Access.

## Methods

### dispose

**dispose**(): `void`

Removes all subscriptions.

**`Author`**

M.Karkowski

**`Memberof`**

IMergeData

#### Returns

`void`

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[dispose](../wiki/types.nope.IMergeData#dispose)

___

### update

**update**(`data?`): `void`

Function, which must be called on data updates.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data?` | `Map`<`OriginalKey`, `OriginalValue`\> | The updated Data. |

#### Returns

`void`

#### Inherited from

[IMergeData](../wiki/types.nope.IMergeData).[update](../wiki/types.nope.IMergeData#update)
