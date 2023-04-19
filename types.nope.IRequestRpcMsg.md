# Interface: IRequestRpcMsg

[types](../wiki/types).[nope](../wiki/types.nope).IRequestRpcMsg

## Hierarchy

- **`IRequestRpcMsg`**

  ↳ [`IRequestTaskWithCallback`](../wiki/types.nope.IRequestTaskWithCallback)

## Table of contents

### Properties

- [functionId](../wiki/types.nope.IRequestRpcMsg#functionid)
- [params](../wiki/types.nope.IRequestRpcMsg#params)
- [requestedBy](../wiki/types.nope.IRequestRpcMsg#requestedby)
- [resultSink](../wiki/types.nope.IRequestRpcMsg#resultsink)
- [taskId](../wiki/types.nope.IRequestRpcMsg#taskid)

## Properties

### functionId

• **functionId**: `string`

ID of the Function, on which it is available.

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:354](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L354)

___

### params

• **params**: { `data`: `any` ; `idx`: `number`  }[]

The Parameters

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:364](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L364)

___

### requestedBy

• **requestedBy**: `string`

Contains the Requester

**`Author`**

M.Karkowski

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:387](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L387)

___

### resultSink

• **resultSink**: `string`

Element, allowing to describe where the result should be hosted.

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:379](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L379)

___

### taskId

• **taskId**: `string`

UUID of a Task

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:347](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L347)
