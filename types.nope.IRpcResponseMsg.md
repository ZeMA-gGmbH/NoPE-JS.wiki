# Interface: IRpcResponseMsg

[types](../wiki/types).[nope](../wiki/types.nope).IRpcResponseMsg

## Properties

### error

 `Optional` **error**: `Object`

Property containing the error, if
it occourd.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `any` |
| `msg` | `string` |

___

### result

 `Optional` **result**: `any`

Property containing the result. Is
only present, if no error exists.

___

### sink

 `Optional` **sink**: `string`

Sink for the data (the modules provide them.)

**`Author`**

M.Karkowski

**`Memberof`**

IRpcResponseMsg

___

### taskId

 **taskId**: `string`

ID of the Task.
