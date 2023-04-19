# Interface: IRequestTaskWithCallback

[types](../wiki/types).[nope](../wiki/types.nope).IRequestTaskWithCallback

## Hierarchy

- [`IRequestRpcMsg`](../wiki/types.nope.IRequestRpcMsg)

  ↳ **`IRequestTaskWithCallback`**

## Properties

### callbacks

 **callbacks**: { `deleteAfterCalling`: `boolean` ; `functionId`: `string` ; `idx`: `number`  } & [`ICallOptions`](../wiki/types.nope.ICallOptions)[]

Callbacks, that are available in a Dispatcher.

**`Author`**

M.Karkowski

**`Memberof`**

IRequestTaskWithCallback

___

### functionId

 **functionId**: `string`

ID of the Function, on which it is available.

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[functionId](../wiki/types.nope.IRequestRpcMsg#functionid)

___

### params

 **params**: { `data`: `any` ; `idx`: `number`  }[]

The Parameters

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[params](../wiki/types.nope.IRequestRpcMsg#params)

___

### requestedBy

 **requestedBy**: `string`

Contains the Requester

**`Author`**

M.Karkowski

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[requestedBy](../wiki/types.nope.IRequestRpcMsg#requestedby)

___

### resultSink

 **resultSink**: `string`

Element, allowing to describe where the result should be hosted.

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[resultSink](../wiki/types.nope.IRequestRpcMsg#resultsink)

___

### taskId

 **taskId**: `string`

UUID of a Task

#### Inherited from

[IRequestRpcMsg](../wiki/types.nope.IRequestRpcMsg).[taskId](../wiki/types.nope.IRequestRpcMsg#taskid)
