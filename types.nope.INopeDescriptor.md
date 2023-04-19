# Interface: INopeDescriptor

[types](../wiki/types).[nope](../wiki/types.nope).INopeDescriptor

# INopeDescriptor

A generic descriptor of data or a function. This descriptors will be used to describe `NoPE` data-points or functions. The Descriptor is based on **JSON-Schemas** (see [here](https://json-schema.org/) for more details).

## Describing data

A valid example - *describing some data* - is given below (in the form of `JSON`-data). This example matches a **JSON-Schema**: *

```json
{
 "title": "Person",
 "type": "object",
 "properties": {
   "firstName": {
     "type": "string",
     "description": "The person's first name."
   },
   "lastName": {
     "type": "string",
     "description": "The person's last name."
   },
   "age": {
     "description": "Age in years which must be equal to or greater than zero.",
     "type": "integer",
     "minimum": 0
   }
 }
}
```
## Describing functions

A valid example - *describing a function* - is given below (in the form of `JSON`-data):

```json
{
 "type": "function",
 "description": "A Sample Function",
 "inputs": [
   {
     "name": "parameter_01",
     "description": "The first Parameter of the Function",
     "schema": {
       "type":"string",
       "maxLength": 10
     }
   },
   {
     "name": "parameter_02",
     "description": "The second Parameter of the Function. This is optional",
     "optional": true,
     "schema": {
       "type":"boolean"
     }
   }
 ]
}
```

**`Export`**

INopeDescriptor

## Table of contents

### Properties

- [$id](../wiki/types.nope.INopeDescriptor#$id)
- [$ref](../wiki/types.nope.INopeDescriptor#$ref)
- [$schema](../wiki/types.nope.INopeDescriptor#$schema)
- [additionalItems](../wiki/types.nope.INopeDescriptor#additionalitems)
- [additionalProperties](../wiki/types.nope.INopeDescriptor#additionalproperties)
- [allOf](../wiki/types.nope.INopeDescriptor#allof)
- [anyOf](../wiki/types.nope.INopeDescriptor#anyof)
- [default](../wiki/types.nope.INopeDescriptor#default)
- [definitions](../wiki/types.nope.INopeDescriptor#definitions)
- [dependencies](../wiki/types.nope.INopeDescriptor#dependencies)
- [description](../wiki/types.nope.INopeDescriptor#description)
- [enum](../wiki/types.nope.INopeDescriptor#enum)
- [examples](../wiki/types.nope.INopeDescriptor#examples)
- [exclusiveMaximum](../wiki/types.nope.INopeDescriptor#exclusivemaximum)
- [exclusiveMinimum](../wiki/types.nope.INopeDescriptor#exclusiveminimum)
- [inputs](../wiki/types.nope.INopeDescriptor#inputs)
- [items](../wiki/types.nope.INopeDescriptor#items)
- [maxItems](../wiki/types.nope.INopeDescriptor#maxitems)
- [maxLength](../wiki/types.nope.INopeDescriptor#maxlength)
- [maxProperties](../wiki/types.nope.INopeDescriptor#maxproperties)
- [maximum](../wiki/types.nope.INopeDescriptor#maximum)
- [minItems](../wiki/types.nope.INopeDescriptor#minitems)
- [minLength](../wiki/types.nope.INopeDescriptor#minlength)
- [minProperties](../wiki/types.nope.INopeDescriptor#minproperties)
- [minimum](../wiki/types.nope.INopeDescriptor#minimum)
- [multipleOf](../wiki/types.nope.INopeDescriptor#multipleof)
- [not](../wiki/types.nope.INopeDescriptor#not)
- [oneOf](../wiki/types.nope.INopeDescriptor#oneof)
- [outputs](../wiki/types.nope.INopeDescriptor#outputs)
- [pattern](../wiki/types.nope.INopeDescriptor#pattern)
- [patternProperties](../wiki/types.nope.INopeDescriptor#patternproperties)
- [properties](../wiki/types.nope.INopeDescriptor#properties)
- [required](../wiki/types.nope.INopeDescriptor#required)
- [title](../wiki/types.nope.INopeDescriptor#title)
- [type](../wiki/types.nope.INopeDescriptor#type)
- [uniqueItems](../wiki/types.nope.INopeDescriptor#uniqueitems)

## Properties

### $id

• `Optional` **$id**: `string`

This is important because it tells refs where
the root of the document is located

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L108)

___

### $ref

• `Optional` **$ref**: `string`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L97)

___

### $schema

• `Optional` **$schema**: `string`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L98)

___

### additionalItems

• `Optional` **additionalItems**: `boolean` \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:178](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L178)

___

### additionalProperties

• `Optional` **additionalProperties**: `boolean` \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:207](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L207)

___

### allOf

• `Optional` **allOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:262](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L262)

___

### anyOf

• `Optional` **anyOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:263](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L263)

___

### default

• `Optional` **default**: `any`

Default json for the object represented by

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:131](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L131)

___

### definitions

• `Optional` **definitions**: `Object`

Holds simple JSON Schema definitions for
referencing from elsewhere.

#### Index signature

▪ [key: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:213](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L213)

___

### dependencies

• `Optional` **dependencies**: `Object`

If the key is present as a property then the
string of properties must also be present.
If the value is a JSON Schema then it must
also be valid for the object if the key is
present.

#### Index signature

▪ [key: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| `string`[]

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:234](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L234)

___

### description

• `Optional` **description**: `string`

Schema description

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L124)

___

### enum

• `Optional` **enum**: `any`[]

Enumerates the values that this schema can be
e.g.

{
 "type": "string",
 "enum": ["red", "green", "blue"]
}

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:249](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L249)

___

### examples

• `Optional` **examples**: `any`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:126](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L126)

___

### exclusiveMaximum

• `Optional` **exclusiveMaximum**: `boolean`

If true maximum must be > value, >= otherwise

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:147](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L147)

___

### exclusiveMinimum

• `Optional` **exclusiveMinimum**: `boolean`

If true minimum must be < value, <= otherwise

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:153](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L153)

___

### inputs

• `Optional` **inputs**: [`INopeDescriptorFunctionParameter`](../wiki/types.nope.INopeDescriptorFunctionParameter)[]

Data-Field, which must be filled out, if we are describing a function. This will describe the entire data of the inputs.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:274](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L274)

___

### items

• `Optional` **items**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:179](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L179)

___

### maxItems

• `Optional` **maxItems**: `number`

max. amount of items, the array is allwoed to contain.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:184](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L184)

___

### maxLength

• `Optional` **maxLength**: `number`

Max length of the string.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:162](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L162)

___

### maxProperties

• `Optional` **maxProperties**: `number`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:200](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L200)

___

### maximum

• `Optional` **maximum**: `number`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:142](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L142)

___

### minItems

• `Optional` **minItems**: `number`

min. amount of items, the array must contain.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L189)

___

### minLength

• `Optional` **minLength**: `number`

Min length of the string.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:167](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L167)

___

### minProperties

• `Optional` **minProperties**: `number`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:201](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L201)

___

### minimum

• `Optional` **minimum**: `number`

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:148](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L148)

___

### multipleOf

• `Optional` **multipleOf**: `number`

The value must be a multiple of the number
(e.g. 10 is a multiple of 5)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:141](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L141)

___

### not

• `Optional` **not**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

The entity being validated must not match this schema

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:269](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L269)

___

### oneOf

• `Optional` **oneOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:264](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L264)

___

### outputs

• `Optional` **outputs**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| [`INopeDescriptorFunctionParameter`](../wiki/types.nope.INopeDescriptorFunctionParameter)[]

The Return (output) of a function. This must be provided if the type is set to ***function*** [type](../wiki/types.nope.INopeDescriptor#type)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:279](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L279)

___

### pattern

• `Optional` **pattern**: `string`

This is a regex string that the value must
conform to

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:173](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L173)

___

### patternProperties

• `Optional` **patternProperties**: `Object`

The key of this object is a regex for which
properties the schema applies to

#### Index signature

▪ [pattern: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:225](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L225)

___

### properties

• `Optional` **properties**: `Object`

The keys that can exist on the object with the
json schema that should validate their value

#### Index signature

▪ [property: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:219](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L219)

___

### required

• `Optional` **required**: `string`[]

Props that must be integrated

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:206](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L206)

___

### title

• `Optional` **title**: `string`

Title of the schema

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:119](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L119)

___

### type

• `Optional` **type**: [`INopeDescriptorSchemaTypes`](../wiki/types.nope#inopedescriptorschematypes)

The basic type of this schema, can be one of
['string' | 'number' | 'object' | 'array' | 'boolean' | 'null']
or an array of the acceptable types

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:256](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L256)

___

### uniqueItems

• `Optional` **uniqueItems**: `boolean`

Flag, to define, that every item in the array must be unique.

#### Defined in

[lib/types/nope/nopeDescriptor.interface.ts:194](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeDescriptor.interface.ts#L194)
