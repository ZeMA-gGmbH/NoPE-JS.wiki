# Interface: IRequestTaskWithCallback

[types](../wiki/types).[nope](../wiki/types.nope).IRequestTaskWithCallback

## Hierarchy

- [`IRequestRpcMsg`](../wiki/types.nope.IRequestRpcMsg)

  ↳ **`IRequestTaskWithCallback`**

## Table of contents

### Properties

- [callbacks](../wiki/types.nope.IRequestTaskWithCallback#callbacks)
- [functionId](../wiki/types.nope.IRequestTaskWithCallback#functionid)
- [params](../wiki/types.nope.IRequestTaskWithCallback#params)
- [requestedBy](../wiki/types.nope.IRequestTaskWithCallback#requestedby)
- [resultSink](../wiki/types.nope.IRequestTaskWithCallback#resultsink)
- [taskId](../wiki/types.nope.IRequestTaskWithCallback#taskid)

## Properties

### callbacks

• **callbacks**: { `deleteAfterCalling`: `boolean` ; `functionId`: `string` ; `idx`: `number`  } & [`ICallOptions`](../wiki/types.nope.ICallOptions)[]

Callbacks, that are available in a Dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

IRequestTaskWithCallback

#### Defined in

[lib/types/nope/nopeRpcManager.interface.ts:63](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeRpcManager.interface.ts#L63)

___

### functionId

• **functionId**: `string`

ID of the Function, on which it is available.

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[functionId](../wiki/types.nope.IRequestRpcMsg#functionid)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:354](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L354)

___

### params

• **params**: { `data`: `any` ; `idx`: `number`  }[]

The Parameters

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[params](../wiki/types.nope.IRequestRpcMsg#params)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:364](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L364)

___

### requestedBy

• **requestedBy**: `string`

Contains the Requester

**`Author`**

M.Karkowski

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[requestedBy](../wiki/types.nope.IRequestRpcMsg#requestedby)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:387](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L387)

___

### resultSink

• **resultSink**: `string`

Element, allowing to describe where the result should be hosted.

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[resultSink](../wiki/types.nope.IRequestRpcMsg#resultsink)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:379](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L379)

___

### taskId

• **taskId**: `string`

UUID of a Task

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[taskId](../wiki/types.nope.IRequestRpcMsg#taskid)

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:347](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L347)
