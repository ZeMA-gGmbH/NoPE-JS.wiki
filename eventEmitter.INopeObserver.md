# Interface: INopeObserver

[eventEmitter](../wiki/eventEmitter).INopeObserver

The Observer which can be used to controll the `Subscription`, which will be received after performing
the `subscribe` (see [subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)) method
an [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) or an nope.types.INopeObservable

## Hierarchy

- `Subscription`

  ↳ **`INopeObserver`**

## Table of contents

### Properties

- [closed](../wiki/eventEmitter.INopeObserver#closed)
- [options](../wiki/eventEmitter.INopeObserver#options)

### Methods

- [add](../wiki/eventEmitter.INopeObserver#add)
- [pause](../wiki/eventEmitter.INopeObserver#pause)
- [remove](../wiki/eventEmitter.INopeObserver#remove)
- [unpause](../wiki/eventEmitter.INopeObserver#unpause)
- [unsubscribe](../wiki/eventEmitter.INopeObserver#unsubscribe)

## Properties

### closed

• **closed**: `boolean`

A flag to indicate whether this Subscription has already been unsubscribed.

#### Inherited from

Subscription.closed

#### Defined in

node_modules/rxjs/dist/types/internal/Subscription.d.ts:21

___

### options

• **options**: [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:58](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L58)

## Methods

### add

▸ **add**(`teardown`): `void`

Adds a finalizer to this subscription, so that finalization will be unsubscribed/called
when this subscription is unsubscribed. If this subscription is already [#closed](../wiki/eventEmitter),
because it has already been unsubscribed, then whatever finalizer is passed to it
will automatically be executed (unless the finalizer itself is also a closed subscription).

Closed Subscriptions cannot be added as finalizers to any subscription. Adding a closed
subscription to a any subscription will result in no operation. (A noop).

Adding a subscription to itself, or adding `null` or `undefined` will not perform any
operation at all. (A noop).

`Subscription` instances that are added to this instance will automatically remove themselves
if they are unsubscribed. Functions and Unsubscribable objects that you wish to remove
will need to be removed manually with [#remove](../wiki/eventEmitter)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teardown` | `TeardownLogic` | The finalization logic to add to this subscription. |

#### Returns

`void`

#### Inherited from

Subscription.add

#### Defined in

node_modules/rxjs/dist/types/internal/Subscription.d.ts:58

___

### pause

▸ **pause**(): `void`

Pauses the Subscription

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:62](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L62)

___

### remove

▸ **remove**(`teardown`): `void`

Removes a finalizer from this subscription that was previously added with the [#add](../wiki/eventEmitter) method.

Note that `Subscription` instances, when unsubscribed, will automatically remove themselves
from every other `Subscription` they have been added to. This means that using the `remove` method
is not a common thing and should be used thoughtfully.

If you add the same finalizer instance of a function or an unsubscribable object to a `Subscription` instance
more than once, you will need to call `remove` the same number of times to remove all instances.

All finalizer instances are removed to free up memory upon unsubscription.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `teardown` | `Subscription` \| `Unsubscribable` \| () => `void` | The finalizer to remove from this subscription |

#### Returns

`void`

#### Inherited from

Subscription.remove

#### Defined in

node_modules/rxjs/dist/types/internal/Subscription.d.ts:92

___

### unpause

▸ **unpause**(): `void`

Unpauses the Subscription

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:66](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L66)

___

### unsubscribe

▸ **unsubscribe**(): `void`

Disposes the resources held by the subscription. May, for instance, cancel
an ongoing Observable execution or cancel any other type of work that
started when the Subscription was created.

#### Returns

`void`

#### Inherited from

Subscription.unsubscribe

#### Defined in

node_modules/rxjs/dist/types/internal/Subscription.d.ts:39
