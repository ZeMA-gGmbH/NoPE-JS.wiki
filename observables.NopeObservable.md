# Class: NopeObservable<T, S, G, AD\>

[observables](../wiki/observables).NopeObservable

RsJX based Observable.

Contains additional Functionalities like:
 - property with the current value
 - function to publish values. (wrapper for next)
 - enables performing a subscription with synced call or a immediate call.

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

## Hierarchy

- [`NopeEventEmitter`](../wiki/eventEmitter.NopeEventEmitter)<`T`, `S`, `G`, `AD`\>

  ↳ **`NopeObservable`**

  ↳↳ [`InjectableNopeObservable`](../wiki/observables.InjectableNopeObservable)

## Implements

- [`INopeObservable`](../wiki/observables.INopeObservable)<`T`, `S`, `G`, `AD`\>

## Constructors

### constructor

**new NopeObservable**<`T`, `S`, `G`, `AD`\>(`_options?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `T` |
| `G` | `T` |
| `AD` | extends [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) = [`IEventAdditionalData`](../wiki/eventEmitter.IEventAdditionalData) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `_options` | [`TSubjectOptions`](../wiki/helpers.subject.TSubjectOptions) |

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[constructor](../wiki/eventEmitter.NopeEventEmitter#constructor)

## Properties

### \_subscriptions

 **\_subscriptions**: `Set`<() => `void`\>

A Set containing the Subscriptions

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[_subscriptions](../wiki/eventEmitter.NopeEventEmitter#_subscriptions)

___

### \_value

 **\_value**: `T`

Accessor to the currently stored value.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[_value](../wiki/observables.INopeObservable#_value)

___

### disablePublishing

 **disablePublishing**: `boolean` = `false`

Flag to Disable Publishing

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[disablePublishing](../wiki/observables.INopeObservable#disablepublishing)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[disablePublishing](../wiki/eventEmitter.NopeEventEmitter#disablepublishing)

___

### id

 `Readonly` **id**: `string`

An id of the Observable. This might be usefull for debugging.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[id](../wiki/observables.INopeObservable#id)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[id](../wiki/eventEmitter.NopeEventEmitter#id)

___

### options

 **options**: `any`

options.

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[options](../wiki/observables.INopeObservable#options)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[options](../wiki/eventEmitter.NopeEventEmitter#options)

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

[INopeObservable](../wiki/observables.INopeObservable).[setter](../wiki/observables.INopeObservable#setter)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[setter](../wiki/eventEmitter.NopeEventEmitter#setter)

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

[INopeObservable](../wiki/observables.INopeObservable).[getter](../wiki/observables.INopeObservable#getter)

#### Inherited from

NopeEventEmitter.getter

`set` **getter**(`_getter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_getter` | (`value`: `T`) => `G` |

#### Returns

`void`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[getter](../wiki/observables.INopeObservable#getter)

#### Inherited from

NopeEventEmitter.getter

___

### hasSubscriptions

`get` **hasSubscriptions**(): `boolean`

Flag, showing if there exists any subscription this particular observer.

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[hasSubscriptions](../wiki/observables.INopeObservable#hassubscriptions)

#### Inherited from

NopeEventEmitter.hasSubscriptions

___

### observable

`get` **observable**(): `BehaviorSubject`<[`IObservableType`](../wiki/observables#iobservabletype)<`G`, `AD`\>\>

The original Observable. Implemented by an Behaviour Subject.
See here: https://www.learnrxjs.io/learn-rxjs/subjects/behaviorsubject
for more details.

#### Returns

`BehaviorSubject`<[`IObservableType`](../wiki/observables#iobservabletype)<`G`, `AD`\>\>

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[observable](../wiki/observables.INopeObservable#observable)

___

### observerLength

`get` **observerLength**(): `number`

Returns the amout of interessed Subscribers / Observers.

#### Returns

`number`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[observerLength](../wiki/observables.INopeObservable#observerlength)

#### Inherited from

NopeEventEmitter.observerLength

## Methods

### dispose

**dispose**(): `void`

Function, used to dispose the observable.
Every item will be unsubscribed.

#### Returns

`void`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[dispose](../wiki/observables.INopeObservable#dispose)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[dispose](../wiki/eventEmitter.NopeEventEmitter#dispose)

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

[INopeObservable](../wiki/observables.INopeObservable).[emit](../wiki/observables.INopeObservable#emit)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[emit](../wiki/eventEmitter.NopeEventEmitter#emit)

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

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[enhancedSubscription](../wiki/eventEmitter.NopeEventEmitter#enhancedsubscription)

___

### forcePublish

**forcePublish**(`options?`): `boolean`

Function to Force an Update

**`Author`**

M.Karkowski

**`Memberof`**

NopeObservable

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Partial`<`AD`\> | Options which might be relevant |

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[forcePublish](../wiki/observables.INopeObservable#forcepublish)

___

### getContent

**getContent**(): `G`

Function to extract the Content.
If a Getter is provided, the Getter will be used
to Transform the item.

#### Returns

`G`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[getContent](../wiki/observables.INopeObservable#getcontent)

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

[INopeObservable](../wiki/observables.INopeObservable).[once](../wiki/observables.INopeObservable#once)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[once](../wiki/eventEmitter.NopeEventEmitter#once)

___

### setContent

**setContent**(`value`, `options?`): `boolean`

Function to update the Content

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `S` | The content |
| `options` | `Partial`<`AD`\> | - |

#### Returns

`boolean`

#### Implementation of

[INopeObservable](../wiki/observables.INopeObservable).[setContent](../wiki/observables.INopeObservable#setcontent)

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

[INopeObservable](../wiki/observables.INopeObservable).[subscribe](../wiki/observables.INopeObservable#subscribe)

#### Overrides

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[subscribe](../wiki/eventEmitter.NopeEventEmitter#subscribe)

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

[INopeObservable](../wiki/observables.INopeObservable).[waitFor](../wiki/observables.INopeObservable#waitfor)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitFor](../wiki/eventEmitter.NopeEventEmitter#waitfor)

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

[INopeObservable](../wiki/observables.INopeObservable).[waitForUpdate](../wiki/observables.INopeObservable#waitforupdate)

#### Inherited from

[NopeEventEmitter](../wiki/eventEmitter.NopeEventEmitter).[waitForUpdate](../wiki/eventEmitter.NopeEventEmitter#waitforupdate)
