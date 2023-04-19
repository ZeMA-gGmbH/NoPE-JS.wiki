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

 `Optional` **additionalItems**: `boolean` \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

___

### additionalProperties

 `Optional` **additionalProperties**: `boolean` \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

___

### allOf

 `Optional` **allOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

___

### anyOf

 `Optional` **anyOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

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

▪ [key: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

___

### dependencies

 `Optional` **dependencies**: `Object`

If the key is present as a property then the
string of properties must also be present.
If the value is a JSON Schema then it must
also be valid for the object if the key is
present.

#### Index signature

▪ [key: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| `string`[]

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

### inputs

 `Optional` **inputs**: [`INopeDescriptorFunctionParameter`](../wiki/types.nope.INopeDescriptorFunctionParameter)[]

Data-Field, which must be filled out, if we are describing a function. This will describe the entire data of the inputs.

___

### items

 `Optional` **items**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

___

### maxItems

 `Optional` **maxItems**: `number`

max. amount of items, the array is allwoed to contain.

___

### maxLength

 `Optional` **maxLength**: `number`

Max length of the string.

___

### maxProperties

 `Optional` **maxProperties**: `number`

___

### maximum

 `Optional` **maximum**: `number`

___

### minItems

 `Optional` **minItems**: `number`

min. amount of items, the array must contain.

___

### minLength

 `Optional` **minLength**: `number`

Min length of the string.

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

 `Optional` **not**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

The entity being validated must not match this schema

___

### oneOf

 `Optional` **oneOf**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)[]

___

### outputs

 `Optional` **outputs**: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor) \| [`INopeDescriptorFunctionParameter`](../wiki/types.nope.INopeDescriptorFunctionParameter)[]

The Return (output) of a function. This must be provided if the type is set to ***function*** [type](../wiki/types.nope.INopeDescriptor#type)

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

▪ [pattern: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

___

### properties

 `Optional` **properties**: `Object`

The keys that can exist on the object with the
json schema that should validate their value

#### Index signature

▪ [property: `string`]: [`INopeDescriptor`](../wiki/types.nope.INopeDescriptor)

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

 `Optional` **type**: [`INopeDescriptorSchemaTypes`](../wiki/types.nope#inopedescriptorschematypes)

The basic type of this schema, can be one of
['string' | 'number' | 'object' | 'array' | 'boolean' | 'null']
or an array of the acceptable types

___

### uniqueItems

 `Optional` **uniqueItems**: `boolean`

Flag, to define, that every item in the array must be unique.
