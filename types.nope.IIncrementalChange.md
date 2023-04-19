# Interface: IIncrementalChange

[types](../wiki/types).[nope](../wiki/types.nope).IIncrementalChange

Element, showing the changes, of data. This contains the path and the updated data.

## Hierarchy

- [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData)

  ↳ **`IIncrementalChange`**

  ↳↳ [`IDataChangedMsg`](../wiki/types.nope.IDataChangedMsg)

  ↳↳ [`IExternalEventMsg`](../wiki/types.nope.IExternalEventMsg)

## Table of contents

### Properties

- [args](../wiki/types.nope.IIncrementalChange#args)
- [data](../wiki/types.nope.IIncrementalChange#data)
- [forced](../wiki/types.nope.IIncrementalChange#forced)
- [path](../wiki/types.nope.IIncrementalChange#path)
- [sender](../wiki/types.nope.IIncrementalChange#sender)
- [timestamp](../wiki/types.nope.IIncrementalChange#timestamp)

## Properties

### args

• **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[args](../wiki/eventEmitter.IEventAdditionalData#args)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L120)

___

### data

• **data**: `unknown`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L116)

___

### forced

• **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IEventAdditionalData](../wiki/eventEmitter.IEventAdditionalData).[forced](../wiki/eventEmitter.IEventAdditionalData#forced)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L116)

___

### path

• **path**: `string`

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:115](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L115)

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
