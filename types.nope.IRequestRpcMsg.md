# Interface: IRequestRpcMsg

[types](../wiki/types).[nope](../wiki/types.nope).IRequestRpcMsg

## Hierarchy

- **`IRequestRpcMsg`**

  ↳ [`IRequestTaskWithCallback`](../wiki/types.nope.IRequestTaskWithCallback)

## Properties

### functionId

 **functionId**: `string`

ID of the Function, on which it is available.

___

### params

 **params**: { `data`: `any` ; `idx`: `number`  }[]

The Parameters

___

### requestedBy

 **requestedBy**: `string`

Contains the Requester

**`Author`**

M.Karkowski

___

### resultSink

 **resultSink**: `string`

Element, allowing to describe where the result should be hosted.

___

### taskId

 **taskId**: `string`

UUID of a Task
