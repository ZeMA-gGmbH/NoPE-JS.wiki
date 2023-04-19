# Interface: IEventAdditionalData

[eventEmitter](../wiki/eventEmitter).IEventAdditionalData

Defines the data, that are share on event emitting.

## Hierarchy

- **`IEventAdditionalData`**

  ↳ [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)

  ↳ [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange)

## Properties

### args

 **args**: `any`[]

Additional arguments, share during emitting the message.

___

### forced

 **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

___

### sender

 **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

___

### timestamp

 **timestamp**: `number`

A Timestamp of the message
