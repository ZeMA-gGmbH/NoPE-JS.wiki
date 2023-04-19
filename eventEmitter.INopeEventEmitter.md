# Interface: INopeEventEmitter<T, S, G, AD\>

[eventEmitter](../wiki/eventEmitter).INopeEventEmitter

An EventEmitter is used to share Events in the System. Therefore the Eventemitter provides the method: 
`emit`, which will emit an event. 

Observers subscribe to that event an will receive an **notification** using a callback and subscribing
to an event (see [subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)). If they are temporarily are not interessed the
observer can use the `pause` (and `unpause`) Methods to temporarily controll the subscription. If the 
subscription isnt used any more, the method `unsubscribe` will be used to unsubscribe from the emitter.

> `Subscriptions` on [INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter) will only get informed on an updates. Events are not persitent.

To adapt and controll the events before publishing, a custom `setter` can be assigned (see 
[setter](../wiki/eventEmitter.INopeEventEmitter#setter)). This setter is used to determine, whether the event should be published
or not. 

During subscribing to the emitter, you receive an [INopeObserver](../wiki/eventEmitter.INopeObserver)

**`Export`**

INopeEventEmitter

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `unknown` | The internal Datatype of the Emitter |
| `S` | `T` | Datatype, the `setContent` method must receive |
| `G` | `T` | Datatype, that will be during forwarding the event data. |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) | The Additional Event-Data, that observers will receive. |

## Hierarchy

- **`INopeEventEmitter`**

  ↳ [`INopeObservable`](../wiki/observables.INopeObservable)

## Implemented by

- [`NopeEventEmitter`](../wiki/eventEmitter.NopeEventEmitter)

## Table of contents

### Properties

- [disablePublishing](../wiki/eventEmitter.INopeEventEmitter#disablepublishing)
- [getter](../wiki/eventEmitter.INopeEventEmitter#getter)
- [hasSubscriptions](../wiki/eventEmitter.INopeEventEmitter#hassubscriptions)
- [id](../wiki/eventEmitter.INopeEventEmitter#id)
- [observerLength](../wiki/eventEmitter.INopeEventEmitter#observerlength)
- [options](../wiki/eventEmitter.INopeEventEmitter#options)
- [setter](../wiki/eventEmitter.INopeEventEmitter#setter)

### Methods

- [dispose](../wiki/eventEmitter.INopeEventEmitter#dispose)
- [emit](../wiki/eventEmitter.INopeEventEmitter#emit)
- [once](../wiki/eventEmitter.INopeEventEmitter#once)
- [subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)
- [waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)
- [waitForUpdate](../wiki/eventEmitter.INopeEventEmitter#waitforupdate)

## Properties

### disablePublishing

• **disablePublishing**: `boolean`

Flag to Disable Publishing of the emitter. This results in 
**not** inform the relevant subscriber / observers.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:204](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L204)

___

### getter

• **getter**: (`value`: `T`) => `G`

#### Type declaration

▸ (`value`): `G`

Helper to transform the data using a getter.

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:189](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L189)

___

### hasSubscriptions

• `Readonly` **hasSubscriptions**: `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:257](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L257)

___

### id

• `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:159](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L159)

___

### observerLength

• `Readonly` **observerLength**: `number`

Returns the amout of interessed Subscribers / Observers.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:265](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L265)

___

### options

• **options**: `any`

options.

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:164](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L164)

___

### setter

• **setter**: (`value`: `S`, `options?`: `Partial`<`AD`\>) => { `data`: `T` ; `valid`: `boolean`  }

#### Type declaration

▸ (`value`, `options?`): `Object`

Property, a custom setter.

This setter is used to determine, whether the event should be published or not
Therefore it is implemented as callback, which has to return the adpated `data`,
and a flag, which shows whether the `data` is `valid` or not. If the data is 
marked es invalid, the event wont be published.

If not required the setter must be set to `null`

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `S` |
| `options?` | `Partial`<`AD`\> |

##### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `data` | `T` |
| `valid` | `boolean` |

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:176](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L176)

## Methods

### dispose

▸ **dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:210](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L210)

___

### emit

▸ **emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options?` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:198](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L198)

___

### once

▸ **once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Event Emitter. After one Update the Subscription will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:227](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L227)

___

### subscribe

▸ **subscribe**(`listener`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Event Emitter.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `listener` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:217](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L217)

___

### waitFor

▸ **waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update until the given `testCallback` returns `true`.
The `testCallback` defaultly test for `true`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback?` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, `AD`\> | Test-Callback which can be implemented `async` or `sync`. It must return `true` to fullfill the promise. |
| `options?` | [`INopeWaitForEventOptions`](../wiki/eventEmitter.INopeWaitForEventOptions) | Options, to controll the method. (see [INopeWaitForEventOptions](../wiki/eventEmitter.INopeWaitForEventOptions)) |

#### Returns

`Promise`<`G`\>

Contains the Data, which firstly fullfilled the `testCallback`

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:240](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L240)

___

### waitForUpdate

▸ **waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update. No specific condition must match. 
The code will be just awaited until an updat is received.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Defined in

[lib/types/nope/nopeEventEmitter.interface.ts:252](https://github.com/ZeMA-gGmbH/NoPE-JS/blob/c4c8613/lib/types/nope/nopeEventEmitter.interface.ts#L252)
