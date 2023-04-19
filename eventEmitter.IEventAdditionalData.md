# Interface: IEventAdditionalData

[eventEmitter](../wiki/eventEmitter).IEventAdditionalData

Defines the data, that are share on event emitting.

## Hierarchy

- **`IEventAdditionalData`**

  ↳ [`ITopicSetContentOptions`](../wiki/types.nope.ITopicSetContentOptions)

  ↳ [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange)

## Table of contents

### Properties

- [args](../wiki/eventEmitter.IEventAdditionalData#args)
- [forced](../wiki/eventEmitter.IEventAdditionalData#forced)
- [sender](../wiki/eventEmitter.IEventAdditionalData#sender)
- [timestamp](../wiki/eventEmitter.IEventAdditionalData#timestamp)

## Properties

### args

• **args**: `any`[]

Additional arguments, share during emitting the message.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L120)

___

### forced

• **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L116)

___

### sender

• **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L108)

___

### timestamp

• **timestamp**: `number`

A Timestamp of the message

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L112)
