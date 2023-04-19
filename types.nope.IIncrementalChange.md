# Interface: IIncrementalChange

[types](../wiki/types).[nope](../wiki/types.nope).IIncrementalChange

Element, showing the changes, of data. This contains the path and the updated data.

## Hierarchy

- [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)

  ↳ **`IIncrementalChange`**

  ↳↳ [`IDataChangedMsg`](../wiki/types.nope.IDataChangedMsg)

  ↳↳ [`IExternalEventMsg`](../wiki/types.nope.IExternalEventMsg)

## Properties

### args

 **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[args](../wiki/eventEmitter.IEventAdditionalData#args)

___

### data

 **data**: `unknown`

___

### forced

 **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[forced](../wiki/eventEmitter.IEventAdditionalData#forced)

___

### path

 **path**: `string`

___

### sender

 **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[sender](../wiki/eventEmitter.IEventAdditionalData#sender)

___

### timestamp

 **timestamp**: `number`

A Timestamp of the message

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[timestamp](../wiki/eventEmitter.IEventAdditionalData#timestamp)
