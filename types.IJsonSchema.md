# Interface: IJsonSchema

[types](../wiki/types).IJsonSchema

Definition for a JSON Schema

**`Export`**

IJsonSchema

## Properties

### $id

 `Optional` **$id**: `string`

This is important because it tells refs where
the root of the document is located

___

### $ref

 `Optional` **$ref**: `string`

___

### $schema

 `Optional` **$schema**: `string`

___

### additionalItems

 `Optional` **additionalItems**: `boolean` \| [`IJsonSchema`](../wiki/types.IJsonSchema)

___

### additionalProperties

 `Optional` **additionalProperties**: `boolean` \| [`IJsonSchema`](../wiki/types.IJsonSchema)

___

### allOf

 `Optional` **allOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

___

### anyOf

 `Optional` **anyOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

___

### default

 `Optional` **default**: `any`

Default json for the object represented by

___

### definitions

 `Optional` **definitions**: `Object`

Holds simple JSON Schema definitions for
referencing from elsewhere.

#### Index signature

▪ [key: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

___

### dependencies

 `Optional` **dependencies**: `Object`

If the key is present as a property then the
string of properties must also be present.
If the value is a JSON Schema then it must
also be valid for the object if the key is
present.

#### Index signature

▪ [key: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema) \| `string`[]

___

### description

 `Optional` **description**: `string`

Schema description

___

### enum

 `Optional` **enum**: `any`[]

Enumerates the values that this schema can be
e.g.

{
 "type": "string",
 "enum": ["red", "green", "blue"]
}

___

### examples

 `Optional` **examples**: `any`

___

### exclusiveMaximum

 `Optional` **exclusiveMaximum**: `boolean`

If true maximum must be > value, >= otherwise

___

### exclusiveMinimum

 `Optional` **exclusiveMinimum**: `boolean`

If true minimum must be < value, <= otherwise

___

### items

 `Optional` **items**: [`IJsonSchema`](../wiki/types.IJsonSchema) \| [`IJsonSchema`](../wiki/types.IJsonSchema)[]

___

### maxItems

 `Optional` **maxItems**: `number`

___

### maxLength

 `Optional` **maxLength**: `number`

___

### maxProperties

 `Optional` **maxProperties**: `number`

___

### maximum

 `Optional` **maximum**: `number`

___

### minItems

 `Optional` **minItems**: `number`

___

### minLength

 `Optional` **minLength**: `number`

___

### minProperties

 `Optional` **minProperties**: `number`

___

### minimum

 `Optional` **minimum**: `number`

___

### multipleOf

 `Optional` **multipleOf**: `number`

The value must be a multiple of the number
(e.g. 10 is a multiple of 5)

___

### not

 `Optional` **not**: [`IJsonSchema`](../wiki/types.IJsonSchema)

The entity being validated must not match this schema

___

### oneOf

 `Optional` **oneOf**: [`IJsonSchema`](../wiki/types.IJsonSchema)[]

___

### pattern

 `Optional` **pattern**: `string`

This is a regex string that the value must
conform to

___

### patternProperties

 `Optional` **patternProperties**: `Object`

The key of this object is a regex for which
properties the schema applies to

#### Index signature

▪ [pattern: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

___

### properties

 `Optional` **properties**: `Object`

The keys that can exist on the object with the
json schema that should validate their value

#### Index signature

▪ [property: `string`]: [`IJsonSchema`](../wiki/types.IJsonSchema)

___

### required

 `Optional` **required**: `string`[]

Props that must be integrated

___

### title

 `Optional` **title**: `string`

Title of the schema

___

### type

 `Optional` **type**: [`IJsonSchemaTypes`](../wiki/types#ijsonschematypes)

The basic type of this schema, can be one of
['string' | 'number' | 'object' | 'array' | 'boolean' | 'null']
or an array of the acceptable types

___

### uniqueItems

 `Optional` **uniqueItems**: `boolean`
