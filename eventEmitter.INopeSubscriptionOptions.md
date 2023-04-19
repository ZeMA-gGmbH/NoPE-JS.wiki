# Interface: INopeSubscriptionOptions

[eventEmitter](../wiki/eventEmitter).INopeSubscriptionOptions

## Table of contents

### Properties

- [mode](../wiki/eventEmitter.INopeSubscriptionOptions#mode)
- [skipCurrent](../wiki/eventEmitter.INopeSubscriptionOptions#skipcurrent)
- [type](../wiki/eventEmitter.INopeSubscriptionOptions#type)

## Properties

### mode

• `Optional` **mode**: (``"sub"`` \| ``"super"`` \| ``"direct"``)[]

If the Emitter is connected to the pubsubsystem (see nope.pubSub) 
message can be shared in different ways: 
1. A Change may be emitted by a parent emitter (e.g. `topic/of/emitter`; event emitted on `topic`) `->` use the mode `super`
2. A Change may be emitted by an emitter on the same topic (e.g. `topic/of/emitter`; event emitted  on `topic/of/emitter`) `->` use the mode `direct`
3. A Change may be emitted by a child emitter (e.g. `topic/of/emitter`; event emitted on `topic/of/emitter/subtopic`) `->` use the mode `sub`

Defaultly on all type of changes the wait method will be react.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:86](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L86)

___

### skipCurrent

• `Optional` **skipCurrent**: `boolean`

Skips the current value during an subscription. This is relevant for 
nope.types.INopeObservable. `Subscriptions` on [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter)
will only get informed on an updates. Events are not persitent.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:92](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L92)

___

### type

• `Optional` **type**: ``"immediate"`` \| ``"sync"``

The Style, how the callback should be called. 
use `"immediate"` to prevent cycles. 

Normaly this options is selected by the system.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:76](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L76)
