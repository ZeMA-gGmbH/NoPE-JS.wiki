# Interface: IExternalEventMsg

[types](../wiki/types).[nope](../wiki/types.nope).IExternalEventMsg

Element, showing the changes, of data. This contains the path and the updated data.

## Hierarchy

- [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange)

  ↳ **`IExternalEventMsg`**

## Properties

### args

 **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[args](../wiki/types.nope.IIncrementalChange#args)

___

### data

 **data**: `unknown`

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[data](../wiki/types.nope.IIncrementalChange#data)

___

### forced

 **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[forced](../wiki/types.nope.IIncrementalChange#forced)

___

### path

 **path**: `string`

The Topic, on which it was hosted

#### Overrides

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[path](../wiki/types.nope.IIncrementalChange#path)

___

### sender

 **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[sender](../wiki/types.nope.IIncrementalChange#sender)

___

### timestamp

 **timestamp**: `number`

A Timestamp of the message

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[timestamp](../wiki/types.nope.IIncrementalChange#timestamp)
