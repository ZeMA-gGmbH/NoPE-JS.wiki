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

## Properties

### disablePublishing

 **disablePublishing**: `boolean`

Flag to Disable Publishing of the emitter. This results in 
**not** inform the relevant subscriber / observers.

___

### getter

 **getter**: (`value`: `T`) => `G`

#### Type declaration

(`value`): `G`

Helper to transform the data using a getter.

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

___

### hasSubscriptions

 `Readonly` **hasSubscriptions**: `boolean`

Flag, showing if there exists any subscription this particular observer.

___

### id

 `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

___

### observerLength

 `Readonly` **observerLength**: `number`

Returns the amout of interessed Subscribers / Observers.

___

### options

 **options**: `any`

options.

___

### setter

 **setter**: (`value`: `S`, `options?`: `Partial`<`AD`\>) => { `data`: `T` ; `valid`: `boolean`  }

#### Type declaration

(`value`, `options?`): `Object`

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

## Methods

### dispose

**dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

___

### emit

**emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options?` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

___

### once

**once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Event Emitter. After one Update the Subscription will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

___

### subscribe

**subscribe**(`listener`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Event Emitter.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `listener` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed. The Function must follow the definition in [IEventCallback](../wiki/eventEmitter#ieventcallback) |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options used during subscribing [INopeSubscriptionOptions](../wiki/eventEmitter.INopeSubscriptionOptions) |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

___

### waitFor

**waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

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

___

### waitForUpdate

**waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update. No specific condition must match. 
The code will be just awaited until an updat is received.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>
