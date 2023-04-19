# Interface: IExternalEventMsg

[types](../wiki/types).[nope](../wiki/types.nope).IExternalEventMsg

Element, showing the changes, of data. This contains the path and the updated data.

## Hierarchy

- [`IIncrementalChange`](../wiki/types.nope.IIncrementalChange)

  ↳ **`IExternalEventMsg`**

## Table of contents

### Properties

- [args](../wiki/types.nope.IExternalEventMsg#args)
- [data](../wiki/types.nope.IExternalEventMsg#data)
- [forced](../wiki/types.nope.IExternalEventMsg#forced)
- [path](../wiki/types.nope.IExternalEventMsg#path)
- [sender](../wiki/types.nope.IExternalEventMsg#sender)
- [timestamp](../wiki/types.nope.IExternalEventMsg#timestamp)

## Properties

### args

• **args**: `any`[]

Additional arguments, share during emitting the message.

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[args](../wiki/types.nope.IIncrementalChange#args)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:120](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L120)

___

### data

• **data**: `unknown`

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[data](../wiki/types.nope.IIncrementalChange#data)

#### Defined in

[lib/types/nope/nopePubSub.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopePubSub.interface.ts#L116)

___

### forced

• **forced**: `boolean`

Flag to indicate, that the message must be emitted or not

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[forced](../wiki/types.nope.IIncrementalChange#forced)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:116](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L116)

___

### path

• **path**: `string`

The Topic, on which it was hosted

#### Overrides

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[path](../wiki/types.nope.IIncrementalChange#path)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:338](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L338)

___

### sender

• **sender**: `string`

An Id of an element that emits the change. This
id can be used to determine cycles in the emitting process

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[sender](../wiki/types.nope.IIncrementalChange#sender)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:108](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L108)

___

### timestamp

• **timestamp**: `number`

A Timestamp of the message

#### Inherited from

[IIncrementalChange](../wiki/types.nope.IIncrementalChange).[timestamp](../wiki/types.nope.IIncrementalChange#timestamp)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:112](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L112)
