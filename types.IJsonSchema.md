# Interface: IJsonSchema

[types](../wiki/types).IJsonSchema

Definition for a JSON Schema

**`Export`**

IJsonSchema

## Table of contents

### Properties

- [$id](../wiki/types.IJsonSchema#$id)
- [$ref](../wiki/types.IJsonSchema#$ref)
- [$schema](../wiki/types.IJsonSchema#$schema)
- [additionalItems](../wiki/types.IJsonSchema#additionalitems)
- [additionalProperties](../wiki/types.IJsonSchema#additionalproperties)
- [allOf](../wiki/types.IJsonSchema#allof)
- [anyOf](../wiki/types.IJsonSchema#anyof)
- [default](../wiki/types.IJsonSchema#default)
- [definitions](../wiki/types.IJsonSchema#definitions)
- [dependencies](../wiki/types.IJsonSchema#dependencies)
- [description](../wiki/types.IJsonSchema#description)
- [enum](../wiki/types.IJsonSchema#enum)
- [examples](../wiki/types.IJsonSchema#examples)
- [exclusiveMaximum](../wiki/types.IJsonSchema#exclusivemaximum)
- [exclusiveMinimum](../wiki/types.IJsonSchema#exclusiveminimum)
- [items](../wiki/types.IJsonSchema#items)
- [maxItems](../wiki/types.IJsonSchema#maxitems)
- [maxLength](../wiki/types.IJsonSchema#maxlength)
- [maxProperties](../wiki/types.IJsonSchema#maxproperties)
- [maximum](../wiki/types.IJsonSchema#maximum)
- [minItems](../wiki/types.IJsonSchema#minitems)
- [minLength](../wiki/types.IJsonSchema#minlength)
- [minProperties](../wiki/types.IJsonSchema#minproperties)
- [minimum](../wiki/types.IJsonSchema#minimum)
- [multipleOf](../wiki/types.IJsonSchema#multipleof)
- [not](../wiki/types.IJsonSchema#not)
- [oneOf](../wiki/types.IJsonSchema#oneof)
- [pattern](../wiki/types.IJsonSchema#pattern)
- [patternProperties](../wiki/types.IJsonSchema#patternproperties)
- [properties](../wiki/types.IJsonSchema#properties)
- [required](../wiki/types.IJsonSchema#required)
- [title](../wiki/types.IJsonSchema#title)
- [type](../wiki/types.IJsonSchema#type)
- [uniqueItems](../wiki/types.IJsonSchema#uniqueitems)

## Properties

### $id

• `Optional` **$id**: `string`

This is important because it tells refs where
the root of the document is located

#### Defined in

[lib/types/IJSONSchema.ts:32](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L32)

___

### $ref

• `Optional` **$ref**: `string`

#### Defined in

[lib/types/IJSONSchema.ts:21](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L21)

___

### $schema

• `Optional` **$schema**: `string`

#### Defined in

[lib/types/IJSONSchema.ts:22](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L22)

___

### additionalItems

• `Optional` **additionalItems**: `boolean` \| [`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/types/IJSONSchema.ts:95](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L95)

___

### additionalProperties

• `Optional` **additionalProperties**: `boolean` \| [`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/types/IJSONSchema.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L112)

___

### allOf

• `Optional` **allOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

#### Defined in

[lib/types/IJSONSchema.ts:167](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L167)

___

### anyOf

• `Optional` **anyOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

#### Defined in

[lib/types/IJSONSchema.ts:168](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L168)

___

### default

• `Optional` **default**: `any`

Default json for the object represented by

#### Defined in

[lib/types/IJSONSchema.ts:55](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L55)

___

### definitions

• `Optional` **definitions**: `Object`

Holds simple JSON Schema definitions for
referencing from elsewhere.

#### Index signature

▪ [key: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/types/IJSONSchema.ts:118](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L118)

___

### dependencies

• `Optional` **dependencies**: `Object`

If the key is present as a property then the
string of properties must also be present.
If the value is a JSON Schema then it must
also be valid for the object if the key is
present.

#### Index signature

▪ [key: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema) \| `string`[]

#### Defined in

[lib/types/IJSONSchema.ts:139](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L139)

___

### description

• `Optional` **description**: `string`

Schema description

#### Defined in

[lib/types/IJSONSchema.ts:48](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L48)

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

[lib/types/IJSONSchema.ts:154](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L154)

___

### examples

• `Optional` **examples**: `any`

#### Defined in

[lib/types/IJSONSchema.ts:50](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L50)

___

### exclusiveMaximum

• `Optional` **exclusiveMaximum**: `boolean`

If true maximum must be > value, >= otherwise

#### Defined in

[lib/types/IJSONSchema.ts:71](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L71)

___

### exclusiveMinimum

• `Optional` **exclusiveMinimum**: `boolean`

If true minimum must be < value, <= otherwise

#### Defined in

[lib/types/IJSONSchema.ts:77](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L77)

___

### items

• `Optional` **items**: [`IJsonSchema`](../wiki/types.IJsonSchema) \| [`IJsonSchema`](../wiki/types.IJsonSchema)[]

#### Defined in

[lib/types/IJSONSchema.ts:96](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L96)

___

### maxItems

• `Optional` **maxItems**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:97](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L97)

___

### maxLength

• `Optional` **maxLength**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:83](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L83)

___

### maxProperties

• `Optional` **maxProperties**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:105](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L105)

___

### maximum

• `Optional` **maximum**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L66)

___

### minItems

• `Optional` **minItems**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:98](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L98)

___

### minLength

• `Optional` **minLength**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:84](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L84)

___

### minProperties

• `Optional` **minProperties**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:106](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L106)

___

### minimum

• `Optional` **minimum**: `number`

#### Defined in

[lib/types/IJSONSchema.ts:72](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L72)

___

### multipleOf

• `Optional` **multipleOf**: `number`

The value must be a multiple of the number
(e.g. 10 is a multiple of 5)

#### Defined in

[lib/types/IJSONSchema.ts:65](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L65)

___

### not

• `Optional` **not**: [`IJsonSchema`](../wiki/types.IJsonSchema)

The entity being validated must not match this schema

#### Defined in

[lib/types/IJSONSchema.ts:174](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L174)

___

### oneOf

• `Optional` **oneOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

#### Defined in

[lib/types/IJSONSchema.ts:169](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L169)

___

### pattern

• `Optional` **pattern**: `string`

This is a regex string that the value must
conform to

#### Defined in

[lib/types/IJSONSchema.ts:89](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L89)

___

### patternProperties

• `Optional` **patternProperties**: `Object`

The key of this object is a regex for which
properties the schema applies to

#### Index signature

▪ [pattern: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/types/IJSONSchema.ts:130](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L130)

___

### properties

• `Optional` **properties**: `Object`

The keys that can exist on the object with the
json schema that should validate their value

#### Index signature

▪ [property: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

#### Defined in

[lib/types/IJSONSchema.ts:124](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L124)

___

### required

• `Optional` **required**: `string`[]

Props that must be integrated

#### Defined in

[lib/types/IJSONSchema.ts:111](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L111)

___

### title

• `Optional` **title**: `string`

Title of the schema

#### Defined in

[lib/types/IJSONSchema.ts:43](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L43)

___

### type

• `Optional` **type**: [`IJsonSchemaTypes`](../wiki/types#ijsonschematypes)

The basic type of this schema, can be one of
['string' | 'number' | 'object' | 'array' | 'boolean' | 'null']
or an array of the acceptable types

#### Defined in

[lib/types/IJSONSchema.ts:161](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L161)

___

### uniqueItems

• `Optional` **uniqueItems**: `boolean`

#### Defined in

[lib/types/IJSONSchema.ts:99](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/IJSONSchema.ts#L99)
