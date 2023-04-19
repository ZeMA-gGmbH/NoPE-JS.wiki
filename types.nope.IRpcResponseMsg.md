# Interface: IRpcResponseMsg

[types](../wiki/types).[nope](../wiki/types.nope).IRpcResponseMsg

## Table of contents

### Properties

- [error](../wiki/types.nope.IRpcResponseMsg#error)
- [result](../wiki/types.nope.IRpcResponseMsg#result)
- [sink](../wiki/types.nope.IRpcResponseMsg#sink)
- [taskId](../wiki/types.nope.IRpcResponseMsg#taskid)

## Properties

### error

• `Optional` **error**: `Object`

Property containing the error, if
it occourd.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `error` | `any` |
| `msg` | `string` |

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:418](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L418)

___

### result

• `Optional` **result**: `any`

Property containing the result. Is
only present, if no error exists.

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:411](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L411)

___

### sink

• `Optional` **sink**: `string`

Sink for the data (the modules provide them.)

**`Author`**

M.Karkowski

**`Memberof`**

IRpcResponseMsg

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:404](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L404)

___

### taskId

• **taskId**: `string`

ID of the Task.

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:396](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L396)
