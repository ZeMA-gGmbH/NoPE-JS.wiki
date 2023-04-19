# Class: NopeEventEmitter<T, S, G, AD\>

[eventEmitter](../wiki/eventEmitter).NopeEventEmitter

RsJX based Observable.

Contains additional Functionalities like:
 - property with the current value
 - function to publish values. (wrapper for next)
 - enables performing a subscription with synced call or a immediate call.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Hierarchy

- **`NopeEventEmitter`**

  ↳ [`InjectableNopeEventEmitter`](../wiki/eventEmitter.InjectableNopeEventEmitter)

  ↳ [`NopeObservable`](../wiki/observables.NopeObservable)

## Implements

- [`INopeEventEmitter`](../wiki/eventEmitter.INopeEventEmitter)<`T`, `S`, `G`, `AD`\>

## Constructors

### constructor

**new NopeEventEmitter**<`T`, `S`, `G`, `AD`\>(`_options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `unknown` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

## Properties

### \_subscriptions

 **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

___

### disablePublishing

 **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[disablePublishing](../wiki/eventEmitter.INopeEventEmitter#disablepublishing)

___

### id

 `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[id](../wiki/eventEmitter.INopeEventEmitter#id)

___

### options

 **options**: `any`

options.

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[options](../wiki/eventEmitter.INopeEventEmitter#options)

___

### setter

 **setter**: (`value`: `S`, `options?`: `Partial`<`AD`\>) => { `data`: `T` ; `valid`: `boolean`  } = `null`

#### Type declaration

(`value`, `options?`): `Object`

Function to specify a Setter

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

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[setter](../wiki/eventEmitter.INopeEventEmitter#setter)

## Accessors

### getter

`get` **getter**(): (`value`: `T`) => `G`

#### Returns

`fn`

(`value`): `G`

##### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

##### Returns

`G`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[getter](../wiki/eventEmitter.INopeEventEmitter#getter)

`set` **getter**(`_getter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_getter` | (`value`: `T`) => `G` |

#### Returns

`void`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[getter](../wiki/eventEmitter.INopeEventEmitter#getter)

___

### hasSubscriptions

`get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[hasSubscriptions](../wiki/eventEmitter.INopeEventEmitter#hassubscriptions)

___

### observerLength

`get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[observerLength](../wiki/eventEmitter.INopeEventEmitter#observerlength)

## Methods

### dispose

**dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[dispose](../wiki/eventEmitter.INopeEventEmitter#dispose)

___

### emit

**emit**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[emit](../wiki/eventEmitter.INopeEventEmitter#emit)

___

### enhancedSubscription

**enhancedSubscription**<`K`\>(`next`, `options?`): `Subscription`

Create an enhanced Subscription of the Observable. Use the Pipes, to
Define what should be subscribed.

#### Type parameters

| Name |
| :------ |
| `K` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `next` | (`data`: `K`) => `void` | The Next Function, used to transmit changes |
| `options` | `Object` | The Options, used to determine the Enhancements. |
| `options.pipe?` | [`IPipe`](../wiki/observables#ipipe)<`T` \| `G`, `K`\> | - |
| `options.scope?` | `Object` | - |

#### Returns

`Subscription`

___

### once

**once**(`func`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

Creates a Subscription for the value of the Observable. After one Update the Value will be deleted

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `func` | [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | Function which is called when new Datas are pushed |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[once](../wiki/eventEmitter.INopeEventEmitter#once)

___

### subscribe

**subscribe**(`observer`, `options?`): [`INopeObserver`](../wiki/eventEmitter.INopeObserver)

A Function to subscribe to updates of the Observable.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `observer` | [`INopePartialObserver`](../wiki/observables.INopePartialObserver)<`G`, `AD`\> \| [`IEventCallback`](../wiki/eventEmitter#ieventcallback)<`G`, `AD`\> | The Observer. Could be a Function or a Partial Observer. |
| `options` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options. |

#### Returns

[`INopeObserver`](../wiki/eventEmitter.INopeObserver)

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[subscribe](../wiki/eventEmitter.INopeEventEmitter#subscribe)

___

### waitFor

**waitFor**(`testCallback?`, `options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `testCallback` | [`IWaitForCallback`](../wiki/eventEmitter#iwaitforcallback)<`G`, `AD`\> | - |
| `options` | [`INopeWaitForObservableChangeOptions`](../wiki/observables.INopeWaitForObservableChangeOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitFor](../wiki/eventEmitter.INopeEventEmitter#waitfor)

___

### waitForUpdate

**waitForUpdate**(`options?`): `Promise`<`G`\>

Async Function to Wait for an Update

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options?` | [`INopeSubscriptionOptions`](../wiki/eventEmitter.INopeSubscriptionOptions) | Additional Options for the Wait Function. |

#### Returns

`Promise`<`G`\>

#### Implementation of

[INopeEventEmitter](../wiki/eventEmitter.INopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.INopeEventEmitter#waitforupdate)
