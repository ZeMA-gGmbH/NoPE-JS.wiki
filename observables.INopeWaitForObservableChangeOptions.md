# Interface: INopeWaitForObservableChangeOptions

[observables](../wiki/observables).INopeWaitForObservableChangeOptions

Declaration of the Options used in the `waitFor` (see [waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)) method of 
an [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) or an nope.types.INopeObservable

## Hierarchy

- [`INopeWaitForEventOptions`](../wiki/eventEmitter.INopeWaitForEventOptions)

  ↳ **`INopeWaitForObservableChangeOptions`**

## Table of contents

### Properties

- [subscriptionMode](../wiki/observables.INopeWaitForObservableChangeOptions#subscriptionmode)
- [testCurrent](../wiki/observables.INopeWaitForObservableChangeOptions#testcurrent)
- [timeout](../wiki/observables.INopeWaitForObservableChangeOptions#timeout)
- [triggerMode](../wiki/observables.INopeWaitForObservableChangeOptions#triggermode)

## Properties

### subscriptionMode

• `Optional` **subscriptionMode**: ``"immediate"`` \| ``"sync"``

The Style, how the callback should be called. 
use `"immediate"` to prevent cycles. 

Normaly this options is selected by the system.

#### Inherited from

[INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions).[subscriptionMode](../wiki/eventEmitter.INopeWaitForEventOptions#subscriptionmode)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:35](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L35)

___

### testCurrent

• `Optional` **testCurrent**: `boolean`

Directly test the current value.
Otherwise waits for an updated
value.

#### Defined in

[lib/types/nope/nopeObservable.interface.ts:30](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeObservable.interface.ts#L30)

___

### timeout

• `Optional` **timeout**: `number`

Timeout in *ms* after the waifFor fails with an `Timeout` Error.

#### Inherited from

[INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions).[timeout](../wiki/eventEmitter.INopeWaitForEventOptions#timeout)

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

#### Inherited from

[INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions).[triggerMode](../wiki/eventEmitter.INopeWaitForEventOptions#triggermode)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:45](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L45)
