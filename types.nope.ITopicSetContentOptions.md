# Interface: ITopicSetContentOptions

[types](../wiki/types).[nope](../wiki/types.nope).ITopicSetContentOptions

Defines the data, that are share on event emitting.

## Hierarchy

- [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)

  ↳ **`ITopicSetContentOptions`**

## Table of contents

### Properties

- [args](../wiki/types.nope.ITopicSetContentOptions#args)
- [forced](../wiki/types.nope.ITopicSetContentOptions#forced)
- [sender](../wiki/types.nope.ITopicSetContentOptions#sender)
- [timestamp](../wiki/types.nope.ITopicSetContentOptions#timestamp)
- [topicOfChange](../wiki/types.nope.ITopicSetContentOptions#topicofchange)
- [topicOfContent](../wiki/types.nope.ITopicSetContentOptions#topicofcontent)
- [topicOfSubscription](../wiki/types.nope.ITopicSetContentOptions#topicofsubscription)

## Properties

### args

• **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[args](../wiki/eventEmitter.IEventAdditionalData#args)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L120)

___

### forced

• **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[forced](../wiki/eventEmitter.IEventAdditionalData#forced)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L116)

___

### sender

• **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[sender](../wiki/eventEmitter.IEventAdditionalData#sender)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L108)

___

### timestamp

• **timestamp**: `number`

A Timestamp of the message

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[timestamp](../wiki/eventEmitter.IEventAdditionalData#timestamp)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L112)

___

### topicOfChange

• **topicOfChange**: `string`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:20](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L20)

___

### topicOfContent

• **topicOfContent**: `string`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:19](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L19)

___

### topicOfSubscription

• **topicOfSubscription**: `string`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:18](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L18)
