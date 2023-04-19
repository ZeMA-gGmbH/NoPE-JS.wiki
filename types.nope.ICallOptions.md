# Interface: ICallOptions

[types](../wiki/types).[nope](../wiki/types.nope).ICallOptions

## Table of contents

### Properties

- [resultSink](../wiki/types.nope.ICallOptions#resultsink)
- [timeout](../wiki/types.nope.ICallOptions#timeout)

## Properties

### resultSink

• `Optional` **resultSink**: `string`

Desired result sink. If implemented,
the result will be published on this
topic as well.

**`Author`**

M.Karkowski

**`Memberof`**

ICallOptions

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:459](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L459)

___

### timeout

• `Optional` **timeout**: `number`

A User Provided Timeout of the call. After the timeout has been
ellapsed, the task is cancelled with a timeout error.
The Time is given in **ms**

#### Defined in

[lib/types/nope/nopeCommunication.interface.ts:468](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeCommunication.interface.ts#L468)
