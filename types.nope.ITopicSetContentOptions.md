# Interface: ITopicSetContentOptions

[types](../wiki/types).[nope](../wiki/types.nope).ITopicSetContentOptions

Defines the data, that are share on event emitting.

## Hierarchy

- [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)

  ↳ **`ITopicSetContentOptions`**

## Properties

### args

 **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[args](../wiki/eventEmitter.IEventAdditionalData#args)

___

### forced

 **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[forced](../wiki/eventEmitter.IEventAdditionalData#forced)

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

___

### topicOfChange

 **topicOfChange**: `string`

___

### topicOfContent

 **topicOfContent**: `string`

___

### topicOfSubscription

 **topicOfSubscription**: `string`
