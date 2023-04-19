# Namespace: schema

[helpers](../wiki/helpers).schema

## Table of contents

### Functions

- [flattenSchema](../wiki/helpers.schema#flattenschema)
- [isJsonSchema](../wiki/helpers.schema#isjsonschema)
- [nestSchema](../wiki/helpers.schema#nestschema)
- [reduceSchema](../wiki/helpers.schema#reduceschema)
- [schemaGetDefinition](../wiki/helpers.schema#schemagetdefinition)

## Functions

### flattenSchema

▸ **flattenSchema**(`schema`, `prePath?`, `postPath?`, `splitChar?`, `definitions?`): [`IJsonSchema`](../wiki/types.IJsonSchema)

A Helper to flatten a schema. This will add additional "$ref" items instead of nested items.
This will perhaps help to reduce the amount of data.

**`Author`**

M.Karkowski

**`Export`**

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `schema` | [`IJsonSchema`](../wiki/types.IJsonSchema) | `undefined` | The Schema used as input. This will be flattend |
| `prePath?` | `string` | `"root"` | The Name of the Schema. It is used for the "main" definition |
| `postPath?` | `string` | `""` | An additional path for every item which is added to the name. example "msg" |
| `splitChar?` | `string` | `SPLITCHAR` | The char to split the elements. |
| `definitions?` | [`IJsonSchema`](../wiki/types.IJsonSchema) | `undefined` | - |

#### Returns

[`IJsonSchema`](../wiki/types.IJsonSchema)

The Adapted Item.

#### Defined in

[lib/helpers/jsonSchemaMethods.ts:82](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/jsonSchemaMethods.ts#L82)

___

### isJsonSchema

▸ **isJsonSchema**(`schema`): `boolean`

A Helper Function, to test, if the given schema is a JSON Schema or whether it contains a method description

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `schema` | [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| [`IJsonSchema`](../wiki/types.IJsonSchema) | The Schema to Test |

#### Returns

`boolean`

#### Defined in

[lib/helpers/jsonSchemaMethods.ts:389](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/jsonSchemaMethods.ts#L389)

___

### nestSchema

▸ **nestSchema**(`schema`): [`IJsonSchema`](../wiki/types.IJsonSchema)

Function to Flatten a JSON-Schema.

#### Parameters

| Name | Type |
| :------ | :------ |
| `schema` | [`IJsonSchema`](../wiki/types.IJsonSchema) |

#### Returns

[`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/helpers/jsonSchemaMethods.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/jsonSchemaMethods.ts#L22)

___

### reduceSchema

▸ **reduceSchema**(`schema`, `getName?`): [`IJsonSchema`](../wiki/types.IJsonSchema)

Helper Function to reduce the Schema and remove multiple definitions.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `schema` | [`IJsonSchema`](../wiki/types.IJsonSchema) | `undefined` |
| `getName` | (`schema`: [`IJsonSchema`](../wiki/types.IJsonSchema), `names`: `string`[]) => `string` | `_defaultCombiner` |

#### Returns

[`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/helpers/jsonSchemaMethods.ts:279](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/jsonSchemaMethods.ts#L279)

___

### schemaGetDefinition

▸ **schemaGetDefinition**(`schema`, `reference`): `any`

Function to get a Schemas Definition

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `schema` | [`IJsonSchema`](../wiki/types.IJsonSchema) | the JSON-Schema |
| `reference` | `string` | the path of the relevant definition. |

#### Returns

`any`

#### Defined in

[lib/helpers/jsonSchemaMethods.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/helpers/jsonSchemaMethods.ts#L65)
