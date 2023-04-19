# Interface: INopeWaitForEventOptions

[eventEmitter](../wiki/eventEmitter).INopeWaitForEventOptions

Declaration of the Options used in the `waitFor` (see [waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)) method of 
an [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) or an nope.types.INopeObservable

## Hierarchy

- **`INopeWaitForEventOptions`**

  ↳ [`INopeWaitForObservableChangeOptions`](../wiki/observables.INopeWaitForObservableChangeOptions)

## Table of contents

### Properties

- [subscriptionMode](../wiki/eventEmitter.INopeWaitForEventOptions#subscriptionmode)
- [timeout](../wiki/eventEmitter.INopeWaitForEventOptions#timeout)
- [triggerMode](../wiki/eventEmitter.INopeWaitForEventOptions#triggermode)

## Properties

### subscriptionMode

• `Optional` **subscriptionMode**: ``"immediate"`` \| ``"sync"``

The Style, how the callback should be called. 
use `"immediate"` to prevent cycles. 

Normaly this options is selected by the system.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L35)

___

### timeout

• `Optional` **timeout**: `number`

Timeout in *ms* after the waifFor fails with an `Timeout` Error.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:49](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L49)

___

### triggerMode

• `Optional` **triggerMode**: (``"sub"`` \| ``"super"`` \| ``"direct"``)[]

If the Emitter is connected to the pubsubsystem (see nope.pubSub) 
message can be shared in different ways: 
1. A Change may be emitted by a parent emitter (e.g. `topic/of/emitter`; event emitted on `topic`) `->` use the mode `super`
2. A Change may be emitted by an emitter on the same topic (e.g. `topic/of/emitter`; event emitted  on `topic/of/emitter`) `->` use the mode `direct`
3. A Change may be emitted by a child emitter (e.g. `topic/of/emitter`; event emitted on `topic/of/emitter/subtopic`) `->` use the mode `sub`

Defaultly on all type of changes the wait method will be react.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L45)
